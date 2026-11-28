# 04a. ElevenLabs: tareas

Depende del catálogo de la feature 3 (`GET /events`).

## Cuentas y configuración

- [ ] API key de ElevenLabs como variable de entorno de `apps/api`.
- [ ] Clave de OpenCode como variable de entorno de `apps/api`, junto con la URL base y el modelo, para poder cambiarlos sin tocar código.
- [ ] Probar la clave de OpenCode con una llamada directa al endpoint de chat y elegir el modelo de la lista que devuelve su API. Si responde 403, avisar antes de seguir.

## API

- [ ] `POST /voice/token`: pide el token de un solo uso a ElevenLabs.
- [ ] `POST /voice/search`: recibe el texto, llama al LLM y devuelve texto de búsqueda y cantidad.
- [ ] Parser de respaldo y límite de tiempo para la llamada al LLM.
- [ ] Búsqueda en el catálogo por similitud de nombre.
- [ ] Tests del parser con frases de ejemplo (cantidad en número y en letras, sin cantidad, sin nombre).

## Web

- [ ] Instalar `@elevenlabs/client` en `apps/web`.
- [ ] Botón de micrófono en `/eventos` con sus estados.
- [ ] Transcripción parcial en pantalla.
- [ ] Mostrar resultados y pasar la cantidad al detalle del **Event**.
- [ ] Permiso denegado y sin resultados.

## Cierre

- [ ] Probar en el celular de la demo sobre la URL publicada.
- [ ] Verificar que ninguna clave llega al navegador.
