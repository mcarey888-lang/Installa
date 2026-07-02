# packages/database — Database Schema & ORM Layer

## Purpose

This package owns the PostgreSQL database schema and all data-access logic for the Installa platform. It is the single source of truth for every table, relationship, index, migration, and seed script.

No other package or app should write raw SQL or define database schemas. All data access goes through the typed ORM layer exported from here.

## Key Responsibilities

- Drizzle ORM schema definitions (tables, columns, relations, enums)
- Database migration files and migration runner
- Typed query helpers for common data access patterns
- Connection pool management
- Seed scripts for development and staging environments
- Database type exports consumed by `@installa/types`

## Technology

| Concern | Tool |
|---|---|
| ORM | Drizzle ORM |
| Database | PostgreSQL |
| Migrations | Drizzle Kit (`drizzle-kit push` / `drizzle-kit generate`) |
| Validation | Zod via `drizzle-zod` |
| Connection | `pg` / `@neondatabase/serverless` |

## Consumers

| Consumer | How |
|---|---|
| `artifacts/api-server` | Imports query helpers and the DB connection |
| `packages/types` | May import inferred Drizzle types for shared type definitions |

## Structure (to be populated during development)

```
packages/database/
  src/
    schema/           # One file per domain entity (jobs.ts, users.ts, etc.)
    migrations/       # Auto-generated migration files (do not edit)
    queries/          # Typed reusable query helpers
    seeds/            # Dev and staging seed scripts
    connection.ts     # DB connection pool singleton
    index.ts          # Barrel export
  drizzle.config.ts   # Drizzle Kit configuration
```

## Rules

- Never commit database credentials. Always read from `DATABASE_URL` environment variable.
- Run `pnpm --filter @installa/database run push` after every schema change in development.
- Run `pnpm --filter @installa/database run generate` before every production deployment.
