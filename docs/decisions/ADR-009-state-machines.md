# ADR-009: Separate booking, payment, and refund states

**Status:** Proposed; direction agreed, final Gate B approval pending. Separating booking and payment is confirmed (C-20); separating refunds is proposed · **Date:** 2026-12-10

## Context
The brief suggested seven booking states, including payment and refund ones.

## Problem
How should progress be recorded so that every real situation can be described?

## Alternatives

| Option | Against |
|---|---|
| One combined status | Cannot describe "confirmed, but a second payment needs refunding" |
| Booking and payment, with refund inside payment | Workable, but admins work through refunds as a list, and cancelling single seats (a future feature) would need several refunds per payment |
| **Booking, payment, and refund separately** | Three to keep in step |

## Decision

| Record | Answers | States |
|---|---|---|
| Booking | Does the passenger have seats? | `HELD`, `CONFIRMED`, `EXPIRED`, `CANCELLED` |
| Payment | Did the money arrive? | `PENDING`, `SUCCEEDED`, `FAILED`, `REVIEW`, `REJECTED` |
| Refund | Has the money gone back? | `DUE`, `PROCESSING`, `COMPLETED`, `FAILED` |

A hold is a booking in `HELD`, not a fourth record. Diagrams are in [Business rules](../BUSINESS-RULES.md#4-hold).

## Why it fits
C-31 and C-33 create payments that succeed without a confirmed booking. A combined status cannot express that.

## Consequences
- **Good:** each is small and testable.
- **Bad:** they must change together, which the [transaction rules](../DATABASE-DESIGN.md#6-transactions) ensure.
- **Bad:** screens combine them into one message, such as "Cancelled, refund awaiting approval".
