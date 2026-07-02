# 12 — Replit Rules

## Purpose of This Document

This document defines the rules and conventions specific to developing Installa inside the Replit environment. It supplements the general AI Rulebook (`11_AI_RULEBOOK.md`) with Replit-specific constraints that differ from a standard local development setup.

---

## Environment Architecture

Installa runs inside a Replit pnpm monorepo. The shared reverse proxy routes traffic by path — each service is registered with a unique path prefix in its `artifact.toml`.

- Development traffic flows through the proxy at `localhost:80` — never call service ports directly.
- The API server is available at `/api`. All frontend API calls must use this prefix.
- Do not configure Vite proxy settings or custom base URLs to reach the API — the shared proxy handles this.

---

## Running Services

- **Do NOT run `pnpm dev` at the workspace root.** Individual services are managed as Replit Workflows.
- Start, stop, and restart services using the Replit workflow controls or the `restart_workflow` tool.
- To verify a service is running, check the workflow status — do not shell out to `pnpm dev`.

---

## Port Management

- Ports are assigned automatically by `createArtifact()`. Never hardcode ports.
- Services must bind to the `PORT` environment variable — not a hardcoded port number.
- Port collisions cause blank preview panes. If the preview is blank, check that `PORT` is being read correctly.

---

## Environment Variables & Secrets

- All secrets are managed via the Replit Secrets panel — never commit secrets to source control.
- Access secrets in code via `process.env.SECRET_NAME` only.
- The following secrets are required to run the platform:
  - `DATABASE_URL` — PostgreSQL connection string
  - `SESSION_SECRET` — session signing key
  - _(Others to be added as integrations are set up)_

---

## File Editing Rules

- Always read a file before editing it. The Replit agent's edit tools require prior context.
- Prefer editing existing files over creating new ones.
- Do not create `README.md` or documentation files unless explicitly requested.
- Configuration files (`artifact.toml`, `.replit`) must only be modified through the approved artifact skill callbacks — never edited directly.

---

## Typecheck Discipline

- Use `pnpm run typecheck` (root) for the full check across all packages.
- Use `pnpm --filter @installa/<package> run typecheck` for a single package.
- Trust the CLI typecheck result over the editor LSP when they disagree.
- The build command (`pnpm run build`) requires workflow-provided env vars — use `typecheck` for validation from the shell, not `build`.

---

## Database

- Replit provides a managed PostgreSQL database. The connection string is available via `DATABASE_URL` secret.
- Run `pnpm --filter @installa/database run push` to apply schema changes in development.
- Never run migrations against the production database manually — use the CI/CD pipeline.

---

## Preview & Debugging

- If the preview pane is blank: check that the workflow is running, that `PORT` is read from the environment, and that `server.allowedHosts: true` is set in Vite config.
- Browser console errors are visible in the Replit browser console panel.
- Server logs are visible in the workflow console panel.
