# ADR-006: Payment integration

**Status:** Proposed; direction agreed, final Gate B approval pending · **Date:** 2026-12-10

## Context
Payment uses the SSLCommerz sandbox (C-04). It happens on their site, so results may be late, repeated, missing, or faked.

## Problem
How do we decide whether a payment is real, apply each result once, and notice when something goes wrong?

## Alternatives

| Option | Against |
|---|---|
| Trust the browser returning to the success page | Anyone can open that page without paying |
| Trust the notification alone | It could be forged, repeated, or never arrive |
| **Verify with SSLCommerz, apply once, and reconcile** | More work |

## Decision
1. **Record first.** Save each attempt before contacting SSLCommerz.
2. **Verify.** Treat returns and notifications only as a prompt to ask SSLCommerz. Check transaction ID, amount, and currency.
3. **Apply once.** In one transaction, mark the payment `SUCCEEDED` *if it is not already*, and confirm the booking or create a refund.
4. **Reconcile.** Keep asking about payments without a definite answer.
5. **Surface.** Show an admin anything that cannot be settled automatically.
6. **Isolate.** Only one folder talks to SSLCommerz.

## What this does and does not promise

| It does | It does not |
|---|---|
| Refuse to confirm a booking without verification | Promise that every payment is detected |
| Apply one payment's result at most once | Stop a passenger paying twice |
| Keep a record of every attempt we started | Keep seats for someone whose payment is verified late |
| Bring known unsettled payments to an admin | Work while SSLCommerz is down |

**Remaining risk:** if a notification is lost, *and* lookup fails or turns out not to exist, we can learn of a payment only by someone checking SSLCommerz's own merchant records.

## Failure behaviour

| Failure | What happens |
|---|---|
| **SSLCommerz down when payment starts** | Attempt marked `FAILED`; passenger may retry. The hold is not extended (C-29), so the seats may be lost |
| **SSLCommerz down when verifying** | Payment stays `PENDING`; passenger sees "checking your payment"; we keep asking |
| **Verification arrives after the hold ended** | Treated as late (C-31, C-33), **even if the passenger paid on time** (R-17) |
| **Two attempts for one booking succeed** | The first one we verify that can confirm the booking does so; the other gets a refund due (R-12) |
| **Lookup gives no definite answer for 24 hours** | Payment moves to `REVIEW`. It is *not* called failed, because we do not know (R-20) |
| **Answers contradict each other** | Payment moves to `REVIEW`. If it was already applied, it is left unchanged and shown to an admin |
| **SSLCommerz reports a payment we have no record of** | Logged and shown to an admin |
| **Our server was asleep or down** | Checks resume when it starts; nothing is settled meanwhile |
| **Refund fails, or we stop partway** | Stays `FAILED` or `PROCESSING` and is shown to an admin. We check before retrying |

The rules are in [Business rules, section 6](../BUSINESS-RULES.md#6-payment).

## Unverified SSLCommerz capabilities

Their documentation could not be opened from this machine. These stay **unverified** until confirmed from official documentation or a sandbox test.

| Capability | Status | If it does not exist |
|---|---|---|
| Validate a payment after a notification | Seen in search excerpts of official pages; not tested | **The design fails**; choose another method |
| Look up a payment by our transaction ID | **Unverified** | Lost notifications cannot be settled automatically. Step 4 becomes a manual check |
| Refund through the sandbox | **Unverified**. A [third-party article](https://blog.devgenius.io/integrating-sslcommerz-refund-from-application-in-nestjs-e-commerce-9468fd7c8eeb) says the server's IP must be registered | Refunds are recorded as simulated (C-28) |
| Ask about a refund's status | **Unverified** | An admin checks by hand before any retry |
| How the browser is returned to us | **Unverified** | Return page may change |
| Notifications to a local computer | **Unverified** (A-10) | Development needs a tunnel |

**These checks must be done before the payment phase starts.**

## Why it fits
One procedure covers C-22, C-31, and C-33. Changing gateway would affect one folder.

## Consequences
- **Good:** a forged or repeated message does not confirm a booking.
- **Good:** known problems are visible rather than silent.
- **Bad:** some cases need a person.
- **Bad:** a payment may show "processing" for a while.
