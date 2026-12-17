# ADR-0005: Better Auth with MongoDB Adapter

**Status:** Accepted  
**Date:** 2026-11-28  
**Supersedes:** Auth.js proposal

## Context

The product owner selected Better Auth, roles must be enforced server-side only, and the database is MongoDB Atlas.

## Decision

Use **Better Auth** with its official MongoDB adapter. Authentication and role evaluation occur in the server application only.

MVP requirements:

- Email/password credentials
- Server-side session validation
- Passenger/Operator/Admin roles stored and interpreted server-side
- No email verification
- No client-side role authority

## Alternatives

- Auth.js: not selected.
- Hosted auth provider: not selected.
- Custom auth: rejected.

## Consequences

**Positive**

- Official MongoDB adapter exists
- TypeScript-native fit
- Roles remain under application control

**Negative**

- Auth configuration is our responsibility
- Initial Admin provisioning remains deferred under AMB-009
- Registration field validation remains deferred under AMB-006
