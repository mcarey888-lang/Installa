# packages/config — Shared Configuration

## Purpose

This package centralises every piece of configuration that is shared across apps and packages in the Installa monorepo. Rather than duplicating ESLint rules, TypeScript settings, Tailwind presets, or environment variable schemas in every package, they are defined once here and extended everywhere.

## Key Responsibilities

- Base TypeScript `tsconfig.json` presets (base, react-library, react-app, node)
- Shared ESLint configuration (base rules, React rules, TypeScript rules)
- Shared Prettier configuration
- Tailwind CSS preset (design tokens, theme extension, custom plugins)
- Environment variable schema and validation (Zod-based, validates at startup)
- Feature flags configuration

## Consumers

Every package and app in the monorepo. This is the lowest-level package — it must have zero internal monorepo dependencies to avoid circular references.

## Rules

- No runtime application logic — configuration only.
- Must not import from any other `@installa/*` package.
- Changes here affect the entire monorepo — test broadly before committing.

## Structure (to be populated during development)

```
packages/config/
  src/
    env.ts              # Environment variable schema and typed accessor
    features.ts         # Feature flag definitions
    index.ts            # Barrel export
  tsconfig/
    base.json           # Shared strict TypeScript base
    react-app.json      # Extends base — for Vite React apps
    react-library.json  # Extends base — for UI/utils libraries
    node.json           # Extends base — for Node.js server packages
  eslint/
    base.js             # Shared ESLint rules
    react.js            # React-specific ESLint rules
  tailwind/
    preset.ts           # Tailwind CSS design token preset
  prettier.config.js    # Shared Prettier configuration
```
