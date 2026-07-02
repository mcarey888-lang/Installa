# 06 — API Specification

## Purpose of This Document

This document describes the Installa API contract — the conventions, authentication model, versioning strategy, and endpoint catalogue. The definitive machine-readable spec lives in `lib/api-spec/openapi.yaml`. This document is the human-readable companion and decision log.

---

## Architecture

Installa uses a single RESTful HTTP API served by the Express backend in `artifacts/api-server`. All clients — web dashboards and mobile app — consume the same API.

The OpenAPI spec is the **single source of truth**. Client hooks and Zod schemas are generated from it automatically. Never write API types by hand.

---

## Base URL

| Environment | Base URL |
|---|---|
| Development | `http://localhost:80/api` |
| Staging | `https://staging.installa.app/api` |
| Production | `https://app.installa.app/api` |

---

## Authentication

- Authentication method: _To be decided (JWT bearer token / session cookie / Clerk)._
- All authenticated endpoints require an `Authorization: Bearer <token>` header.
- The token is validated on every request. Expired tokens return `401 Unauthorized`.
- Role-based access control is enforced at the route level. Insufficient permissions return `403 Forbidden`.

---

## Versioning

- API versioning strategy: _To be decided. Candidate: path prefix (`/api/v1/`) vs. header versioning._
- Breaking changes require a new version. Non-breaking additions (new optional fields) do not.

---

## Response Envelope

All responses follow a consistent envelope:

```json
{
  "data": { },
  "error": null,
  "meta": {
    "requestId": "uuid",
    "timestamp": "ISO 8601"
  }
}
```

Paginated responses include:

```json
{
  "data": [],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 143,
    "totalPages": 8
  }
}
```

---

## Error Format

```json
{
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description",
    "details": []
  }
}
```

---

## Endpoint Catalogue

_Populated as routes are implemented. Add a section for each resource._

### Health

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/api/healthz` | None | Liveness check |

### Users / Auth

_To be defined._

### Jobs

_To be defined._

### Installers

_To be defined._

### Photos

_To be defined._

### Sign-Offs

_To be defined._

### Notifications

_To be defined._

---

## Codegen

Run `pnpm --filter @workspace/api-spec run codegen` after any change to `lib/api-spec/openapi.yaml` to regenerate TypeScript hooks and Zod schemas.
