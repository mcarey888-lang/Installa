# 11 — AI Rulebook

## Purpose of This Document

This document defines the rules for AI-assisted development on the Installa codebase. It applies to any AI tool (Replit Agent, Claude, Copilot, Cursor, etc.) operating in this repository. These rules exist to prevent AI from introducing technical debt, breaking conventions, or creating inconsistency.

Any AI assistant working on this codebase must read this document before making changes.

---

## Golden Rules

1. **Read before writing.** Always read the relevant file or folder before making changes. Never guess at existing code structure.
2. **Do not invent architecture.** Follow the established patterns. If you think a better pattern exists, note it in a comment or ADR — do not just implement it unilaterally.
3. **Do not create duplicate abstractions.** Before writing a helper, check `packages/utils` and `packages/ui`. If it already exists, use it.
4. **Never hardcode secrets or credentials.** All secrets come from environment variables. No exceptions.
5. **Never write raw SQL.** Use the Drizzle ORM query builder or typed helpers from `packages/database`.
6. **Never write raw `fetch()` in apps.** Use the typed hooks from `@installa/api`.
7. **Types belong in `packages/types`.** If you define a domain type inside an app, it is in the wrong place.
8. **Do not use `any`.** TypeScript's `any` type defeats the purpose of the type system. Use `unknown` and narrow explicitly.
9. **Do not silence TypeScript errors with `// @ts-ignore` or `// @ts-expect-error` without a written explanation.**
10. **Log with the logger, not `console.log`.** In server code, use `req.log` or the singleton logger. `console.log` is forbidden in server code.

---

## What AI May Do Without Asking

- Create new files inside established packages following existing patterns.
- Add new components to `packages/ui` following existing component conventions.
- Add new utility functions to `packages/utils` with tests.
- Add new API routes following the existing route structure.
- Add new columns to existing database tables (with a migration).
- Fix TypeScript type errors.
- Write or update unit tests.
- Update documentation.

---

## What AI Must Ask Before Doing

- Creating a new top-level package or app.
- Changing the database schema in a breaking way (renaming or dropping columns).
- Changing the OpenAPI spec in a breaking way.
- Removing or renaming a shared package export.
- Changing authentication or authorisation logic.
- Modifying the CI/CD pipeline or deployment configuration.
- Introducing a new third-party dependency (especially runtime dependencies).

---

## Code Style Rules

- Use TypeScript strict mode at all times.
- Prefer `const` over `let`. Never use `var`.
- Use named exports, not default exports, for reusable code.
- File names: `kebab-case.ts` for utilities, `PascalCase.tsx` for React components.
- Imports: always use `@installa/*` workspace imports, never relative paths that cross package boundaries.
- No `console.log` in production code — use the logger.
- No commented-out code committed to the repository.

---

## Testing Rules

- Every utility in `packages/utils` must have a unit test.
- Every API route must have an integration test.
- UI components must have tests for all interactive states.
- Tests live alongside the code they test (`__tests__/` sibling directory or `.test.ts` files).

---

## When in Doubt

If a decision is not covered by these rules, follow the principle of least surprise: do what any senior TypeScript engineer who has read this documentation would expect to see.
