# packages/api — Shared API Layer

## Purpose

This package is the single integration point between every Installa frontend and the backend. It exports typed API client functions, React Query hooks, request/response schemas (Zod), and error handling utilities so that no app ever writes a raw `fetch()` call directly.

Centralising the API layer here means:
- A backend contract change requires a fix in exactly one place.
- Every app gets the same error handling, retry logic, and auth header injection automatically.
- Generated types from the OpenAPI spec live here, not scattered across apps.

## Key Responsibilities

- OpenAPI-generated client hooks (via Orval / TanStack Query)
- Request interceptors (auth token injection, base URL config)
- Shared Zod schemas for all request and response bodies
- API error types and normalisation utilities
- Query key factories for cache management

## Consumers

| App | What it uses |
|---|---|
| `apps/web` | All data fetching and mutations |
| `apps/mobile` | All data fetching and mutations |

## Source of Truth

The OpenAPI spec at `lib/api-spec/openapi.yaml` is the contract. This package's generated files are derived from that spec — **never edit generated files by hand**.

## Structure (to be populated during development)

```
packages/api/
  src/
    generated/        # Auto-generated from OpenAPI spec (do not edit)
    client.ts         # Configured axios/fetch client instance
    queryClient.ts    # TanStack QueryClient factory
    errors.ts         # Shared error types and normalisation
    index.ts          # Barrel export
```
