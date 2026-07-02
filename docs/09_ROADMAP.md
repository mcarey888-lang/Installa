# 09 — Roadmap

## Purpose of This Document

This document defines the phased feature roadmap for the Installa platform. It captures what is planned, what is in progress, and what is deferred — providing alignment across engineering, product, and stakeholders.

The roadmap is directional, not a contract. Priorities shift; this document is updated to reflect reality.

---

## Phase 0 — Foundation _(current)_

**Goal:** A solid, scalable monorepo architecture ready for feature development.

- [x] Monorepo structure (`apps/`, `packages/`, `docs/`)
- [x] Shared packages scaffolded (`ui`, `api`, `database`, `types`, `utils`, `config`)
- [x] Documentation framework
- [ ] CI/CD pipeline
- [ ] Database provisioning
- [ ] Authentication setup
- [ ] Base API server running

---

## Phase 1 — Core Job Lifecycle (MVP)

**Goal:** A customer can create a job; an admin can assign it; an installer can complete it; a customer can sign off.

**Customer web dashboard**
- [ ] Authentication (login, registration)
- [ ] Job creation form
- [ ] Job list and detail view
- [ ] Digital sign-off screen

**Admin web dashboard**
- [ ] Authentication
- [ ] Job queue and management
- [ ] Installer assignment
- [ ] Job status tracking

**Installer mobile app**
- [ ] Authentication
- [ ] Today's job list
- [ ] Job detail and site navigation
- [ ] Photo upload
- [ ] Arrival / departure logging
- [ ] Sign-off request trigger

**Backend / API**
- [ ] Users and authentication endpoints
- [ ] Jobs CRUD endpoints
- [ ] Photo upload endpoints
- [ ] Sign-off endpoints
- [ ] In-app and email notifications

---

## Phase 2 — Efficiency & Visibility

**Goal:** Make the platform noticeably faster and more informative for all users.

- [ ] Real-time job status updates (WebSocket)
- [ ] Admin scheduling calendar view
- [ ] Installer availability management
- [ ] Customer dashboard analytics (jobs completed, avg turnaround)
- [ ] Admin reporting (installer performance, job volume)
- [ ] Push notifications for installers
- [ ] SMS notifications (critical events)
- [ ] Offline support for mobile app

---

## Phase 3 — Billing & Business Operations

**Goal:** Close the loop between job completion and revenue.

- [ ] Invoice generation and management
- [ ] Payment processing integration
- [ ] Customer billing history
- [ ] Xero / QuickBooks integration (optional)

---

## Phase 4 — Scale & Advanced Features

**Goal:** Handle enterprise customers and advanced operational needs.

- [ ] Multi-team / sub-contractor management
- [ ] Customer portal white-labelling
- [ ] Advanced analytics and BI export
- [ ] API access for customer integrations
- [ ] SLA tracking and alerts

---

## Deferred / Under Consideration

- Sign design and artwork approval workflows
- Manufacturing / production tracking
- Native iOS and Android store distribution (Phase 1 uses Expo Go / EAS)
