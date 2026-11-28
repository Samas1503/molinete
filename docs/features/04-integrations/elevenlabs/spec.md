# 04a. ElevenLabs: Voice Search

## Objetivo

Que el **Attendee** encuentre un **Event** hablando: dice "buscame 2 entradas para el recital de..." y la app le muestra los **Events** que coinciden, con la cantidad ya cargada. **Voice Search** solo busca: nunca compra ni firma.

## Dónde vive

- `apps/web`: botón de micrófono en `/eventos` y transcripción en vivo.
- `apps/api`: emisión del token de ElevenLabs e interpretación de la frase. Las claves no salen del servidor.

## Cómo funciona

1. El **Attendee** toca el micrófono. La web pide un token de un solo uso a `POST /voice/token`.
2. La API lo obtiene de ElevenLabs con la API key (`POST https://api.elevenlabs.io/v1/single-use-token/realtime_scribe`).
3. La web abre la transcripción en tiempo real con `Scribe.connect` de `@elevenlabs/client` (modelo `scribe_v3_live`, idioma español, micrófono del navegador). El texto parcial se ve mientras habla.
4. Al terminar la frase, la web envía el texto a `POST /voice/search`.
5. La API le pide a un LLM que devuelva la búsqueda estructurada: texto a buscar y cantidad de **Tickets**. El LLM se consume por el endpoint compatible con OpenAI de OpenCode.
6. La API busca en el catálogo y responde los **Events** que coinciden y la cantidad.
7. Si el LLM falla o tarda demasiado, un parser de respaldo extrae la cantidad y el nombre.

No se usa un agente conversacional de ElevenLabs: la app no responde hablando ni repregunta.

## Alcance MVP

- Botón de micrófono con estados: inactivo, escuchando, procesando, error.
- Transcripción parcial visible.
- Resultado: lista de **Events** y cantidad cargada al entrar al detalle.
- Sin resultados: mensaje claro y la búsqueda por texto sigue disponible.
- Parser de respaldo.
- Permiso de micrófono denegado: mensaje y búsqueda por texto.

## Stretch

- Filtros dictados: fecha ("este sábado") y precio máximo.
- Respuesta hablada con text-to-speech.

## Fuera de alcance

- Comprar por voz, conversación de varios turnos, llamadas telefónicas.

## Criterios de aceptación

- Decir "buscame dos entradas para" seguido del nombre de un **Event** de demo muestra ese **Event** con cantidad 2.
- Decir un nombre que no existe muestra "sin resultados", sin error.
- Con la clave del LLM inválida, la misma frase igual devuelve el **Event** (actúa el parser de respaldo).
- Ni la API key de ElevenLabs ni la de OpenCode aparecen en el código que llega al navegador.
- Funciona en el celular de la demo sobre la URL publicada.

## Riesgos

- **Suscripción Go de OpenCode fuera de OpenCode.** La documentación indica que los modelos gratuitos responden 403 desde otros clientes y que hacen falta modelos pagos o suscripción Go. No se probó la clave desde `apps/api`: es la primera tarea.
- **Ruido en la demo.** En una sala con ruido la transcripción empeora. Ensayar con el micrófono real y tener la búsqueda por texto a mano.
- **Micrófono y HTTPS.** El navegador solo da el micrófono en HTTPS o en `localhost`.
