# 05 — Database

## Purpose of This Document

This document describes the Installa database schema, entity relationships, migration strategy, and data governance rules. It is the reference for any engineer adding, modifying, or querying data.

All schema definitions live in `packages/database/src/schema/`. This document is the human-readable companion.

---

## Technology

| Concern | Tool |
|---|---|
| Database | PostgreSQL 16+ |
| ORM | Drizzle ORM |
| Migration tool | Drizzle Kit |
| Validation | Zod via `drizzle-zod` |
| Connection | `pg` connection pool (production: connection pooler e.g. PgBouncer / Neon) |

---

## Core Entities

_Populated as schema is designed. Add a table for each entity._

### `users`
Represents any authenticated user of the platform. Role determines which surface they access.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `email` | text | Unique, not null |
| `role` | enum | `customer`, `installer`, `admin` |
| `created_at` | timestamptz | — |
| `updated_at` | timestamptz | — |

---

### `jobs`
Represents a single sign installation job from creation to completion.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `customer_id` | UUID | FK → users |
| `installer_id` | UUID | FK → users, nullable |
| `status` | enum | `pending_review`, `scheduled`, `in_progress`, `completed`, `cancelled` |
| `site_address` | text | — |
| `scheduled_at` | timestamptz | nullable |
| `completed_at` | timestamptz | nullable |
| `created_at` | timestamptz | — |
| `updated_at` | timestamptz | — |

---

### `job_photos`
Photos attached to a job — uploaded by installers as evidence of completion.

_Schema to be defined._

### `sign_offs`
Digital sign-off records capturing customer approval of completed work.

_Schema to be defined._

### `notifications`
Persistent log of all notifications sent across the platform.

_Schema to be defined._

---

## Entity Relationship Overview

```
users (role: customer) ──< jobs >── users (role: installer)
jobs ──< job_photos
jobs ──< sign_offs
jobs ──< notifications
```

---

## Migration Strategy

- **Development:** `pnpm --filter @installa/database run push` — pushes schema changes directly (no migration files generated).
- **Staging / Production:** `pnpm --filter @installa/database run generate` — generates a SQL migration file, then `run migrate` applies it.
- Migration files are version-controlled and append-only. Never edit a past migration.
- Every migration must be reviewed before applying to production.

---

## Data Governance

- All timestamps are stored as `timestamptz` (UTC).
- UUIDs are used for all primary keys (no sequential integers exposed in URLs).
- Soft deletes are preferred over hard deletes for auditable entities (`deleted_at` nullable timestamp).
- PII (email, phone, address) must never appear in logs.
