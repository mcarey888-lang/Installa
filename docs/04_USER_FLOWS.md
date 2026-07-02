# 04 — User Flows

## Purpose of This Document

This document maps every key user journey through the Installa platform. Each flow describes the steps a user takes, the decisions they make, and the system responses they receive. These flows are the reference for both product design and QA test coverage.

---

## Flow Index

_Populated as flows are designed. Add a flow for every significant user journey._

---

## Flow 001 — Customer: Create a New Job

**Actor:** Customer  
**Surface:** Customer web dashboard  
**Goal:** Submit a new sign installation request

**Steps:**
1. Customer logs in to the customer dashboard.
2. Customer navigates to "New Job".
3. Customer fills in job details: site address, sign type, installation date preference, and any special instructions.
4. Customer uploads reference images or artwork (optional).
5. Customer submits the job.
6. System creates the job with status `pending_review`.
7. System sends a confirmation notification to the customer.
8. Admin staff receive a notification of the new job.

**Happy path end state:** Job appears in customer's job list with status "Pending Review".

---

## Flow 002 — Admin: Assign an Installer to a Job

**Actor:** Admin / Ops staff  
**Surface:** Admin web dashboard  
**Goal:** Schedule an installer for a pending job

**Steps:**
1. Admin navigates to the job queue.
2. Admin opens a job with status `pending_review`.
3. Admin reviews job details and approves it.
4. Admin selects an available installer from the scheduling view.
5. Admin confirms the assignment and sets a scheduled date/time.
6. System updates job status to `scheduled`.
7. System sends a push notification to the assigned installer.
8. System sends a confirmation notification to the customer.

**Happy path end state:** Job status is `scheduled`. Installer sees the job in their mobile app.

---

## Flow 003 — Installer: Complete a Job On-Site

**Actor:** Installer  
**Surface:** Installer mobile app  
**Goal:** Mark a job as complete with photographic evidence

**Steps:**
1. Installer opens the mobile app and views today's jobs.
2. Installer selects the job and navigates to the site address.
3. Installer taps "Arrived" on arrival — system logs arrival time and GPS coordinates.
4. Installer performs the installation.
5. Installer uploads completion photos (minimum required: _TBD_).
6. Installer taps "Request Sign-Off".
7. Customer receives a notification to review and sign off.
8. Customer (or installer with customer present) completes the digital signature.
9. System updates job status to `completed`.
10. System notifies admin and triggers the billing workflow.

**Happy path end state:** Job status is `completed`. Photos and signature are stored. Admin can generate invoice.

---

## Flow 004 — Customer: View Job Progress

_To be defined._

## Flow 005 — Admin: Generate Invoice

_To be defined._

## Flow 006 — Installer: Flag a Problem

_To be defined._

## Flow 007 — Customer: Reject Sign-Off

_To be defined._

---

## How to Add a Flow

1. Assign the next sequential Flow ID.
2. State the actor, surface, and goal clearly at the top.
3. List every step — include system responses, not just user actions.
4. Define the "happy path end state" precisely.
5. Note any alternate paths, edge cases, or error states below the happy path.
