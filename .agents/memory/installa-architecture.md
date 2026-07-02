---
name: Installa monorepo architecture
description: Platform overview, folder layout conventions, and where key docs and rules live
---

## Platform
Installa — SaaS for sign installation management. Three surfaces: customer web dashboard, admin web dashboard, installer mobile app.

## Monorepo layout
- `apps/web` → `@installa/web` — React + Vite web app
- `apps/mobile` → `@installa/mobile` — Expo mobile app
- `packages/ui` → `@installa/ui` — shared component library
- `packages/api` → `@installa/api` — typed API hooks + Zod schemas
- `packages/database` → `@installa/database` — Drizzle schema + queries
- `packages/types` → `@installa/types` — domain types only (no runtime)
- `packages/utils` → `@installa/utils` — pure utility functions
- `packages/config` → `@installa/config` — TS presets, ESLint, Tailwind preset, env schema
- `artifacts/api-server` — Express API server (existing)

## Key rules
- All AI assistants must read `docs/11_AI_RULEBOOK.md` before any changes.
- Claude sessions must also read `docs/13_CLAUDE_RULES.md`.
- ADRs live in `docs/10_DECISIONS.md` — append-only.
- OpenAPI spec at `lib/api-spec/openapi.yaml` is the API contract source of truth.
- Never run `pnpm dev` at workspace root — use Replit Workflows.

**Why:** Foundation-first approach before any feature development. Established in July 2026.
