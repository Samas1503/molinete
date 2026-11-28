# Molinete

Pase financiero all-in para eventos sobre Solana: ticketing anti-fraude, escrow con yield, seguro paramétrico y barra cashless no-custodia. Todos los montos en USDC.

## Actores

**Organizer**:
Persona o productora que crea un **Event** y recibe el capital de las entradas vendidas solo si el evento se realiza.
_Avoid_: productora, organizador (en inglés), promoter

**Attendee**:
Persona que compra un **Ticket** y asiste al **Event**. Es dueña de su saldo en todo momento.
_Avoid_: fan, asistente (en inglés), user, buyer

## Núcleo

**Event**:
Experiencia con fecha, cupo máximo (`max_supply`) inmutable y precio de entrada en USDC, creada por un **Organizer**.
_Avoid_: show, recital, evento (en inglés)

**Ticket**:
Derecho de ingreso a un **Event**, ligado a la wallet de su dueño actual. Existe exactamente uno por lugar vendido; nunca puede haber más que el `max_supply`.
_Avoid_: entrada, NFT ticket, pass

**Escrow Vault**:
Resguardo del dinero de las entradas vendidas. El **Organizer** no puede tocarlo hasta que el **Event** se realiza; si se cancela, vuelve íntegro a cada **Attendee**.
_Avoid_: vault, escrow a secas, pool de fondos

**Yield Cashback**:
Rendimiento real generado por el **Escrow Vault** mientras se espera el **Event**, acreditado al **Attendee** como saldo de la **Bar Cashless** al hacer **Check-in**.
_Avoid_: yield a secas, cashback a secas, rendimiento

**Organizer Bonus**:
Monto que el **Organizer** aporta por **Ticket** y que se acredita junto al **Yield Cashback** al hacer **Check-in**. Siempre se informa por separado del **Yield Cashback**: nunca se presenta como rendimiento.
_Avoid_: yield simulado, cashback extra, promo

## Acceso y consumo

**Dynamic QR**:
Código QR que prueba que quien lo muestra es el dueño actual del **Ticket**. Se renueva solo cada 30 segundos mediante una **Session Key**; una captura de pantalla es inválida.
_Avoid_: QR, QR estático, código

**Session Key**:
Clave temporal del dispositivo del **Attendee**, autorizada una sola vez por su wallet para un **Ticket**, que emite cada **Dynamic QR**. Deja de valer si el **Ticket** cambia de dueño.
_Avoid_: clave temporal, clave de sesión, delegación

**Check-in**:
Acto único e irreversible de ingreso al **Event** validando el **Dynamic QR** contra el dueño actual del **Ticket**. Habilita el **Yield Cashback**.
_Avoid_: ingreso, validación, scan

**Bar Cashless**:
Saldo en USDC del **Attendee** consumible dentro del predio. Cada consumo lo aprueba el **Attendee** por su importe exacto; lo no gastado se retira en un clic, sin costo ni vencimiento.
_Avoid_: barra, pulsera cashless, saldo

## Mercado secundario y riesgos

**Resale**:
Transferencia de un **Ticket** entre **Attendees** en una sola transacción atómica, con precio tope de +10% sobre el valor original y royalty al **Organizer**.
_Avoid_: reventa, secondary market, scalping

**Refund**:
Devolución del 100% del precio del **Ticket** al **Attendee** cuando el **Event** se cancela o vence sin haberse liquidado. Instantáneo, sin trámites.
_Avoid_: reembolso, devolución, chargeback

**Weather Insurance**:
Cobertura opcional pagada al comprar el **Ticket** que liquida una indemnización automática si un oráculo reporta suspensión o tormenta severa.
_Avoid_: seguro, insurance pool, cobertura paramétrica

## Dinero fiat

**On-ramp**:
Conversión de moneda local del **Attendee** en USDC en su wallet, para comprar un **Ticket** o recargar la **Bar Cashless**.
_Avoid_: cash-in, depósito, compra de cripto

**Off-ramp**:
Conversión de USDC del **Attendee** en moneda local en su cuenta bancaria, para retirar el saldo de la **Bar Cashless** o un **Refund**.
_Avoid_: cash-out, retiro a secas, venta de cripto

## Descubrimiento

**Voice Search**:
Búsqueda de **Events** dictada por el **Attendee** en lenguaje natural, que devuelve **Events** y cantidad de **Tickets** pedida. Solo busca: nunca compra ni firma.
_Avoid_: asistente de voz, agente, comando de voz
