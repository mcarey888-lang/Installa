# Installa — Documentation Index

> **Installa** is a SaaS platform for managing sign installation work across customers, field installers, and admin staff.

This folder is the single source of truth for all platform documentation. Every significant decision, design direction, workflow, and rule is captured here so that any team member — human or AI — can understand the platform without needing to ask.

---

## Document Index

| File | Purpose |
|---|---|
| [00_PROJECT_VISION.md](./00_PROJECT_VISION.md) | Why Installa exists, who it serves, and where it is going |
| [01_BRAND_GUIDELINES.md](./01_BRAND_GUIDELINES.md) | Visual identity, voice, tone, and logo usage |
| [02_DESIGN_SYSTEM.md](./02_DESIGN_SYSTEM.md) | Design tokens, spacing scale, typography, and colour palette |
| [03_COMPONENT_LIBRARY.md](./03_COMPONENT_LIBRARY.md) | Inventory and usage guide for all shared UI components |
| [04_USER_FLOWS.md](./04_USER_FLOWS.md) | Step-by-step flows for every key user journey |
| [05_DATABASE.md](./05_DATABASE.md) | Database schema, entity relationships, and migration strategy |
| [06_API_SPEC.md](./06_API_SPEC.md) | API contract, endpoint catalogue, and auth model |
| [07_SECURITY.md](./07_SECURITY.md) | Security posture, threat model, and compliance requirements |
| [08_NOTIFICATIONS.md](./08_NOTIFICATIONS.md) | Notification types, triggers, channels, and templates |
| [09_ROADMAP.md](./09_ROADMAP.md) | Phased feature roadmap and milestone definitions |
| [10_DECISIONS.md](./10_DECISIONS.md) | Architectural Decision Records (ADRs) |
| [11_AI_RULEBOOK.md](./11_AI_RULEBOOK.md) | Rules for AI-assisted development on this codebase |
| [12_REPLIT_RULES.md](./12_REPLIT_RULES.md) | Replit-specific environment rules and constraints |
| [13_CLAUDE_RULES.md](./13_CLAUDE_RULES.md) | Claude-specific prompting conventions and guardrails |

---

## How to Keep Docs Current

- Update the relevant document whenever a decision changes, a feature ships, or a constraint is discovered.
- ADRs in `10_DECISIONS.md` are append-only — never edit a past decision; add a new one superseding it.
- This README is the map — keep the table above accurate.
