# Installa

A commercial SaaS platform for managing sign installation work — connecting customers, admin staff, and field installers in a single real-time system.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @installa/database run push` — push DB schema changes (dev only)
- `pnpm --filter @installa/database run generate` — generate migration files (pre-production)
- Required env: `DATABASE_URL` — Postgres connection string, `SESSION_SECRET` — session signing key

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- **Web app:** React 19 + Vite + Tailwind CSS
- **Mobile app:** Expo (React Native)
- **API:** Express 5
- **DB:** PostgreSQL + Drizzle ORM
- **Validation:** Zod (`zod/v4`), `drizzle-zod`
- **API codegen:** Orval (from OpenAPI spec → `lib/api-spec/openapi.yaml`)
- **Build:** esbuild (CJS bundle for server)

## Where Things Live

```
apps/
  web/            @installa/web       Customer & admin web dashboard (React + Vite)
  mobile/         @installa/mobile    Installer mobile app (Expo)

packages/
  ui/             @installa/ui        Shared component library
  api/            @installa/api       Typed API hooks, Zod schemas, error utilities
  database/       @installa/database  Drizzle schema, migrations, query helpers
  types/          @installa/types     Domain types, interfaces, enums (no runtime)
  utils/          @installa/utils     Pure utility functions
  config/         @installa/config    TS presets, ESLint rules, Tailwind preset, env schema

artifacts/
  api-server/     @workspace/api-server   Express API server
  mockup-sandbox/                         Design prototyping sandbox

lib/
  api-spec/       OpenAPI spec — source of truth for the API contract
  api-client-react/  Generated React Query hooks
  api-zod/        Generated Zod schemas
  db/             DB connection (legacy — migrating to packages/database)

docs/             All platform documentation (see docs/README.md for index)
assets/           Logos, fonts, icons, imagery
scripts/          Utility scripts
```

## Architecture Decisions

- **OpenAPI-first:** All API types are generated from `lib/api-spec/openapi.yaml`. Never write API types by hand.
- **Shared packages, not duplicated code:** Business logic, types, and UI components live in `packages/*` and are consumed by all apps.
- **pnpm workspace imports:** Always use `@installa/*` workspace package imports across package boundaries — never relative paths.
- **Drizzle ORM only:** No raw SQL outside of `packages/database`. Schema lives in `packages/database/src/schema/`.
- **Role-based access control enforced server-side:** Client-side role checks are UI-only. The API enforces permissions independently.
- See `docs/10_DECISIONS.md` for the full Architectural Decision Record log.

## Product

Installa has three user-facing surfaces:
1. **Customer web dashboard** — create jobs, track progress, approve sign-off
2. **Admin web dashboard** — manage all jobs, assign installers, scheduling, reporting
3. **Installer mobile app** — view assigned jobs, log arrival, upload photos, capture signatures

See `docs/00_PROJECT_VISION.md` for full product context and `docs/09_ROADMAP.md` for the feature roadmap.

## User Preferences

- Documentation-first approach — update `docs/` whenever making a significant change.
- ADRs are append-only — never edit past decisions, add new ones superseding old.
- All AI assistants must read `docs/11_AI_RULEBOOK.md` before making changes.
- All Claude sessions must read `docs/13_CLAUDE_RULES.md` before making changes.

## Gotchas

- **Never run `pnpm dev` at the workspace root** — services run via Replit Workflows only.
- **Never edit `artifact.toml` directly** — use the `verifyAndReplaceArtifactToml` callback.
- **`pnpm run build` needs workflow env vars (`PORT`, `BASE_PATH`)** — use `typecheck` for CLI validation.
- **Port 80 is the shared proxy** — access all services via `localhost:80/<path>`, never by direct service port.
- After any OpenAPI spec change, always run codegen before touching frontend code.
- Run `pnpm --filter @installa/database run push` after every schema change in development.

## Pointers

- See `docs/README.md` for the full documentation index.
- See `docs/12_REPLIT_RULES.md` for Replit-specific environment rules.
- See `.local/skills/pnpm-workspace/SKILL.md` for workspace structure, TypeScript setup, and package details.
