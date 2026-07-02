# 02 — Design System

## Purpose of This Document

This document defines the design system underlying the Installa platform. It specifies the tokens, scales, and rules that govern every visual decision — ensuring consistency across the customer dashboard, admin dashboard, and installer mobile app.

The design system is implemented as the Tailwind CSS preset in `packages/config/tailwind/preset.ts` and the token definitions in `packages/ui/src/tokens/`.

---

## Core Principles

1. **Token-first** — every colour, spacing value, and typography setting is a named token. Raw values (e.g. `#1a2b3c`, `14px`) must never appear in component code.
2. **Consistent spacing** — use the spacing scale exclusively. Do not invent intermediate values.
3. **Accessible by default** — colour contrast must meet WCAG 2.1 AA at minimum for all text and interactive elements.
4. **Platform-appropriate** — tokens may have platform-specific overrides (web vs. native), but the semantic names remain identical.

---

## Spacing Scale

_To be defined. Based on a 4px base unit._

| Token | Value | Usage |
|---|---|---|
| `space-1` | 4px | Micro gaps |
| `space-2` | 8px | Tight padding |
| `space-3` | 12px | — |
| `space-4` | 16px | Standard padding |
| `space-6` | 24px | Section gaps |
| `space-8` | 32px | Large sections |
| `space-12` | 48px | Page sections |
| `space-16` | 64px | Hero sections |

---

## Typography Scale

_To be defined during design phase._

| Token | Size | Line height | Usage |
|---|---|---|---|
| `text-xs` | 12px | — | Labels, meta |
| `text-sm` | 14px | — | Body small |
| `text-base` | 16px | — | Body default |
| `text-lg` | 18px | — | Subheadings |
| `text-xl` | 20px | — | — |
| `text-2xl` | 24px | — | Headings |
| `text-3xl` | 30px | — | Page titles |
| `text-4xl` | 36px | — | Display |

---

## Elevation / Shadow

_To be defined. Used for cards, modals, dropdowns, and popovers._

---

## Border Radius

_To be defined. All radii use a consistent scale so the platform looks unified._

---

## Motion & Animation

- Prefer `ease-out` for entering elements, `ease-in` for exiting elements.
- Duration guidelines: micro-interactions 100–150ms, page transitions 200–300ms.
- Respect `prefers-reduced-motion` — all animations must be suppressible.

---

## Dark Mode

- Installa will support dark mode. All tokens must have a light and dark variant.
- Dark mode is triggered by the OS preference (`prefers-color-scheme`) with a manual override stored in user settings.
