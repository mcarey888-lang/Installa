# 07 — Security

## Purpose of This Document

This document defines the Installa security posture — the principles, controls, and processes that protect user data, prevent unauthorised access, and ensure platform integrity. Every engineer must read this before implementing authentication, data access, or any user-facing feature.

---

## Security Principles

1. **Least privilege** — every user, service, and API token has the minimum permissions needed to do its job.
2. **Defence in depth** — multiple independent layers of controls, not a single perimeter.
3. **Secure by default** — new features are locked down by default; access is explicitly granted, never assumed.
4. **Zero trust** — every request is authenticated and authorised regardless of origin.
5. **Fail securely** — errors never expose internal state, stack traces, or sensitive data.

---

## Authentication

- Authentication provider: _To be decided. Candidate: Clerk (managed) or custom JWT._
- Passwords are never stored by Installa — authentication is delegated to the auth provider.
- Sessions expire after: _To be defined (candidate: 7 days with sliding refresh)._
- Multi-factor authentication: _To be planned for admin users in V2._

---

## Authorisation

- Role-based access control (RBAC) with roles: `customer`, `installer`, `admin`.
- Permissions are enforced server-side on every request — the client-side role check is UI-only.
- A customer may only access their own jobs. An installer may only access jobs assigned to them.
- Admin users have full platform access.

---

## Data Protection

- All data in transit must use TLS 1.2 or higher.
- All data at rest is encrypted by the database provider.
- PII (email, phone number, site address) must never appear in application logs.
- Database credentials are environment variables only — never committed to source control.
- User-uploaded files (photos, signatures) are stored in object storage with access-controlled URLs.

---

## Input Validation

- All API inputs are validated with Zod schemas before processing.
- Validation errors return `400 Bad Request` with a structured error response — no stack traces.
- SQL injection is prevented by the ORM layer (parameterised queries only).
- File uploads are validated for type, size, and content before storage.

---

## Secrets Management

- All secrets are managed as environment variables in the Replit environment.
- No secrets are committed to source control — `.env` files are gitignored.
- Rotate secrets immediately if they are accidentally exposed.

---

## Dependency Security

- The `pnpm-workspace.yaml` `minimumReleaseAge: 1440` setting blocks packages published less than 24 hours ago (supply-chain attack defence). Do not disable this.
- Run `pnpm audit` regularly and on every CI run.
- Keep dependencies updated — prioritise security patches within 48 hours of disclosure.

---

## Compliance Considerations

_To be defined. Candidates:_
- GDPR — user data deletion and export rights
- UK GDPR — if operating in the United Kingdom
- Payment Card Industry (PCI DSS) — if Installa processes payments directly

---

## Incident Response

_To be defined. Outline: detect → contain → assess → notify → remediate → post-mortem._

---

## Security Review Checklist

Before shipping any feature that touches auth, data access, or user input:
- [ ] Input validated with Zod on the server
- [ ] Authorisation checked — not just authentication
- [ ] No PII in logs
- [ ] No secrets in source code
- [ ] Error responses contain no internal detail
- [ ] File uploads validated and size-limited
