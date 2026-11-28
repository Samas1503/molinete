# Molinete — agent guide

Monorepo pnpm workspaces. Todo el código en `apps/`:

- `apps/web` — Next.js 16.4 (App Router, Tailwind 4, Turbopack, React 19). Tiene su propio `AGENTS.md` generado por Next: leer `node_modules/next/dist/docs/` antes de escribir código Next; esta versión difiere del training data.
- `apps/api` — Hono 4 + tsx, Node runtime, puerto 3001. `lint`/`build` son `tsc --noEmit`.
- `apps/contracts` — Anchor 1.2.2 workspace, programa `molinete`. Tests nativos Rust con LiteSVM (`cargo test`); no hay tests TS.

## Verificación

- `pnpm install` en la raíz, luego `pnpm build` y `pnpm lint` deben pasar.
- Anchor: `cd apps/contracts && NO_DNA=1 anchor build && NO_DNA=1 anchor test`. `anchor test` = `cargo test` y embebe el `.so` vía `include_bytes!`: rebuildear antes de testear tras cambiar el programa.
- Prefijar `NO_DNA=1` en comandos anchor/surfpool (somos operador no humano).

## Toolchain (no está en PATH por defecto)

- Solana CLI 4.1.2: `~/.local/share/solana/install/active_release/bin`
- avm/anchor: `~/.cargo/bin` (avm gestiona anchor 1.2.2)
- Exportar: `export PATH="$HOME/.local/share/solana/install/active_release/bin:$HOME/.cargo/bin:$PATH"`

## Convenciones

- Package manager: pnpm 12 (`packageManager` en root package.json). No usar npm/yarn.
- `allowBuilds` de pnpm vive en `pnpm-workspace.yaml` raíz; no crear `pnpm-workspace.yaml` anidados (create-next-app crea uno en apps/web — borrarlo y mergear al raíz).
- Skills Solana instaladas en `.agents/skills/` (solana-dev, solana-kit, metaplex, vulnhunter), pineadas en `skills-lock.json`. La skill `solana` de QuickNode se removió por auditoría Critical Risk; no reinstalarla.
- Commits en español o inglés, estilo lowercase imperativo (ver git log).
