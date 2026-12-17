# ADR-0010: Deployment and Scalability

**Status:** Accepted  
**Date:** 2026-11-28  
**Supersedes:** Single Vercel deployment proposal

## Context

Client and server are separate deployables. Both are hosted on Vercel. MongoDB Atlas is the managed database.

## Decision

Use two Vercel projects:

- web client
- server API

Use preview deployments per PR and production deployment from `main`. Use Atlas with a transaction-capable cluster. Prefer `/api/*` rewrites to simplify client/server communication.

## Alternatives

- Single Vercel project: rejected by separate-deployment decision.
- Self-hosting or Kubernetes: rejected as excessive for MVP.
- Multi-region: deferred.

## Consequences

**Positive**

- Independent release cycles
- Simple managed hosting
- Clear client/server boundary

**Negative**

- Two deployment pipelines
- More environment variables and integration testing
- Database remains the critical scaling point
