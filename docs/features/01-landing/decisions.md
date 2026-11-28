# 01. Landing: decisiones

## Tomadas

### D1. La landing es una ruta del mismo Next.js

**Decisión:** la landing es `/` en `apps/web`; la app vive en sus propias rutas.
**Por qué:** un solo deploy y una sola configuración. La separación entre landing y app es de rutas, no de código.
**Descartado:** un `apps/landing` aparte, que duplica configuración y suma un deploy.

### D2. El contenido sale del dossier

**Decisión:** casos, cifras y matriz se toman de `docs/INVESTIGACION_Y_PROPUESTA.md`.
**Por qué:** ya están relevados y son el argumento de la demo; evita cifras inventadas.

## Supuestos (no consultados)

- Voice Search se ubica en el catálogo de la app (`/eventos`) y no en el hero. Si se quiere en el hero, es un cambio chico: el mismo componente.

## Abiertas

- Identidad visual: paleta, tipografía y logo.
- Texto exacto del hero.
