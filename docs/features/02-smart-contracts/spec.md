# 02. Smart contracts

## Objetivo

Un programa Anchor que custodia el dinero de las entradas y hace cumplir las reglas de Molinete sin depender de la buena fe del **Organizer**: cupo fijo, **Refund** garantizado, **Resale** con tope, **Check-in** único y saldo de **Bar Cashless** siempre retirable.

## Dónde vive

`apps/contracts`, programa `molinete` (Anchor 1.2.2). Hoy contiene el contador de ejemplo de `anchor init` (`initialize`, `increment`), que se reemplaza.

## Reglas que el programa garantiza

1. Nunca existen más **Tickets** que el `max_supply` del **Event**, y `max_supply` no se puede cambiar.
2. El **Organizer** no puede retirar del **Escrow Vault** hasta que el **Event** se liquida. Si el **Event** se cancela o vence sin liquidarse, no retira nunca.
3. El **Refund** no depende de que el **Organizer** lo habilite: si pasa la fecha más un plazo sin liquidación, se habilita solo.
4. Un **Ticket** solo cambia de dueño mediante **Resale**, y el precio no supera el tope del **Event**.
5. Un **Ticket** hace **Check-in** una sola vez, y solo con un **Dynamic QR** vigente emitido por una **Session Key** que autorizó su dueño actual.
6. El saldo de **Bar Cashless** solo se mueve con la firma del **Attendee**.

## Cuentas (diseño propuesto)

| Cuenta | Qué guarda |
|---|---|
| `Event` | **Organizer**, fecha, `max_supply`, vendidos, ingresados, precio, tope de **Resale** en bps, **Organizer Bonus** por **Ticket**, wallet de puerta, estado (activo, liquidado, cancelado) |
| **Escrow Vault** | cuenta de token USDC del **Event**, controlada por el programa |
| `Ticket` | **Event**, dueño, precio pagado, si hizo **Check-in**, precio de **Resale** si está publicado |
| `BarBalance` | saldo de **Bar Cashless** de un **Attendee** en un **Event** |

El **Ticket** es una cuenta del programa, no un NFT (ver `decisions.md`, D2).

## Alcance MVP, por hitos

Cada hito se puede integrar por separado. Si falta tiempo, se recorta desde el final.

### H1. Compra y Escrow Vault

- `create_event`: el **Organizer** crea el **Event** y su **Escrow Vault**.
- `buy_ticket`: el **Attendee** paga en USDC al **Escrow Vault** y recibe su **Ticket**. Falla si no queda cupo.

### H2. Check-in con Session Key

- `check_in`: lo envía la wallet de puerta del **Event**. Comprueba dos firmas:
  1. la **autorización**: el dueño actual del **Ticket** firmó "autorizo la **Session Key** X para el **Ticket** Y hasta el momento Z", y Z no pasó;
  2. el **Dynamic QR**: la **Session Key** X firmó la dirección del **Ticket** y una marca de tiempo de menos de 30 segundos.
- Si ambas valen, marca el **Ticket** como ingresado y acredita **Yield Cashback** y **Organizer Bonus** en su `BarBalance`.
- Como la autorización se compara con el dueño actual, una **Resale** invalida todos los QR anteriores.

Diseño propuesto: la transacción incluye dos instrucciones del programa Ed25519 nativo (una por firma) y `check_in` las inspecciona mediante el sysvar de instrucciones.

### H3. Cierre

- `settle_event`: después de la fecha y dentro del plazo, el **Organizer** retira el capital del **Escrow Vault**. Exige que haya habido **Check-ins**.
- `cancel_event`: el **Organizer** cancela; bloquea su retiro y habilita el **Refund**.
- `claim_refund`: el **Attendee** recupera el 100% de lo que pagó. Se habilita en dos casos: el **Event** fue cancelado, o pasó la fecha más X horas y el **Event** no se liquidó. En el segundo caso nadie tiene que declarar nada.
- Pasado ese plazo sin liquidación, `settle_event` deja de estar permitido.

### H4. Resale

- `list_resale`: el dueño publica su **Ticket** a un precio. Falla si supera el tope.
- `buy_resale`: en una sola transacción, el comprador paga, el vendedor cobra, el **Organizer** recibe su royalty y el **Ticket** cambia de dueño.
- `cancel_listing`: el dueño retira la publicación.

