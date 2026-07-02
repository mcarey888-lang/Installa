# 10 — Architectural Decision Records (ADRs)

## Purpose of This Document

This document is the append-only log of significant architectural decisions made during the development of Installa. Each ADR captures the context, the decision, and the reasoning so that future engineers can understand *why* things are the way they are — not just what they are.

**Rules:**
- ADRs are append-only. Never edit or delete a past ADR.
- If a decision is superseded, add a new ADR referencing the old one.
- Every significant non-obvious decision warrants an ADR.

---

## ADR Template

```
## ADR-XXX — [Short Title]

**Date:** YYYY-MM-DD  
**Status:** Proposed | Accepted | Superseded by ADR-XXX  
**Deciders:** [Names or roles]

### Context
What situation or problem prompted this decision?

### Decision
What was decided?

### Rationale
Why was this the right choice? What alternatives were considered?

### Consequences
What are the trade-offs, risks, or follow-on decisions this creates?
```

---

## ADR-001 — Monorepo with pnpm Workspaces

**Date:** 2026-07-02  
**Status:** Accepted  
**Deciders:** Lead Architect

### Context
Installa has three distinct applications (customer web, admin web, mobile) that share significant logic (types, API client, UI components, utilities). Without a monorepo, this shared code would need to be published as separate npm packages or duplicated.

### Decision
Use a pnpm workspace monorepo with `apps/` (deployable applications) and `packages/` (shared libraries).

### Rationale
- Single repo eliminates version skew between shared packages.
- pnpm workspaces are faster and more disk-efficient than npm/yarn.
- All apps and packages can be typechecked and built with a single root command.
- Easier atomic commits when a shared change affects multiple apps.

### Consequences
- All engineers work in the same repo — branching and review discipline is important.
- The monorepo tooling (workspace protocols, composite TypeScript) adds some initial setup complexity.

---

## ADR-002 — OpenAPI-First API Contract

**Date:** 2026-07-02  
**Status:** Accepted  
**Deciders:** Lead Architect

### Context
With three separate clients (two web dashboards and a mobile app), any hand-maintained API type definitions would quickly drift between client and server.

### Decision
Define the API contract in `lib/api-spec/openapi.yaml` first. Generate TypeScript hooks and Zod schemas from the spec using Orval. No API types are written by hand.

### Rationale
- Single source of truth eliminates client/server type drift.
- Generated hooks reduce boilerplate and ensure consistency.
- The spec can be used to generate documentation and mock servers.

### Consequences
- Every API change requires updating the OpenAPI spec and re-running codegen before the frontend can consume it.
- Engineers must learn OpenAPI syntax. Worth the investment.

---

## ADR-003 — Shared `packages/ui` Component Library

**Date:** 2026-07-02  
**Status:** Accepted  
**Deciders:** Lead Architect

### Context
With separate web and mobile apps, there is a risk of visual inconsistency if each app builds its own components independently.

### Decision
All shared UI components live in `packages/ui` and are consumed by both `apps/web` and `apps/mobile`.

### Rationale
- Design changes propagate to all surfaces simultaneously.
- Reduces total component code by eliminating duplication.
- Forces a deliberate API for each component rather than ad-hoc inline styles.

### Consequences
- The UI package must support both React DOM (web) and React Native (mobile) — components may need platform-specific variants.
- Changes to shared components require testing across all consuming apps.
