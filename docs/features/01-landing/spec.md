# 01. Landing

## Objetivo

Que el jurado entienda en menos de 30 segundos qué problema resuelve Molinete y pueda entrar a la app con un clic. Es el primer tramo del guion de demo.

## Dónde vive

Ruta `/` de `apps/web`. Es el mismo Next.js que la app; no hay proyecto ni deploy aparte.

## Alcance MVP

1. **Hero:** propuesta en una frase, subtítulo y botón "Ver eventos" que lleva a `/eventos`.
2. **El problema:** tres casos reales del dossier con su cifra: Bad Bunny en el Estadio Azteca (2.155 afectados), Brava Madrid (multa de 96.000 euros por retener saldo cashless) y las cancelaciones sin devolución en Argentina.
3. **Cómo funciona:** cuatro pilares, uno por tarjeta: cupo auditable y **Dynamic QR**, **Escrow Vault** con **Yield Cashback**, **Resale** con tope, **Bar Cashless** sin saldo retenido. El **Weather Insurance** no se presenta como disponible: quedó fuera del MVP.
4. **Comparación:** tabla breve "hoy" contra "con Molinete", tomada de la matriz del dossier.
5. **Cierre:** segundo botón a `/eventos` y aclaración de que corre en devnet.

## Stretch

- Animaciones de entrada y de las tarjetas.
- Sección para **Organizers** con enlace a `/organizador`.

## Fuera de alcance

- Blog, páginas legales, formulario de contacto, internacionalización.
- Voice Search en el hero: vive en el catálogo de la app (ver `decisions.md`).

## Criterios de aceptación

- `/` se renderiza de forma estática (aparece como `○` en la salida de `next build`).
- Se lee bien en un celular de 360 px de ancho y en escritorio.
- Los dos botones llevan a `/eventos`.
- Toda cifra citada coincide con `docs/INVESTIGACION_Y_PROPUESTA.md`.
- No promete nada que el MVP no hace: ni seguro climático, ni un monto de cashback, ni una **Resale** imposible de esquivar.
- `pnpm lint` y `pnpm build` pasan.
- Está publicada en la URL de Vercel.
