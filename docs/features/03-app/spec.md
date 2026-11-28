# 03. App

## Objetivo

La interfaz con la que **Attendee**, puerta, barra y **Organizer** usan el programa. Tiene que sostener el guion de demo completo desde un celular y una notebook.

## Dónde vive

- `apps/web`: pantallas (Next.js 16, App Router).
- `apps/api`: catálogo de **Events** y servicios que necesitan claves secretas (Hono).

## Pantallas

| Ruta | Quién | Qué hace |
|---|---|---|
| `/eventos` | **Attendee** | Catálogo de **Events**, con búsqueda por texto y **Voice Search** |
| `/eventos/[id]` | **Attendee** | Detalle, cupo restante leído de la cadena, compra, **Tickets** en **Resale** |
| `/mis-tickets` | **Attendee** | Sus **Tickets**: mostrar **Dynamic QR**, publicar **Resale**, pedir **Refund**. Su **Bar Cashless**: saldo, recarga, pagar, retirar |
| `/puerta` | Puerta | Escanea el **Dynamic QR** con la cámara y envía el **Check-in** |
| `/barra` | Barra | Carga un importe y muestra un QR de cobro |
| `/organizador` | **Organizer** | Crear **Events**, fondear **Organizer Bonus**, liquidar, cancelar |

## Alcance MVP

### Base

- Conexión de wallet por Wallet Standard (Phantom, Solflare, Backpack) con un único cliente de Solana para toda la app.
- Cliente TypeScript del programa generado con Codama a partir del IDL.
- Cada transacción muestra estado (firmando, enviada, confirmada), la firma con enlace al explorador y un error entendible.

### Attendee

- Ver el catálogo y el detalle de un **Event**.
- Comprar un **Ticket**. Si no tiene USDC, se le ofrece el **On-ramp** (feature 4b).
- Mostrar el **Dynamic QR**: la primera vez autoriza una **Session Key** para ese **Ticket** con una sola firma; desde ahí el código se renueva solo cada 30 segundos, con cuenta regresiva.
- Publicar y cancelar una **Resale**; comprar una **Resale**. Un precio sobre el tope se rechaza y el rechazo se ve.
- Pagar en barra: escanea el QR de cobro, ve el importe y firma.
- Retirar el saldo de **Bar Cashless**, y luego **Off-ramp** opcional (feature 4b).
- Pedir **Refund** cuando el **Event** se canceló o venció sin liquidarse.
- Ver su cashback separado en **Yield Cashback** y **Organizer Bonus**.

### Puerta

- Escanear con la cámara. QR vigente: aprobado y cashback acreditado. Captura vieja, QR de un dueño anterior o **Ticket** ya ingresado: rechazado, con el motivo.

### Barra

- Ingresar importe y mostrar el QR de cobro; ver la confirmación del pago.

### Organizer

- Formulario para crear un **Event**: datos de catálogo (nombre, descripción, imagen, fecha) y parámetros de cadena (cupo, precio, tope de **Resale**, bonus, wallet de puerta).
- Acciones sobre sus **Events**: fondear bonus, liquidar, cancelar.
- Ver vendidos, ingresados y saldo del **Escrow Vault**, leídos de la cadena.

### API

- `GET /events` y `GET /events/:id`: catálogo desde Supabase.
- `POST /events`: registra los datos de catálogo de un **Event** después de comprobar que la cuenta existe en la cadena y pertenece al programa.
- Los endpoints de voz están en la feature 4a.

## Stretch

- Notificación en vivo en `/barra` y `/puerta` por suscripción a la cuenta.
- Historial de movimientos del **Attendee**.
- Transacciones sin SOL para el **Attendee** (fee patrocinado).

## Fuera de alcance

- App nativa, modo sin conexión, cuentas con email y contraseña.
- Reportes de ventas en base de datos: los números del **Organizer** salen de la cadena.

## Criterios de aceptación

Son los pasos del guion, ejecutados en devnet contra el programa desplegado:

1. Un **Attendee** compra un **Ticket** y el saldo del **Escrow Vault** sube por el precio; la wallet del **Organizer** no recibe nada.
2. Publicar una **Resale** a +50% muestra el rechazo del programa. A +10% se concreta y el **Ticket** aparece en `/mis-tickets` del comprador.
3. El **Dynamic QR** se renueva solo, sin pedir otra firma. En `/puerta`, una captura de un QR de más de 30 segundos rebota. El QR del dueño anterior a la **Resale** rebota. El QR vigente aprueba y acredita cashback.
4. El **Attendee** paga un consumo escaneando el QR de `/barra` y retira el resto.
5. En un segundo **Event**, el **Organizer** cancela y el **Attendee** recibe el **Refund** completo.
6. `pnpm lint` y `pnpm build` pasan, y web y API están publicadas en Vercel.

## Riesgos

- **Session Key en el navegador.** Si el **Attendee** cambia de dispositivo o borra los datos del navegador, pierde la clave y tiene que autorizar una nueva. Hay que contemplarlo en la pantalla del QR.

- **Cámara en el celular.** El navegador solo da acceso a la cámara en HTTPS: hay que probar `/puerta` y el pago de barra en la URL publicada, no solo en local.
- **Versión de transacción.** La guía de `solana-dev` usa transacciones v1 por defecto, pero una wallet que no las soporte rechaza la firma. Hay que comprobarlo en la wallet de la demo y, si hace falta, usar v0.
- **Catálogo y cadena desalineados.** Un **Event** creado en la cadena cuyo registro en la API falla no aparece en el catálogo. El panel del **Organizer** debe permitir reintentar el registro.
