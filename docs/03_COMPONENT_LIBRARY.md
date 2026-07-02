# 03 — Component Library

## Purpose of This Document

This document is the living inventory of every shared UI component in `packages/ui`. It describes each component's purpose, variant set, and usage contract so developers can find, use, and extend components without reading the source code.

All components listed here live in `packages/ui/src/components/` and are exported from `@installa/ui`.

---

## Component Inventory

_Populated as components are built. Add a row for each component when it is created._

### Primitives

| Component | Status | Description |
|---|---|---|
| `Button` | 🔲 Planned | Primary interactive action trigger. Variants: primary, secondary, ghost, destructive. Sizes: sm, md, lg. |
| `Input` | 🔲 Planned | Text input field with optional label, helper text, and error state. |
| `Textarea` | 🔲 Planned | Multi-line text input. |
| `Select` | 🔲 Planned | Dropdown selector. |
| `Checkbox` | 🔲 Planned | Boolean toggle with indeterminate state. |
| `Radio` | 🔲 Planned | Single selection from a group. |
| `Switch` | 🔲 Planned | Boolean toggle (on/off). |
| `Badge` | 🔲 Planned | Status indicator chip. Variants: default, success, warning, destructive, outline. |
| `Avatar` | 🔲 Planned | User or entity avatar with image and fallback initials. |
| `Spinner` | 🔲 Planned | Loading indicator. |

### Layout

| Component | Status | Description |
|---|---|---|
| `Card` | 🔲 Planned | Bordered container for grouped content. |
| `Separator` | 🔲 Planned | Horizontal or vertical divider. |
| `Stack` | 🔲 Planned | Flex-based vertical/horizontal layout helper. |

### Feedback

| Component | Status | Description |
|---|---|---|
| `Alert` | 🔲 Planned | Inline notification for info, success, warning, and error states. |
| `Toast` | 🔲 Planned | Ephemeral notification overlay. |
| `Dialog` | 🔲 Planned | Accessible modal dialog. |

### Navigation

| Component | Status | Description |
|---|---|---|
| `Tabs` | 🔲 Planned | Accessible tab panels. |
| `Breadcrumb` | 🔲 Planned | Hierarchical navigation trail. |

### Data Display

| Component | Status | Description |
|---|---|---|
| `DataTable` | 🔲 Planned | Sortable, filterable, paginated table. |
| `EmptyState` | 🔲 Planned | Zero-data placeholder with optional action. |

---

## Component Status Key

| Symbol | Meaning |
|---|---|
| 🔲 Planned | Not yet built |
| 🚧 In Progress | Being developed |
| ✅ Stable | Built, tested, documented |
| ⚠️ Deprecated | Will be removed — use the replacement noted inline |

---

## How to Add a Component

1. Create the file in `packages/ui/src/components/<ComponentName>.tsx`.
2. Export it from `packages/ui/src/index.ts`.
3. Add a row to this document with its status and description.
4. Write a usage example in the row or link to Storybook when available.
