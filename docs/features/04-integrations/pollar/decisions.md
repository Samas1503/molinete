# 04b. Pollar: decisiones

## Tomadas

### D1. On-ramp y Off-ramp en el MVP

**Decisión:** las dos rampas son obligatorias.
**Por qué:** el **Off-ramp** cierra el relato de que el saldo no queda retenido: vuelve al banco del **Attendee**.
**Descartado:** solo **On-ramp**, y **Off-ramp** como stretch.

### D2. Wallet propia, no la de Pollar

**Decisión:** el **Attendee** inicia sesión en Pollar con su propia wallet.
**Por qué:** la misma wallet firma las transacciones del programa y autoriza la **Session Key** (ver feature 3, D1).

### D3. Modo Test con Pollar Sandbox

**Decisión:** la app de Pollar corre en modo Test.
**Por qué:** el programa está en devnet, y en modo Test el sandbox opera el USDC de Circle en devnet sin dinero real ni KYC.
**Efecto:** fija el mint de USDC de todo el proyecto y limita los precios de la demo.

### D4. Pollar va dentro de integrations

**Decisión:** `docs/features/04-integrations/pollar/`, junto a ElevenLabs.
**Descartado:** una quinta feature aparte.

## Supuestos (no consultados)

- Moneda de la demo: ARS.
- Las rampas se ejecutan desde el navegador con el SDK, no desde `apps/api`.

## Abiertas

- Si se usa el componente `<RampWidget>` de Pollar o una interfaz propia sobre `@pollar/core`. Propuesta: empezar por el widget y reemplazarlo solo si no encaja.
- Precio final de los **Tickets** de demo.
