# ADR-002: MongoDB with transactions

**Status:** Proposed; direction agreed, final Gate B approval pending. The choice of MongoDB Atlas is confirmed (C-15, C-16); this records how we use it · **Date:** 2026-12-10

## Context
Booking needs strong consistency: several records must change together, and a seat must never be sold twice.

## Problem
Can MongoDB provide that, and what must we be careful about?

## Alternatives

| Option | For | Against |
|---|---|---|
| PostgreSQL | Relational; can reject overlapping ranges directly, a natural fit for segments | Not the agreed stack |
| MongoDB without transactions | Simpler | A crash could leave seats held with no booking |
| **MongoDB with transactions and unique indexes** | Agreed stack; flexible documents suit coach layouts and trip copies | Fewer built-in safeguards than SQL |

On technical fit alone PostgreSQL would be a strong choice, but not by enough to justify changing your stack: a unique index on segments gives the same guarantee ([ADR-005](ADR-005-seat-allocation.md)).

## Decision
Use MongoDB Atlas, with transactions for changes that must happen together and unique indexes for rules that must never break.

## Consequences
- **Good:** one database, hosted free for a demo.
- **Bad:** MongoDB does not check references between collections, so our services must.
- **Bad:** transactions need a replica set. Atlas provides one; automated tests will need one too (Gate C).
- **Bad:** the free tier allows about 100 operations per second.
