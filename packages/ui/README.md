# packages/ui — Shared UI Component Library

## Purpose

This package is the single source of truth for all visual components used across the Installa platform. It ensures every surface — customer web dashboard, admin web dashboard, and installer mobile app — shares the same design language, accessibility standards, and interaction patterns.

Building components here once and consuming them everywhere eliminates visual drift and dramatically reduces the cost of future redesigns.

## Key Responsibilities

- Primitive components (Button, Input, Badge, Card, Modal, Toast, etc.)
- Composite components (DataTable, FormField, PageHeader, etc.)
- Layout utilities (Stack, Grid, Divider)
- Theme tokens (colours, spacing, typography, border radius, shadows)
- Accessibility helpers and ARIA patterns
- Animation / transition primitives

## Consumers

| App | How it uses this package |
|---|---|
| `apps/web` | Imports React (DOM) components |
| `apps/mobile` | Imports React Native–compatible components |

## Design Principles

1. **Headless-first where possible** — separate logic from visual presentation so theming is trivial.
2. **Accessible by default** — every interactive component must meet WCAG 2.1 AA.
3. **No business logic** — this package knows nothing about jobs, installers, or customers.
4. **Tree-shakeable** — export individually so consumers only bundle what they use.

## Structure (to be populated during development)

```
packages/ui/
  src/
    components/       # Individual component files
    tokens/           # Design tokens (colors, spacing, etc.)
    hooks/            # UI-only hooks (useDisclosure, useFocusTrap, etc.)
    utils/            # cn(), formatVariants(), etc.
    index.ts          # Barrel export
```
