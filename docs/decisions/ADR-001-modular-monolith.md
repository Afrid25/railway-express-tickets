# ADR-001: Modular monolith

**Status:** Proposed; direction agreed, final Gate B approval pending · **Date:** 2026-12-10

## Context
One small team is building a demo with no fixed deadline (C-01, C-05).

## Problem
Should the API be one program or several?

## Alternatives

| Option | For | Against |
|---|---|---|
| Microservices | Parts scale separately | Confirming a booking changes booking, seat, and payment data together, which is hard across services. More to deploy and monitor |
| Unstructured monolith | Fastest to start | Rules spread everywhere and become hard to change |
| **Modular monolith** | Simple to run; transactions work across modules | Boundaries rely on discipline |

## Decision
One Express API divided into modules, following the [call rules](../SYSTEM-ARCHITECTURE.md#42-who-may-call-whom).

## Consequences
- **Good:** one deployment, simple transactions, and a module could be separated later.
- **Bad:** nothing technically prevents breaking the boundaries; code review must catch it.
