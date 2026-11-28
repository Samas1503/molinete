# Molinete 🎟️⚡

**Pase Financiero *All-In* para Eventos sobre Solana**  
*Ticketing Anti-Falsificación + Escrow DeFi con Yield + Seguro Paramétrico + Barra Cashless Sin Saldo Secuestrado.*

Proyecto desarrollado para la **Dev3pack Global Hackathon (27–29 Noviembre 2026)** — *Build Station Jujuy Dev & Superteam Argentina*.

---

## 🏆 Tracks Objetivo
- **Best App Overall on Solana**
- **Best DeFi App on Solana**

## 🎯 ¿Qué resuelve Molinete?
1. **Anti-Falsificación y Cupo Auditable:** `max_supply` inmutable on-chain + **QR dinámico firmado (`Ed25519`)** por la wallet del titular actual que rota cada 30 segundos (adiós capturas de pantalla, PDFs clonados y *overbooking*).
2. **Escrow DeFi Anti-Rug + Yield para el Asistente:** Los pagos en **USDC** quedan resguardados en un *Vault* on-chain hasta que ocurra el evento. Si se cancela, reembolso 100% instantáneo (`claim_refund`). Si el evento se realiza, el rendimiento (*yield*) generado vuelve al fan como cashback para consumir en barra.
3. **Seguro Paramétrico Climático:** Cobertura opcional en el mismo ticket liquidada automáticamente por oráculo ante suspensión o tormenta severa.
4. **Reventa P2P Atómica con Tope (+10%):** Intercambio `USDC ↔ Ticket` en una sola transacción sin riesgo de estafa en redes sociales y con techo de precio impuesto por smart contract.
5. **Barra Cashless No-Custodia:** Consumo dentro del predio con el mismo QR dinámico y retiro libre en 1 clic del saldo sobrante (sin plazos de caducidad ni comisiones abusivas).

## 📚 Documentación e Investigación
- 📄 [Propuesta Estratégica y Relevamiento de Antecedentes (Markdown)](./docs/INVESTIGACION_Y_PROPUESTA.md)
- 📑 [Dossier Ejecutivo y Matriz Competitiva (PDF)](./docs/PROPUESTA_MOLINETE_SOLANA.pdf)
- 🧩 [Features: alcance, tareas y decisiones](./docs/features/README.md)
- 📖 [Glosario del dominio](./GLOSSARY.md)
- 🧩 [Decisiones del MVP (borrador para discutir)](./docs/DECISIONES_MVP.md)
- ⚖️ [Análisis crítico por debate multi-modelo](./docs/ANALISIS_DEBATE.md)

## 🏗️ Estructura del monorepo

Monorepo con pnpm workspaces. Todo el código vive en `apps/`:

```
apps/
  web/        Frontend Next.js 16 (App Router, Tailwind, Turbopack)
  api/        Backend Hono + TypeScript (Node), corre en :3001
  contracts/  Programas Anchor 1.2 (Rust, tests con LiteSVM)
```

### Requisitos

- Node.js >= 20.18 y pnpm 12
- Solana CLI 4.1.x (`sh -c "$(curl -sSfL https://release.anza.xyz/v4.1.2/install)"`)
- Anchor CLI vía avm (`cargo install --git https://github.com/otter-sec/anchor avm --force --locked && avm install latest && avm use latest`)
- Los binarios quedan en `~/.local/share/solana/install/active_release/bin` y `~/.cargo/bin`; agregarlos al `PATH`.

### Comandos

```bash
pnpm install          # instalar dependencias del workspace
pnpm dev              # web + api en paralelo
pnpm dev:web          # solo Next.js en http://localhost:3000
pnpm dev:api          # solo Hono API en http://localhost:3001
pnpm build            # build de web y typecheck de api
pnpm lint             # lint/typecheck de web y api

cd apps/contracts
anchor build          # compilar el programa (usa NO_DNA=1 desde agentes)
anchor test           # tests LiteSVM (cargo test)
```

Las skills de Solana para agentes están en `.agents/skills/` (ver `skills-lock.json`).

## 📜 Licencia
Open Source — MIT License.
