# IdleGame

Browser-based incremental RPG prototype, client-only (no backend), saved to
`localStorage`. The final theme and structure are undecided: woodcutting, mining,
inventory, tools and the shop are prototype scaffolding, not product requirements.
Repo rules for agents live in `AGENTS.md`; read it, plus `GAME_DESIGN.md` and
`ARCHITECTURE.md`, before changing gameplay.

Stack (installed versions): React 19.2, TypeScript 5.9, Vite 6.4, Tailwind CSS 4.2
(via `@tailwindcss/postcss`), React Router 7 (`react-router-dom` 7.18). Unit tests:
Vitest 4.1. Browser tests: Playwright 1.61 (Chromium). CI uses Node 24.

## Structure

```text
src/
  game/         Pure, deterministic rules + *Config.ts economy values (with *.test.ts)
  lib/          Resource/tool definitions and XP math (with tests)
  persistence/  Versioned save (`idlegame.save`), validation, legacy migration
  context/      GameContext: React state, timers, clock, save coordination
  pages/        Routed screens (Home, Character, Woodcutting, Mining, Inventory, Shop)
  components/   Navbar, Footer, Notifications
  App.tsx       GameProvider + routes;  main.tsx  entry
e2e/            Playwright smoke and journey tests (smoke.spec.ts)
```

## How to check a change

Same order as CI (`.github/workflows/validate.yml`):

```bash
npm ci                 # clean install
npm run lint           # eslint . — passes with no output
npm run type-check     # tsc -b --pretty false — passes with no output
npm run test           # vitest run — 11 files, 141 tests passed (Dec 2026)
npm run build          # tsc -b && vite build — ends with "✓ built"
npm run test:e2e       # Playwright; 13 passed. First run: npx playwright install chromium
```

All six passed on 2026-12-06. Run locally with `npm run dev` (Vite, usually
http://localhost:5173). Playwright starts its own dev server on
http://127.0.0.1:4173.

## Rules a newcomer would break

- One GitHub issue per branch/PR; no mechanics beyond the issue, no speculative
  backlog. Don't turn an open question in `GAME_DESIGN.md` into a feature.
- Gameplay rules stay out of React components: put them in `src/game/`, pass time
  in as an argument (never read the clock inside domain code), and keep economy
  numbers in the `*Config.ts` files.
- Enforce rules in domain commands, not only by disabling buttons.
- Spendable balances (`gold`, `inventory`, Mastery) are separate from lifetime
  totals (`wcXp`, `wcLogs`, Training XP); don't spend from lifetime stats.
- Keep fractional progress; completed items use floor rounding. Offline gathering
  is capped at eight hours and must not be awarded twice on reload.
- Any change to saved state needs a save-version bump and a tested migration.
  Wiping or resetting player progress is never an acceptable migration.
  Persistence tests use the `StorageLike` adapter, not browser globals.
- Add unit tests for resource, XP, upgrade and offline-progress calculations.
- Gameplay changes need written manual playtest steps; passing tests never mean
  "it's fun".
- Don't change the stack, swap engines, or add a backend, auth or payments
  without an approved issue.
