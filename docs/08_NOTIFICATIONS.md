# 08 — Notifications

## Purpose of This Document

This document defines every notification type in the Installa platform — what triggers it, who receives it, which channel it uses, and the template content. It is the single source of truth for notification logic so that behaviour is consistent across the codebase.

---

## Notification Channels

| Channel | Technology | Used For |
|---|---|---|
| **In-app** | Real-time (WebSocket / polling) | Immediate on-screen alerts for active users |
| **Email** | _Provider TBD (e.g. Resend, SendGrid)_ | Non-urgent updates, confirmations, summaries |
| **Push (mobile)** | Expo Push Notifications | Installer alerts when the app is closed |
| **SMS** | _Provider TBD (e.g. Twilio)_ | Critical alerts — optional, phase 2 |

---

## Notification Types

_Populated as notification logic is implemented. Add a row for every notification event._

### Job Lifecycle

| Event | Trigger | Recipient | Channels | Priority |
|---|---|---|---|---|
| `job.created` | Customer submits a new job | Admin | In-app, Email | Normal |
| `job.approved` | Admin approves a job | Customer | In-app, Email | Normal |
| `job.scheduled` | Admin assigns installer + date | Customer, Installer | In-app, Email, Push | High |
| `job.installer_arrived` | Installer taps "Arrived" | Admin | In-app | Low |
| `job.sign_off_requested` | Installer requests customer sign-off | Customer | In-app, Email, Push | High |
| `job.completed` | Customer signs off | Admin, Customer | In-app, Email | Normal |
| `job.cancelled` | Admin or customer cancels | All parties | In-app, Email | High |
| `job.issue_flagged` | Installer flags a problem | Admin | In-app, Email, Push | High |

### Account

| Event | Trigger | Recipient | Channels | Priority |
|---|---|---|---|---|
| `user.welcome` | New account created | New user | Email | Normal |
| `user.password_reset` | Password reset requested | User | Email | High |

---

## Notification Template Structure

Each notification has:
- **Subject** (email only)
- **Title** (push / in-app)
- **Body** — short description of the event
- **CTA** — optional call-to-action link
- **Data payload** — structured data for deep-linking (mobile push only)

Templates live in: _To be defined (inline in code, or a template management system in phase 2)._

---

## Delivery Rules

- Notifications are persisted to the `notifications` database table before delivery so they can be replayed if delivery fails.
- A user who is currently active in the app receives an in-app notification instead of an email for the same event (deduplication rule — _to be finalised_).
- All notifications respect the user's notification preferences (opt-out per channel per event type — phase 2).

---

## Unsubscribe & Preferences

_Phase 2 feature. All transactional notifications (security, sign-off, job assignment) are mandatory and cannot be disabled. Marketing and summary digests are optional._
