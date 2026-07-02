# packages/types — Shared TypeScript Types

## Purpose

This package is the single source of truth for all domain-level TypeScript types, interfaces, and enums used across the entire Installa platform. Every app and package imports types from here rather than defining local duplicates.

Keeping types centralised eliminates type drift between the web dashboard, mobile app, and backend — if the shape of a `Job` changes, you update it in one place and TypeScript catches every consumer that needs to adapt.

## Key Responsibilities

- Domain entity types (`Job`, `Installer`, `Customer`, `Site`, `SignOff`, etc.)
- Enumeration types (`JobStatus`, `InstallerRole`, `SignType`, etc.)
- API request and response payload types (derived from OpenAPI / Zod schemas)
- Shared utility types (pagination wrappers, ID brands, date types)
- Re-exports of generated Drizzle inference types from `@installa/database`

## Consumers

Every package and app in the monorepo. This package has no runtime dependencies.

## Rules

- No runtime code — types only. This package compiles away entirely at build time.
- No circular dependencies — this package must not import from `@installa/api`, `@installa/ui`, or the apps.
- Prefer explicit `interface` for extendable shapes and `type` for unions and aliases.

## Structure (to be populated during development)

```
packages/types/
  src/
    entities/         # Core domain types (job.ts, installer.ts, customer.ts, etc.)
    enums/            # All platform enumerations
    api/              # API payload types (request/response shapes)
    utils/            # Utility types (Paginated<T>, ID<T>, etc.)
    index.ts          # Barrel export
```
