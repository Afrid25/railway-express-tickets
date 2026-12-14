# ADR-008: A trip is a fixed copy of the plan

**Status:** Proposed; direction agreed, final Gate B approval pending; depends on R-08 and R-19 · **Date:** 2026-12-10

## Context
Admins may edit routes, trains, and fares after tickets are sold (C-03).

## Problem
What happens to trips already on sale?

## Alternatives

| Option | For | Against |
|---|---|---|
| Read the live plan | No duplication | Removing a stop would corrupt sold seats, and fares could change mid-booking |
| Keep versions of everything | Full history | Complicated for a demo |
| **Copy into the trip when it opens** | Simple and safe | Duplicated data |

## Decision
Opening a trip copies its stops, times, coach list, and fares. They then never change. Coach layouts are referenced rather than copied, because a layout in use cannot be edited.

## Why it fits
Segment numbers depend on the stop list ([ADR-005](ADR-005-seat-allocation.md)), so it must not change under sold seats.

## Consequences
- **Good:** a ticket always shows what was bought.
- **Good:** search and booking read one document.
- **Bad:** a wrong fare or time cannot be edited. The admin must cancel the trip, and its passengers must rebook. Trips should therefore be opened only for the near future.
- **Bad:** a cancelled trip that had bookings cannot be reopened for the same train and date.
