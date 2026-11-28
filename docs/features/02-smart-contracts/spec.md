# 02. Smart contracts

## Objetivo

Un programa Anchor que custodia el dinero de las entradas y hace cumplir las reglas de Molinete sin depender de la buena fe del **Organizer**: cupo fijo, **Refund** garantizado, **Resale** con tope, **Check-in** único y saldo de **Bar Cashless** siempre retirable.

## Dónde vive

`apps/contracts`, programa `molinete` (Anchor 1.2.2). Hoy contiene el contador de ejemplo de `anchor init` (`initialize`, `increment`), que se reemplaza.

## Reglas que el programa garantiza

1. Nunca existen más **Tickets** que el `max_supply` del **Event**, y `max_supply` no se puede cambiar.
2. El **Organizer** no puede retirar del **Escrow Vault** hasta que el **Event** se liquida. Si el **Event** se cancela, no retira nunca.
3. Un **Ticket** solo cambia de dueño mediante **Resale**, y el precio no supera el tope del **Event**.
4. Un **Ticket** hace **Check-in** una sola vez, y solo con una firma vigente de su dueño actual.
5. El saldo de **Bar Cashless** solo se mueve con la firma del **Attendee**.

## Cuentas (diseño propuesto)

| Cuenta | Qué guarda |
|---|---|
| `Event` | **Organizer**, fecha, `max_supply`, vendidos, precio, tope de **Resale** en bps, **Organizer Bonus** por **Ticket**, prima e indemnización del **Weather Insurance**, wallet de puerta, estado (activo, liquidado, cancelado) |
| **Escrow Vault** | cuenta de token USDC del **Event**, controlada por el programa |
| `Ticket` | **Event**, dueño, precio pagado, si tiene **Weather Insurance**, si hizo **Check-in**, precio de **Resale** si está publicado |
| `BarBalance` | saldo de **Bar Cashless** de un **Attendee** en un **Event** |

El **Ticket** es una cuenta del programa, no un NFT (ver `decisions.md`, D2).

## Alcance MVP, por hitos

Cada hito se puede integrar por separado. Si falta tiempo, se recorta desde el final.

### H1. Compra y Escrow Vault

- `create_event`: el **Organizer** crea el **Event** y su **Escrow Vault**.
- `buy_ticket`: el **Attendee** paga en USDC al **Escrow Vault** y recibe su **Ticket**. Falla si no queda cupo.

### H2. Check-in

- `check_in`: lo envía la wallet de puerta del **Event**. Verifica que el dueño actual del **Ticket** firmó el mensaje del **Dynamic QR** y que la marca de tiempo tiene menos de 30 segundos. Marca el **Ticket** y acredita **Yield Cashback** y **Organizer Bonus** en su `BarBalance`.

Diseño propuesto para la firma: la transacción incluye una instrucción del programa Ed25519 nativo con la clave del dueño, el mensaje y la firma; `check_in` la inspecciona mediante el sysvar de instrucciones.

### H3. Cierre

- `settle_event`: después de la fecha, el **Organizer** retira el capital del **Escrow Vault**.
- `cancel_event`: marca el **Event** como cancelado y bloquea el retiro del **Organizer**.
- `claim_refund`: con el **Event** cancelado, el **Attendee** recupera el 100% de lo que pagó.

### H4. Resale

- `list_resale`: el dueño publica su **Ticket** a un precio. Falla si supera el tope.
- `buy_resale`: en una sola transacción, el comprador paga, el vendedor cobra, el **Organizer** recibe su royalty y el **Ticket** cambia de dueño.
- `cancel_listing`: el dueño retira la publicación.

### H5. Bar Cashless

- `top_up_bar`: el **Attendee** carga USDC en su `BarBalance`.
- `pay_bar`: el **Attendee** firma un consumo por su importe exacto.
- `withdraw_bar_balance`: el **Attendee** retira todo lo no gastado, sin comisión ni plazo.

### H6. Weather Insurance

- En `buy_ticket`, el **Attendee** puede sumar la prima; va a un pool del **Event**.
- `trigger_weather`: una autoridad designada declara la alerta.
- `claim_insurance`: los asegurados cobran la indemnización.

### H7. Yield real

- El **Escrow Vault** deposita el USDC en un reserve de Kamino Lend en devnet y lo rescata al liquidar o reembolsar. La diferencia es el **Yield Cashback**.
- `fund_bonus`: el **Organizer** deposita el **Organizer Bonus**.
- Si el reserve de devnet no acepta depósitos, el **Escrow Vault** guarda el USDC directo y el cashback es solo **Organizer Bonus**.

## Stretch

- Comisión del protocolo al liquidar.
- Oráculo climático real en lugar de la autoridad designada.
- Clave de sesión para que el **Dynamic QR** rote sin pedir firma.

## Fuera de alcance

- Mainnet, auditoría externa, programa actualizable con gobernanza.
- Token-2022 y otros medios de pago que no sean el USDC de Circle en devnet.

## Criterios de aceptación

- `NO_DNA=1 anchor build` y `NO_DNA=1 anchor test` pasan.
- Cada instrucción tiene un test LiteSVM del caso feliz y uno por cada regla que debe rechazar:
  - comprar con el cupo agotado falla;
  - publicar **Resale** por encima del tope falla;
  - **Check-in** con firma de más de 30 segundos, con firma de un dueño anterior o por segunda vez falla;
  - `settle_event` antes de la fecha o con el **Event** cancelado falla;
  - `claim_refund` con el **Event** activo falla, y dos veces sobre el mismo **Ticket** falla;
  - `pay_bar` por más que el saldo falla.
- El programa está desplegado en devnet y su dirección figura en `Anchor.toml`.
- Se revisó contra `.agents/skills/solana-dev/references/security.md`.

## Riesgos

- **Kamino en devnet sin probar.** Hay reserves cuyo mint coincide con el USDC de Circle, pero no se verificó que acepten depósitos ni que permitan rescatar todo. Por eso H7 va último y tiene salida alternativa.
- **Refund del 100% con el dinero prestado.** Si el reserve no tiene liquidez al rescatar, el **Refund** no se puede pagar entero. En mainnet esto exige un límite de exposición; en la demo se asume.
- **Reloj de la cadena.** La ventana de 30 segundos se compara contra el reloj de devnet, que puede diferir del reloj del celular. Hay que medir el desfase y fijar la tolerancia.
