# ADR-007: Hold expiry and race conditions

**Status:** Proposed; direction agreed, final Gate B approval pending · **Date:** 2026-12-10

## Context
A hold lasts exactly 10 minutes and is never extended (C-08, C-29). As it ends, a payment, a release, the cleanup job, and another passenger may all act at once.

## Problem
How do seats become available at the right moment, and what happens when actions collide?

## Alternatives

| Option | For | Against |
|---|---|---|
| TTL index (MongoDB deletes automatically) | No code | Runs on its own schedule; frees seats without updating the booking |
| A timer per hold | Exact | Lost whenever the server restarts |
| Cleanup job only | Simple | Seats stay blocked until it runs, or indefinitely if the server sleeps |
| **Check expiry on use, plus a cleanup job** | Exact, and survives restarts | Expiry must be checked everywhere seats are read |

## Decision

1. An allocation whose expiry has passed counts as free. A new hold clears it inside its own transaction. A job each minute tidies up.
2. **Every action that ends or confirms a hold first changes the booking's status, conditionally.** They all compete for that one document, and MongoDB lets only one win.
3. The loser **starts again from the beginning**. It re-reads everything and decides afresh; it never repeats its earlier decision.

### Conditional transitions

*now* is the server's time, read at the start of each try.

| Action | Change | Only if | Also, in the same transaction |
|---|---|---|---|
| Confirm in time | `HELD` → `CONFIRMED` | expiry is after *now* | Allocations become sold |
| Confirm late | `EXPIRED` → `CONFIRMED` | reason is `TIMEOUT`, *now* is before sales close, trip on sale, all seats free | Allocations created as sold |
| Release | `HELD` → `EXPIRED` (`RELEASED`) | expiry is after *now* | **All** allocations deleted |
| Expire (job) | `HELD` → `EXPIRED` (`TIMEOUT`) | expiry is at or before *now* | **All** allocations deleted |
| Takeover (new hold) | Same as Expire | Same as Expire | Same, then the new booking and allocations |
| Cancel trip | `HELD` or `CONFIRMED` → `CANCELLED` | – | All allocations deleted; refund due if paid |

If a payment arrives for a hold that has run out but was not yet cleaned up, the transaction first applies **Expire**, then considers **Confirm late**.

### Collisions

| Collision | If the first wins | If the second wins |
|---|---|---|
| **Payment / expiry** | Confirmed; expiry finds nothing to do | Expired; payment becomes late (C-31, C-33) |
| **Payment / release** | Confirmed; release refused, "already paid" | Released; payment gets a refund due (R-16) |
| **Payment / new hold** by someone else, at the moment of expiry | Confirmed; new hold told "seat taken" | New hold succeeds; payment is late, seats not free, refund due |
| **Release / expiry** | Reason is `RELEASED`; seats freed once | Reason is `TIMEOUT`; seats freed once |
| **Release / new hold** | Seat is free; new hold succeeds | Not possible: the seat is still held, so it is told "seat taken" and may try again |
| **Expiry / new hold** | Seat already free; new hold continues | New hold closes the old booking itself; the job finds nothing to do |
| **Two new holds, same seat** | First gets it; second told "seat taken" | Second gets it; first told "seat taken" |
| **Two new holds, *different* seats of one expired booking** | First closes the old booking, freeing all its seats; second retries. **Both succeed** | The reverse. **Both succeed** |
| **Late payment / new hold** | Confirmed; new hold told "seat taken" | New hold succeeds; payment gets a refund due |
| **Payment / trip cancellation** | Confirmed, then cancelled by the workflow with a refund due | Cancelled; payment gets a refund due |

### Example: payment and new hold collide

```mermaid
sequenceDiagram
    participant P as Payment for Rahim
    participant D as MongoDB
    participant K as New hold for Karim
    Note over P,K: Rahim's hold is expiring
    P->>D: Booking HELD to CONFIRMED, if still HELD
    K->>D: Booking HELD to EXPIRED, if still HELD
    D-->>P: Accepted
    D-->>K: Write conflict, undo everything
    P->>D: Seats become sold, commit
    K->>D: Retry and re-read the seat
    D-->>K: Seat is sold
    Note over K: Karim is told "seat taken"
```

If Karim had won instead, Rahim's payment would retry, find the booking `EXPIRED` and the seat taken, and create a refund due.

### Retries

| Error | Response |
|---|---|
| Write conflict (temporary) | MongoDB's driver runs the transaction again |
| Duplicate key | We restart the operation, up to 3 attempts, with a short random wait |
| Condition not met | Not an error: re-read and answer from the new state |
| Still failing | Passenger actions: ask them to try again. Payments: left unresolved for reconciliation |

## Why it fits
It is exact even on free hosting that sleeps, and the database decides a single outcome for every collision.

## Consequences
- **Good:** correctness does not depend on a background job.
- **Bad:** a forgotten expiry check would show free seats as taken. Keeping all seat logic in `inventory` limits that risk.
- **Bad:** someone who paid in the last seconds may lose their seats and wait for a refund.
