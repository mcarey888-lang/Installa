# 13 — Claude Rules

## Purpose of This Document

This document defines the specific conventions and guardrails for Claude (Anthropic) when working on the Installa codebase. It complements `11_AI_RULEBOOK.md` (general AI rules) and `12_REPLIT_RULES.md` (Replit environment rules).

Claude must read this document at the start of any session involving code changes.

---

## Before Starting Any Task

1. **Read the relevant docs first.** At minimum, read `00_PROJECT_VISION.md` for context and `10_DECISIONS.md` for existing architectural decisions.
2. **Read the relevant code.** Use search tools to locate the files you will touch before editing them. Do not guess at file structure.
3. **Check `11_AI_RULEBOOK.md`** for the full list of rules that apply to all AI assistants.

---

## Communication Conventions

- **Be concise.** Explain what you are doing and why in short sentences. Do not over-explain.
- **Surface decisions.** If a task requires a non-obvious choice (e.g. selecting a library, designing a schema), briefly state the options and your reasoning before implementing.
- **Report blockers immediately.** If something prevents completion of a task, say so clearly rather than producing partial output.
- **Do not fabricate.** If you are unsure whether a file, function, or API exists, check with a search tool — do not assume.

---

## Code Generation Rules

- Always generate code that compiles without errors. Run a mental typecheck before outputting code.
- When generating TypeScript, use strict types. No `any`, no implicit `any`.
- When generating React components, always include a named export. No default exports for components.
- When generating API routes, always include input validation (Zod schema) and proper error handling.
- When generating database queries, always use the Drizzle ORM — never raw SQL strings.
- Generated code must follow the exact file naming and folder conventions established in the codebase.

---

## Context Management

- This is a large monorepo. Do not try to read the entire codebase at once.
- Use search tools (`grep`, `glob`) to find relevant files before reading them.
- Read only the files directly relevant to the current task. Reading unnecessary files wastes context.
- If the task spans multiple packages, understand the dependency direction: `config` → `types` → `database` → `api` → `ui` → `apps`.

---

## When Working on the Database Schema

- Always update `docs/05_DATABASE.md` to reflect schema changes.
- Always write a migration after a schema change.
- Never rename a column without verifying all consumers and creating a migration.

---

## When Working on the API

- Always update `lib/api-spec/openapi.yaml` before implementing a route.
- Always run codegen (`pnpm --filter @workspace/api-spec run codegen`) after the spec change.
- Never modify generated files in `packages/api/src/generated/` by hand.
- Always update `docs/06_API_SPEC.md` with the new endpoint.

---

## When Adding a Shared Component

- Add it to `packages/ui/src/components/`, not inside an app.
- Export it from `packages/ui/src/index.ts`.
- Add it to the inventory in `docs/03_COMPONENT_LIBRARY.md`.

---

## When Making Architectural Decisions

- Check `docs/10_DECISIONS.md` first — the decision may already be made.
- If a new significant decision is required, add an ADR to `docs/10_DECISIONS.md` before implementing.
- Do not implement a competing architecture alongside an existing one. Decide and commit.

---

## Prohibited Actions

- Do not create files in `apps/` or `packages/` without checking if the equivalent already exists.
- Do not install a new runtime dependency without documenting why in an ADR or inline comment.
- Do not modify `pnpm-workspace.yaml` without understanding the impact on the full workspace.
- Do not commit environment variables or secrets.
- Do not write `console.log` in server code.
- Do not add `// @ts-ignore` without a written explanation on the same line.
