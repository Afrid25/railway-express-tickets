# ADR-005: Seat allocation with a unique index on segments

**Status:** Proposed; direction agreed, final Gate B approval pending · **Date:** 2026-12-10

## Context
Seats are sold per trip and segment (C-19). Many people may request one at the same moment.

## Problem
How do we prevent a seat being sold twice for overlapping journeys, while allowing sales that do not overlap?

## Alternatives

| Option | Safe? | Main drawback |
|---|---|---|
| Check, then save | **No** | Two requests can both see "free", even inside transactions |
| Lock the whole trip | Yes | Buyers of different seats block each other |
| One document per seat with a bit per segment | If our code is perfect | Does not record the owner; a bug could free someone else's seat |
| One document per seat per segment | Yes | Up to 10 times more documents |
| **One document per seat with a segment list** | **Yes, if segments are correct** | Relies on one index, and on correct segment values |

## Decision
Store one `seatAllocations` document per seat, per booking, listing its segments. A unique index on `tripId`, `coachCode`, `seatLabel`, and `segments` makes MongoDB refuse any overlap.

Full detail is in [Database design, section 5](../DATABASE-DESIGN.md#5-preventing-double-booking). In short:

**Segment validation.** The index compares whatever values it is given, so wrong values would defeat it. Segments are never accepted from the browser. The server calculates them from the two stops, the model refuses empty, repeated, or non-consecutive lists, and the database refuses empty or repeated ones.

**One array only.** `segments` is the only array in the index; the other three fields are single values. MongoDB [does not allow](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-multikey/) more than one array field in a compound index.

**Expired allocations.** The index knows nothing about time, so an expired allocation **still blocks its seat** until it is deleted. A new hold therefore deletes it first, in the same transaction.

**Whole bookings expire.** When one seat of an expired booking is wanted, the whole booking is closed and *all* its seats are freed.

**Errors.** MongoDB's driver retries a temporary conflict. It does not retry a duplicate-key error, so we restart the whole operation, up to 3 attempts, then report the seat as taken.

## Why it fits
The product's most important rule (BO-2) is enforced by the database, so a mistake in our booking flow cannot sell a seat twice, provided the segments are right. That one remaining condition is small and easy to test.

## Consequences
- **Good:** buyers of different seats do not wait for each other.
- **Good:** freeing a seat is deleting a document.
- **Bad:** without the index there is no protection, so the API refuses to start if it is missing.
- **Bad:** a trip's stops can never change once seats are sold, because segment numbers would shift ([ADR-008](ADR-008-trip-snapshots.md)).
- **Tested:** a throwaway prototype supported this design ([results](../DATABASE-DESIGN.md#59-prototype-test)). The real code still needs its own tests.
