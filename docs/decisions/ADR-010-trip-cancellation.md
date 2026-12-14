# ADR-010: Trip cancellation workflow

**Status:** Proposed; new in Gate B revision 2 · **Date:** 2026-12-10

## Context
Cancelling a trip cancels and refunds all its bookings (C-25). There may be hundreds.

## Problem
How do we finish reliably if the server stops halfway, without refunding anyone twice?

## Alternatives

| Option | Against |
|---|---|
| One large transaction | Too slow; one problem booking blocks them all |
| A loop inside the admin's request | Lost if the server restarts |
| A job queue (Redis) | Reliable, but another service to run for a rare task |
| **Progress stored in the database, resumed by a job** | Bookings are cancelled over seconds or minutes, not instantly |

## Decision
Store on the trip that its cancellation is `IN_PROGRESS`. A job works until no active bookings remain, then marks it `DONE`. The list of work is simply *"bookings on this trip that are still active"*, so there is no separate progress counter to become wrong.

Each booking is handled in its own transaction: cancel it *if still active*, free all its seats, and create a refund due if it was paid. `refunds` is unique per payment, so a repeat cannot create a second.

Full steps are in [Business rules, section 9](../BUSINESS-RULES.md#9-cancelling-a-trip).

## Why it fits
It survives restarts using only the database we already have.

## Consequences
- **Good:** safe to interrupt, repeat, or run twice at once.
- **Good:** one failing booking does not stop the others.
- **Bad:** for a short time, some bookings on a cancelled trip still look active.
- **Bad:** a booking that keeps failing needs an admin. It is shown to them and retried until it succeeds.