### H5. Bar Cashless

- `top_up_bar`: el **Attendee** carga USDC en su `BarBalance`.
- `pay_bar`: el **Attendee** firma un consumo por su importe exacto.
- `withdraw_bar_balance`: el **Attendee** retira todo lo no gastado, sin comisión ni plazo.

### H6. Yield real

- El **Escrow Vault** deposita el USDC en un reserve de Kamino Lend en devnet y lo rescata al liquidar o reembolsar. La diferencia es el **Yield Cashback**.
- `fund_bonus`: el **Organizer** deposita el **Organizer Bonus**.
- Si el reserve de devnet no acepta depósitos, el **Escrow Vault** guarda el USDC directo y el cashback es solo **Organizer Bonus**.

## Stretch

Las reglas de los dos primeros están desarrolladas en [`DECISIONES_MVP.md`](../../DECISIONES_MVP.md).

- **Postergación de fecha.** `reschedule_event(nueva_fecha)` corre el plazo del **Refund** automático y abre una ventana de reembolso voluntario. Con límites: una o dos postergaciones como máximo y una fecha tope respecto de la original; si se rompe un límite, **Refund** para todos.
- **Adelanto con garantía.** El **Organizer** deposita una garantía y puede retirar un adelanto antes del **Event**. Regla única: nunca retira más adelanto que la garantía depositada, así el **Refund** sigue siendo del 100%.
- Comisión del protocolo al liquidar.

## Fuera de alcance

- **Weather Insurance.** Problema de solvencia sin resolver (las primas no alcanzan para pagar las indemnizaciones si no hay un pool capitalizado antes) y superposición con el **Refund**. Ver `decisions.md`, D7.
- Mainnet, auditoría externa, programa actualizable con gobernanza.
- Token-2022 y otros medios de pago que no sean el USDC de Circle en devnet.

## Criterios de aceptación

- `NO_DNA=1 anchor build` y `NO_DNA=1 anchor test` pasan.
- Cada instrucción tiene un test LiteSVM del caso feliz y uno por cada regla que debe rechazar:
  - comprar con el cupo agotado falla;
  - publicar **Resale** por encima del tope falla;
  - **Check-in** falla con: QR de más de 30 segundos, autorización vencida, autorización firmada por un dueño anterior, QR firmado por una clave distinta de la autorizada, **Ticket** ya ingresado, wallet de puerta no autorizada;
  - `settle_event` falla antes de la fecha, sin **Check-ins**, con el **Event** cancelado y después del plazo;
  - `claim_refund` falla con el **Event** activo dentro del plazo y con el **Event** liquidado; funciona tras la cancelación y tras el vencimiento; dos veces sobre el mismo **Ticket** falla;
  - `pay_bar` por más que el saldo falla.
- El programa está desplegado en devnet y su dirección figura en `Anchor.toml`.
- Se revisó contra `.agents/skills/solana-dev/references/security.md`.

## Riesgos

- **Dos firmas en el Check-in.** Verificar la autorización y el QR en la misma transacción es la parte más delicada del programa: un error en qué mensaje se compara con qué clave permite entrar con un QR ajeno. Es donde más tests negativos hacen falta.
- **Kamino en devnet sin probar.** Hay reserves cuyo mint coincide con el USDC de Circle, pero no se verificó que acepten depósitos ni que permitan rescatar todo. Por eso H6 va último y tiene salida alternativa.
- **Refund del 100% con el dinero prestado.** Si el reserve no tiene liquidez al rescatar, el **Refund** no se puede pagar entero. En mainnet esto exige un límite de exposición; en la demo se asume.
- **Reloj de la cadena.** La ventana de 30 segundos se compara contra el reloj de devnet, que puede diferir del reloj del celular. Hay que medir el desfase y fijar la tolerancia.
- **El tope de Resale no es infalible.** Se puede esquivar vendiendo la wallet entera. No presentarlo como imposible de saltear.
- **Organizer que liquida un Event que no ocurrió.** Exigir **Check-ins** lo dificulta pero no lo impide: la wallet de puerta la registra el propio **Organizer**. Queda como limitación conocida.
