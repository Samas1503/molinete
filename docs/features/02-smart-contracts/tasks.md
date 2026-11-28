# 02. Smart contracts: tareas

Comandos, desde `apps/contracts` y con el toolchain en el `PATH` (ver `AGENTS.md`):

```bash
NO_DNA=1 anchor build
NO_DNA=1 anchor test
```

`anchor test` embebe el `.so` compilado: reconstruir antes de testear cada vez que cambia el programa.

## Preparación

- [ ] Leer `.agents/skills/solana-dev/references/programs/anchor.md`, `security.md` y `testing.md`.
- [ ] Quitar el contador de ejemplo (`initialize`, `increment`, `Counter`) y su test.
- [ ] Agregar `anchor-spl` con la misma versión exacta que `anchor-lang`.
- [ ] Helper de tests: crear un mint que haga de USDC en LiteSVM y fondear cuentas.

## H1. Compra y Escrow Vault

- [ ] Cuentas `Event` y `Ticket`, y errores.
- [ ] `create_event` con su **Escrow Vault**.
- [ ] `buy_ticket`.
- [ ] Tests: compra feliz, cupo agotado, saldo insuficiente.

## H2. Check-in con Session Key

- [ ] Definir los dos mensajes: la autorización de la **Session Key** (clave, **Ticket**, vencimiento) y el del **Dynamic QR** (**Ticket**, marca de tiempo).
- [ ] `check_in` con verificación de las dos instrucciones Ed25519.
- [ ] Tests: caso feliz, QR vencido, autorización vencida, autorización de un dueño anterior, QR firmado por otra clave, segundo **Check-in**, wallet de puerta no autorizada.
- [ ] Medir el desfase entre el reloj de devnet y el del dispositivo y fijar la tolerancia.

## H3. Cierre

- [ ] Fijar X, el plazo en horas después de la fecha (pregunta abierta del equipo).
- [ ] `settle_event`, `cancel_event`, `claim_refund` con sus dos vías.
- [ ] Tests: liquidar antes de fecha, sin **Check-ins**, cancelado y fuera de plazo; **Refund** con **Event** activo, tras cancelación, tras vencimiento, con **Event** liquidado y por duplicado.

## H4. Resale

- [ ] `list_resale`, `buy_resale`, `cancel_listing`.
- [ ] Tests: precio sobre el tope, compra feliz con royalty, **Check-in** con la autorización del vendedor rechazado después de la **Resale**.

## H5. Bar Cashless

- [ ] Cuenta `BarBalance`.
- [ ] `top_up_bar`, `pay_bar`, `withdraw_bar_balance`.
- [ ] Tests: pago feliz, pago sobre el saldo, retiro total.
- [ ] Acreditar el cashback del **Check-in** en `BarBalance`.

## Despliegue

- [ ] Desplegar en devnet y fijar la dirección en `Anchor.toml` y en `declare_id!`. Requiere tu aprobación explícita: es una transacción con una wallet tuya.
- [ ] Generar el cliente TypeScript con Codama a partir del IDL, para `apps/web`.

## H6. Yield real

- [ ] Probar a mano un depósito y un rescate en un reserve de Kamino en devnet con el USDC de Circle. Si falla, saltar a la última tarea.
- [ ] CPI de depósito al comprar y de rescate al liquidar y reembolsar.
- [ ] `fund_bonus`.
- [ ] Calcular **Yield Cashback** por **Ticket** al hacer **Check-in**.
- [ ] Alternativa: **Escrow Vault** con USDC directo y cashback solo de **Organizer Bonus**.

## Cierre de la feature

- [ ] Pasar la lista de `security.md` y la skill `vulnhunter` sobre el programa.

## Stretch

- [ ] Postergación de fecha (`reschedule_event`) con ventana de reembolso voluntario y límites.
- [ ] Adelanto con garantía.
