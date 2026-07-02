# apps/web — Customer & Admin Web Dashboard

## Purpose

This package contains the React web application for Installa's two browser-based experiences:

- **Customer Dashboard** — allows sign-installation customers to submit jobs, track progress, view photos, approve sign-off, and manage billing.
- **Admin Dashboard** — gives Installa staff full visibility into all jobs, installers, customers, scheduling, and financials.

Both interfaces share the same Vite + React + TypeScript foundation and consume the shared packages (`@installa/ui`, `@installa/api`, `@installa/types`) so they remain visually consistent and type-safe.

## Key Responsibilities

- Routing and page layout for all customer-facing and admin-facing screens
- Authentication flows (login, registration, password reset)
- Role-based access control at the route level
- Connecting to the shared API layer for all data fetching and mutations
- Rendering shared UI components from `@installa/ui`

## Technology

| Concern | Tool |
|---|---|
| Framework | React 19 |
| Build | Vite |
| Language | TypeScript |
| Routing | React Router / Wouter |
| State / Data | TanStack Query |
| Styling | Tailwind CSS |
| Component library | `@installa/ui` |

## When to Add Code Here

Add code here only when it is specific to the web experience. If logic, types, or components could be used by `apps/mobile`, extract them into the appropriate `packages/*` package instead.
