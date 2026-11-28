# Features

El desarrollo de Molinete se divide en cuatro features. Cada carpeta tiene tres archivos:

- `spec.md`: objetivo, alcance (MVP, stretch, fuera de alcance) y criterios de aceptación.
- `tasks.md`: checklist ordenado por dependencia.
- `decisions.md`: decisiones tomadas con su porqué, y preguntas abiertas.

Los términos en negrita (**Ticket**, **Escrow Vault**, **Check-in**) están definidos en [`GLOSSARY.md`](../../GLOSSARY.md).

| # | Feature | Vive en | Depende de |
|---|---|---|---|
| 1 | [Landing](./01-landing/spec.md) | `apps/web` (ruta `/`) | nada |
| 2 | [Smart contracts](./02-smart-contracts/spec.md) | `apps/contracts` | nada |
| 3 | [App](./03-app/spec.md) | `apps/web`, `apps/api` | 2 |
| 4a | [ElevenLabs: Voice Search](./04-integrations/elevenlabs/spec.md) | `apps/web`, `apps/api` | catálogo de 3 |
| 4b | [Pollar: On-ramp y Off-ramp](./04-integrations/pollar/spec.md) | `apps/web` | wallet de 3 |

Landing y Smart contracts no dependen de nada y pueden empezar en paralelo.

## Decisiones que cruzan todas las features

- **Red:** devnet. No se apunta a mainnet.
- **Moneda:** el USDC de Circle en devnet, mint `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU`. Lo exige Pollar: su sandbox entrega y recibe ese mint.
- **Precios de la demo:** chicos. El sandbox de Pollar vende entre 1 y 5 USDC por orden y hasta 20 USDC por día por wallet. Un **Ticket** de demo ronda los 3 USDC; los montos del guion del dossier (seguro de 2 USDC, cashback de 3 USDC) se escalan en proporción.
- **Wallet del Attendee:** propia (Phantom, Solflare o Backpack) por Wallet Standard. Firma las transacciones del programa y el **Dynamic QR**, e inicia sesión en Pollar para las rampas.
- **Datos:** Supabase en la nube guarda solo el catálogo (nombre, descripción, imagen, fecha y dirección del **Event**). Cupo, dueños de **Tickets** y saldos se leen siempre de la cadena.
- **Deploy:** web y API en Vercel, como dos proyectos.
- **Idioma:** documentación e interfaz en español; código en inglés.

## Guion de demo y qué feature lo sostiene

| Tramo | Qué se muestra | Features |
|---|---|---|
| 0:00 a 0:25 | El problema, con los casos reales | 1 |
| 0:25 a 0:55 | **On-ramp** en pesos, compra del **Ticket** con **Weather Insurance**, fondos en el **Escrow Vault** | 4b, 3, 2 |
| 0:55 a 1:25 | **Resale** a +50% rechazada, a +10% aceptada; captura vieja rebota; **Check-in** con cashback | 3, 2 |
| 1:25 a 2:00 | Pago en **Bar Cashless**, retiro y **Off-ramp**; segundo **Event** cancelado con **Refund** e indemnización | 3, 2, 4b |

**Voice Search** (4a) entra al inicio del segundo tramo: el **Attendee** dicta la búsqueda y llega al **Event**.

## Cuentas y claves que hay que crear

Cada `tasks.md` empieza por las suyas. Ninguna clave va al repositorio: se cargan como variables de entorno.

- Supabase (proyecto en la nube)
- ElevenLabs (API key)
- OpenCode (key de la suscripción Go)
- Pollar (app en modo Test con Solana habilitado y el proveedor Pollar Sandbox activado)
- Vercel (dos proyectos: web y api)
