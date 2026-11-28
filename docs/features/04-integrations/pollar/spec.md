# 04b. Pollar: On-ramp y Off-ramp

## Objetivo

Que el **Attendee** entre y salga en pesos: paga su **Ticket** desde su banco sin tener cripto antes (**On-ramp**) y se lleva a su cuenta lo que no gastó o lo que se le reembolsó (**Off-ramp**). Es lo que vuelve creíble el "retiro en un clic".

## Dónde vive

`apps/web`, con el SDK de Pollar (`@pollar/core`, `@pollar/react` y `@pollar/solana-wallet-standard-adapter`, versión 0.12, API v3).

## Cómo funciona en modo Test

La app de Pollar corre en modo Test, que usa devnet. Ahí no hay puentes entre cadenas: el proveedor **Pollar Sandbox** compra y vende directamente el USDC de Circle en devnet contra ARS, con una transferencia bancaria simulada y sin KYC.

El **Attendee** inicia sesión en Pollar con su propia wallet (Sign In With Solana).

### On-ramp

1. La app pide rutas y una cotización de ARS a USDC.
2. El **Attendee** elige la cotización y se crea la orden.
3. La orden devuelve una acción de transferencia bancaria con un enlace al comprobante del sandbox. Ahí se presiona "Simulate transfer".
4. El USDC llega a la wallet en unos segundos y la app sigue con la compra del **Ticket**.

### Off-ramp

1. La app cotiza USDC a ARS y crea la orden con titular y número de cuenta (cualquier número: el pago es simulado).
2. La wallet del **Attendee** firma el envío del USDC con el memo de la orden.
3. La orden se completa cuando el sandbox ve el envío.

## Límites del sandbox

Condicionan los precios de la demo.

| | ARS |
|---|---|
| Compra por orden | 1.450 a 7.250 (1 a 5 USDC) |
| Venta por orden | 1.450 a 145.000 (1 a 100 USDC) |
| Tipo de cambio | 1 USDC = 1.450 ARS |
| Tope de compra | 20 USDC por día por wallet |

- La comisión figura en la tabla del sandbox como "145 + 1% / 2%" (compra / venta). El importe exacto sale de la cotización.
- La liquidez del sandbox es limitada: si no puede pagar un **On-ramp**, la cotización se rechaza con `NO_LIQUIDITY`. Los **Off-ramps** la reponen.
- Ciertos centavos disparan errores simulados (`.13` error, `.66` reembolsado, `.77` vencido, entre otros): los importes de la demo no deben terminar en esos valores.

## Alcance MVP

- Inicio de sesión en Pollar con la wallet conectada.
- **On-ramp** desde el detalle del **Event** ("Pagar con pesos") cuando el USDC no alcanza, y desde la recarga de **Bar Cashless**.
- **Off-ramp** desde `/mis-tickets` después de retirar el saldo de **Bar Cashless** o de recibir un **Refund**.
- Seguimiento de la orden en pantalla, con sus estados y errores.
- Reanudar órdenes abiertas al volver a la app.

## Stretch

- Otras monedas del sandbox (PEN, COP, USD).
- Comprar con pesos y **Ticket** en un solo paso visible, encadenando **On-ramp** y compra.

## Fuera de alcance

- Modo Live, dinero real y KYC.
- Wallets creadas por Pollar con email o Google.

## Criterios de aceptación

- Con una wallet sin USDC, "Pagar con pesos" termina con USDC en la wallet y el **Ticket** comprado.
- Después de retirar el saldo de **Bar Cashless**, el **Off-ramp** completa la orden y el USDC sale de la wallet.
- Una cotización rechazada (por ejemplo `NO_LIQUIDITY`) muestra un mensaje entendible y permite reintentar.
- La clave secreta de Pollar, si se usa, no llega al navegador.

## Riesgos

- **Wallet propia y firma del Off-ramp.** La documentación dice que una wallet externa firma en la wallet conectada, pero no se probó el circuito completo con Phantom en modo Test. Es la primera prueba a hacer.
- **Tope de 5 USDC por orden.** Dos **Tickets** de 3 USDC no entran en una sola orden de **On-ramp**. La demo compra de a uno, o el precio baja.
- **Liquidez del sandbox compartida.** Otros equipos del hackathon usan el mismo sandbox. Conviene fondear las wallets de demo con anticipación y no depender de un **On-ramp** en vivo sin plan alternativo (USDC del faucet de Circle).
