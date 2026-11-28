# 03. App: tareas

Antes de escribir código Next.js, leer la guía correspondiente en `apps/web/node_modules/next/dist/docs/`. Para el cliente de Solana, seguir `.agents/skills/solana-dev/references/frontend.md` y `kit/react.md`.

## Cuentas y configuración

- [ ] Crear el proyecto de Supabase en la nube y la tabla de catálogo de **Events**.
- [ ] Variables de entorno de `apps/api`: URL y clave de servicio de Supabase, RPC de devnet, dirección del programa, origen permitido de la web.
- [ ] Variables de `apps/web`: URL de la API, RPC de devnet, dirección del programa.
- [ ] `.env.example` en cada app, sin valores reales.

## Base

- [ ] Instalar el cliente de Solana (`@solana/kit`, plugins de RPC y wallet, `@solana/react`) en `apps/web`.
- [ ] `providers.tsx` con un único cliente y `layout.tsx` envuelto en él.
- [ ] Botón de conexión de wallet.
- [ ] Integrar el cliente Codama del programa (depende de la feature 2, despliegue).
- [ ] Componente de estado de transacción: firmando, enviada, confirmada, error.
- [ ] Comprobar si la wallet de la demo firma transacciones v1; si no, configurar v0.

## API

- [ ] `GET /events` y `GET /events/:id`.
- [ ] `POST /events` con verificación de la cuenta en la cadena.
- [ ] Adaptar `apps/api` para Vercel y publicarla.

## Attendee

- [ ] `/eventos`: catálogo con búsqueda por texto.
- [ ] `/eventos/[id]`: detalle con cupo leído de la cadena y compra.
- [ ] `/mis-tickets`: listado de **Tickets** del **Attendee**.
- [ ] **Session Key**: generarla en el dispositivo, pedir la firma de autorización una vez por **Ticket** y guardarla.
- [ ] **Dynamic QR**: renovación automática cada 30 segundos con cuenta regresiva, y reautorización si falta la clave.
- [ ] **Resale**: publicar, cancelar, comprar; mostrar el rechazo por tope.
- [ ] **Bar Cashless**: saldo desglosado, recarga, pago escaneando el QR de cobro, retiro.
- [ ] **Refund**, por cancelación y por vencimiento.

## Puerta y barra

- [ ] Elegir la librería de lectura de QR con cámara.
- [ ] `/puerta`: escaneo, envío de `check_in`, resultado con motivo de rechazo.
- [ ] `/barra`: importe, QR de cobro, confirmación.
- [ ] Probar cámara y escaneo en un celular real sobre la URL publicada.

## Organizer

- [ ] `/organizador`: formulario de creación (transacción y luego registro en la API, con reintento).
- [ ] Acciones: fondear bonus, liquidar, cancelar.
- [ ] Indicadores leídos de la cadena: vendidos, ingresados, saldo del **Escrow Vault**.

## Cierre de la feature

- [ ] Crear dos **Events** de demo desde el panel: uno que se realiza y uno que se cancela.
- [ ] Ensayar el guion completo en devnet con cronómetro.
- [ ] `pnpm lint` y `pnpm build`.
