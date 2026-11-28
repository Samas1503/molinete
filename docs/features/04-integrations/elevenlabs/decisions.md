# 04a. ElevenLabs: decisiones

## Tomadas

### D1. Speech-to-text, sin agente

**Decisión:** se usa la transcripción en tiempo real de ElevenLabs (Scribe). No se usa su plataforma de agentes.
**Por qué:** lo que se quiere es dictar una búsqueda. Un agente solo se justifica si la app tiene que responder hablando o sostener una conversación.
**Descartado:** concierge conversacional de ventas y anuncios por voz en puerta y barra.

### D2. Un LLM interpreta la frase

**Decisión:** un LLM convierte el texto en una búsqueda estructurada.
**Por qué:** entiende frases libres ("conseguime un par para lo de...").
**Descartado:** solo parser propio, que tolera menos variaciones.

### D3. El LLM se consume por OpenCode

**Decisión:** endpoint compatible con OpenAI de OpenCode, con la suscripción Go.
**Por qué:** es la clave que el equipo ya tiene.
**Detalle:** URL base, modelo y clave van por variables de entorno, así cambiar de proveedor no toca código.

### D4. Parser de respaldo

**Decisión:** si el LLM falla o demora, un parser simple resuelve cantidad y nombre.
**Por qué:** la demo no puede depender de un tercero en vivo.

## Supuestos (no consultados)

- El micrófono vive en `/eventos`, no en la landing.
- La transcripción se hace desde el navegador con token de un solo uso, no subiendo el audio a la API.

## Abiertas

- Modelo concreto de OpenCode.
- Si la frase se envía al terminar de hablar por detección de silencio o al soltar el botón.
