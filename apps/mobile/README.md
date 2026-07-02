# apps/mobile — Installer Mobile App

## Purpose

This package contains the Expo (React Native) mobile application used by field installers. Installers use this app on-site to:

- View their assigned jobs for the day
- Navigate to job locations
- Log arrival and departure times
- Upload photos of completed installations
- Capture customer signatures for sign-off
- Flag issues and request support

The mobile app is a first-class citizen of the platform — it is not a companion tool. Installers may work entirely offline and sync when connectivity is restored.

## Key Responsibilities

- Expo / React Native application shell and navigation
- Offline-first data persistence and sync queue
- Camera, GPS, and file-system integrations
- Push notification handling (job assignments, alerts)
- Consuming `@installa/api`, `@installa/types`, and `@installa/ui` shared packages

## Technology

| Concern | Tool |
|---|---|
| Framework | Expo (React Native) |
| Language | TypeScript |
| Navigation | Expo Router |
| State / Data | TanStack Query + AsyncStorage |
| Styling | NativeWind (Tailwind for RN) |
| Component library | `@installa/ui` (native-compatible components) |

## When to Add Code Here

Add code here only when it is specific to the native mobile experience (device APIs, navigation stack, platform-specific UI). All shared logic, types, and API calls belong in the appropriate `packages/*` package.
