# packages/utils — Shared Utility Functions

## Purpose

This package provides pure, framework-agnostic utility functions that are reused across every app and package in the Installa monorepo. Having a single place for formatters, validators, date helpers, and string manipulators prevents the same logic being implemented slightly differently in three different places.

All functions here are pure (no side effects), fully typed, and independently unit-testable.

## Key Responsibilities

- Date and time formatting (job timestamps, scheduling windows, durations)
- Currency and number formatting
- String utilities (slugify, truncate, capitalise, initials)
- Validation helpers (phone numbers, postcodes, email, coordinates)
- Array and object utilities (groupBy, sortBy, pick, omit)
- ID generation helpers (UUID, CUID wrappers)
- Error message normalisation
- File size and MIME type helpers

## Rules

- No React, no React Native, no Express — this package is framework-agnostic.
- No side effects — every function is pure and deterministic.
- Every utility must be individually exported (tree-shakeable).
- Every utility must have a corresponding unit test.

## Structure (to be populated during development)

```
packages/utils/
  src/
    dates.ts          # Date/time helpers
    strings.ts        # String manipulation
    numbers.ts        # Number and currency formatting
    validation.ts     # Input validation helpers
    arrays.ts         # Array utilities
    objects.ts        # Object utilities
    ids.ts            # ID generation helpers
    errors.ts         # Error normalisation
    index.ts          # Barrel export
  __tests__/          # Unit tests mirroring src/ structure
```
