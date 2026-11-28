# 04b. Pollar: tareas

Depende de la conexión de wallet de la feature 3. Referencia: https://docs.pollar.xyz (Ramps, Chain Support, Testnet Sandbox Anchor).

## Cuentas y configuración

- [ ] Crear la app en el panel de Pollar, en modo Test, con Solana habilitado.
- [ ] Activar el proveedor Pollar Sandbox en las rampas de la app.
- [ ] Cargar las claves de Pollar como variables de entorno (la pública en `apps/web`; la secreta, si hace falta, solo en `apps/api`).

## Prueba de factibilidad (antes de construir pantallas)

- [ ] Iniciar sesión en Pollar con Phantom en devnet.
- [ ] Completar un **On-ramp** de 1 USDC de punta a punta.
- [ ] Completar un **Off-ramp** de 1 USDC firmando con Phantom.
- [ ] Si alguno falla, avisar y decidir antes de seguir.

## On-ramp

- [ ] Instalar el SDK de Pollar en `apps/web`.
- [ ] Componente de **On-ramp**: cotización, creación de orden, enlace al comprobante y seguimiento.
- [ ] "Pagar con pesos" en `/eventos/[id]` cuando el USDC no alcanza, y continuar con la compra al llegar el USDC.
- [ ] **On-ramp** desde la recarga de **Bar Cashless**.

## Off-ramp

- [ ] Componente de **Off-ramp**: cotización, datos de la cuenta, firma del envío y seguimiento.
- [ ] "Retirar a mi banco" en `/mis-tickets` después del retiro de **Bar Cashless** y del **Refund**.

## Robustez

- [ ] Mensajes para cotización rechazada, orden vencida y falta de liquidez.
- [ ] Reanudar órdenes abiertas al volver a la app.
- [ ] Fijar los precios de los **Events** de demo dentro de los límites del sandbox y sin centavos que disparen errores simulados.
- [ ] Fondear las wallets de demo con USDC del faucet de Circle como plan alternativo.
