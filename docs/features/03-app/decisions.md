# 03. App: decisiones

## Tomadas

### D1. Wallet propia del Attendee

**Decisión:** Phantom, Solflare o Backpack por Wallet Standard.
**Por qué:** firma las transacciones del programa y la autorización de la **Session Key**, y la misma wallet inicia sesión en Pollar.
**Nota:** se conecta por Wallet Standard con `@solana/kit`, no con `@solana/wallet-adapter`, que la guía de `solana-dev` desaconseja para proyectos nuevos. Responde la pregunta de stack de `DECISIONES_MVP.md`.
**Descartado:** login de Pollar con email o Google. Es mejor para público no cripto, pero la documentación de Pollar solo ofrece `sendPayment` para esa wallet en Solana, no firma de transacciones arbitrarias, así que no está claro que pueda usar el programa. No se probó.

### D2. Supabase solo para el catálogo

**Decisión:** la base guarda nombre, descripción, imagen, fecha y dirección del **Event**. Cupo, dueños y saldos se leen de la cadena.
**Por qué:** lo que importa no puede quedar desincronizado, porque no está copiado.
**Descartado:** copiar **Tickets** y ventas a la base para reportes; y catálogo solo en la cadena sin base de datos.

### D3. Panel completo para el Organizer

**Decisión:** el **Organizer** crea **Events** desde un formulario, además de las acciones de cierre.
**Descartado:** crear los **Events** de demo con un script y dejar solo los botones de cierre.

### D4. Web y API en Vercel

**Decisión:** dos proyectos de Vercel, uno por app.
**Descartado:** API en otro proveedor como proceso Node permanente, y demo solo local.

### D5. Proyecto de Supabase en la nube

**Decisión:** proyecto hosteado, no `supabase start` local.
**Por qué:** no ocupa disco en la máquina de desarrollo y sirve tal cual para la demo pública.

## Supuestos (no consultados)

- La web nunca habla con Supabase directamente: solo la API, con la clave de servicio.
- Cliente de Solana según la guía de `solana-dev`: `@solana/kit` con plugins, `@solana/react` y cliente del programa generado con Codama.
- Rutas en español (`/eventos`, `/mis-tickets`, `/puerta`, `/barra`, `/organizador`).

## Abiertas

- Cómo prueba la API que quien registra un **Event** es su **Organizer**. Propuesta: un mensaje firmado por la wallet del **Organizer**.
- Librería de lectura de QR con cámara.
- Dónde se alojan las imágenes de los **Events**. Propuesta: Supabase Storage.
- Quién paga el SOL de las comisiones del **Attendee** en la demo. Propuesta: fondear a mano las wallets de demo.
