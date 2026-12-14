# ADR-003: Separate web and API apps, one repository, one address

**Status:** Proposed; direction agreed, final Gate B approval pending. The technology stack is confirmed (C-15) · **Date:** 2026-12-10

## Context
The frontend is Next.js with TypeScript; the backend is Express with JavaScript.

## Problem
How should the two be stored, connected, and kept in step?

## Alternatives

**Storage**

| Option | For | Against |
|---|---|---|
| Two repositories | Independent | One change needs two pull requests; they drift apart |
| **One repository with npm workspaces** | One change, one review; npm already installed | Slightly more setup |

**Connection**

| Option | For | Against |
|---|---|---|
| Browser calls the API at its own address | One less step | Browsers restrict cookies between different sites, so login can fail |
| **Web app forwards `/api` to Express** | Browser sees one address; cookies just work | Small extra delay |
| Next.js replaces Express | One app | Not the agreed stack |

## Decision
One repository. The web app forwards `/api` to Express. TypeScript types are generated from the OpenAPI contract (C-21).

## Consequences
- **Good:** login works wherever each part is hosted, so U-09 matters less.
- **Good:** generated types reveal mismatches while building, not after release.
- **Bad:** the backend is not type-checked, so its validation and tests matter more.
