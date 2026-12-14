# System Architecture

**Project:** Railway Express Tickets
**Status:** Gate B revision 2, awaiting final approval
**Last updated:** 2026-12-10
**Related:** [Business rules](BUSINESS-RULES.md) · [Database design](DATABASE-DESIGN.md) · [Decision register](ASSUMPTIONS-AND-OPEN-QUESTIONS.md)

---

## 1. Overview

```mermaid
flowchart LR
    U["Browser"] --> W["Web app: Next.js"]
    W -- "/api requests" --> A["API: Express"]
    A --> D[("MongoDB Atlas")]
    A <--> S["SSLCommerz sandbox"]
    J["Background jobs"] --- A
```

| Part | Responsible for | Never does |
|---|---|---|
| **Web app** | Pages, forms, seat map, countdown | Decide prices, availability, or payment status; access the database |
| **API** | All rules, data, security, and payment | Produce pages |
| **Background jobs** | Expired holds, unresolved payments, cancelled trips | Anything correctness depends on being on time |

The API is the only place rules are enforced, because anything in a browser can be altered by its user.

**The browser sees one address.** The web app forwards `/api` requests to Express ([ADR-003](decisions/ADR-003-frontend-backend-separation.md)), so login cookies work wherever each part is hosted.

## 2. Decisions

All are **proposed** until Gate B is approved. You have agreed the direction of 001–003 and 005–009; 010 is new.

| ADR | Decision | Main alternative | Why ours fits |
|---|---|---|---|
| [001](decisions/ADR-001-modular-monolith.md) | One API, divided into modules | Microservices | Booking needs transactions across modules |
| [002](decisions/ADR-002-mongodb.md) | MongoDB with transactions | PostgreSQL | Your chosen stack, and it can do the job safely |
| [003](decisions/ADR-003-frontend-backend-separation.md) | Two apps in one repository, one public address | Next.js for everything | Your chosen stack; avoids cookie problems |
| 004 | *Authentication: not written yet; reserved for Gate C* | – | Depends on security and hosting (U-09) |
| [005](decisions/ADR-005-seat-allocation.md) | Unique index on seat segments | Locking | The database itself refuses double booking |
| [006](decisions/ADR-006-payment-integration.md) | Server verifies and reconciles payments | Trust the notification | Unverified payments confirm nothing; known problems reach an admin |
| [007](decisions/ADR-007-hold-expiry.md) | Check expiry on use, plus cleanup | TTL index | Exact timing, even if the server slept |
| [008](decisions/ADR-008-trip-snapshots.md) | A trip is a fixed copy | Read live plan data | Sold tickets never change |
| [009](decisions/ADR-009-state-machines.md) | Separate booking, payment, and refund states | One combined status | Handles double and late payments |
| [010](decisions/ADR-010-trip-cancellation.md) | Trip cancellation is stored and resumed | One large transaction | Survives a restart |

## 3. Repository

```
railway-express-tickets/
├── apps/
│   ├── web/            Next.js, TypeScript
│   └── api/            Express, JavaScript
├── docs/
├── package.json        npm workspaces
└── README.md
```

npm workspaces, because npm is already installed and the project needs nothing more.

## 4. API structure

```
apps/api/src/
├── config/             Environment settings, database connection
├── modules/            One folder per business area
├── integrations/
│   └── sslcommerz/     The only code that talks to SSLCommerz
├── jobs/               Background jobs
├── middlewares/        Login, roles, validation, errors
├── utils/              Time, money
├── app.js              Builds the Express app
└── server.js           Starts it
```

### 4.1 Modules

| Module | Responsible for | Collections |
|---|---|---|
| `auth` | Registration, login (Gate C) | – |
| `users` | Accounts, roles | `users` |
| `stations` | Stations | `stations` |
| `routes` | Routes and fares | `routes`, `fares` |
| `trains` | Trains and coach layouts | `trains`, `coachLayouts` |
| `schedules` | Timetables | `schedules` |
| `trips` | Opening trips, search | `trips` |
| `inventory` | Seat maps, availability, allocations | `seatAllocations` |
| `bookings` | Holds, confirmation, cancellation, tickets | `bookings` |
| `payments` | Payment attempts, verification, reconciliation | `payments` |
| `refunds` | Refunds and approval | `refunds` |
| `audit` | Record of admin changes | `auditLogs` |

**Compared with the brief:** `coaches` joined `trains`; `seats` became `inventory`; `tickets` joined `bookings`; `trips`, `refunds`, and `audit` are new.

### 4.2 Who may call whom

```mermaid
flowchart TD
    payments --> bookings
    payments --> refunds
    payments --> sslcommerz["sslcommerz integration"]
    refunds --> sslcommerz
    bookings --> trips
    bookings --> inventory
    bookings --> refunds
    trips --> inventory
    trips --> schedules
    trips --> routes
    trips --> trains
    schedules --> routes
    schedules --> trains
    routes --> stations
    auth --> users
```

Every admin operation also calls `audit`; those arrows are left out for clarity.

1. **Only `inventory` touches seat allocations.** The most dangerous logic has one home.
2. **A module never uses another's database models**, only its service functions.
3. **Arrows never form a circle.** To keep it so, cancelling a trip belongs to `bookings`, which tells `trips`.
4. When a transaction spans modules, the session is passed along, so all changes succeed or fail together.

### 4.3 Inside a module

| File | Job |
|---|---|
| `*.routes.js` | URLs and required role |
| `*.validation.js` | Check incoming data |
| `*.controller.js` | Turn a request into a service call, and the result into a response |
| `*.service.js` | **The business rules** |
| `*.model.js` | Mongoose schema and indexes |

There is no separate repository layer: Mongoose already fills that role, and another layer would add files without benefit.

## 5. Web structure

```
apps/web/src/
├── app/                Pages (App Router)
├── components/
│   ├── ui/             shadcn/ui
│   ├── shared/         Demo notice, status labels
│   └── layouts/
├── features/
│   ├── search/
│   ├── booking/        Seat map, countdown, passenger form
│   ├── account/
│   └── admin/
├── lib/                API client, formatting
└── types/              Generated from OpenAPI (C-21)
```

The brief's `hooks`, `services`, and `constants` folders are added only if something shared needs them.

| Page | Rendering | Why |
|---|---|---|
| Search results, trip details | Server Component, not cached | Availability must be current |
| Seat map, countdown, forms | Client Component | Interactive |
| Admin lists | Server Component with interactive parts | Mostly reading |

The countdown uses the expiry time sent by the server. It is only a display; the server decides.

## 6. Important flows

### 6.1 Holding seats

```mermaid
sequenceDiagram
    actor P as Passenger
    participant B as bookings
    participant T as trips
    participant I as inventory
    participant D as MongoDB
    P->>B: Hold KA-12 and KA-13, B to D
    B->>T: Trip, times, fares
    T-->>B: On sale, segments 1 and 2
    rect rgb(240,240,240)
        Note over B,D: One transaction
        B->>D: Re-check trip is on sale
        B->>I: Are the seats free?
        I->>D: Stop if any claim is live
        B->>D: Close expired bookings, free all their seats
        B->>D: Save booking as HELD
        I->>D: Save 2 allocations
    end
    alt Accepted
        B-->>P: Held until 10:10
    else Refused by unique index
        B-->>P: Seat taken, choose again
    end
```

### 6.2 Paying

```mermaid
sequenceDiagram
    actor P as Passenger
    participant Y as payments
    participant S as SSLCommerz
    participant D as MongoDB
    P->>Y: Pay
    Y->>D: Save attempt as PENDING, if none is open
    Y->>S: Create payment session
    S-->>Y: Payment page address
    Y-->>P: Go to payment page
    P->>S: Pays
    S->>Y: Notification
    Y->>S: Verify: is this genuine?
    S-->>Y: Yes, with amount and currency
    rect rgb(240,240,240)
        Note over Y,D: One transaction
        Y->>D: Payment SUCCEEDED, if not already
        Y->>D: Confirm booking, or create refund
    end
    Note over Y,S: If SSLCommerz does not answer, stay PENDING and ask again later
```

The attempt is saved **before** contacting SSLCommerz, so if we crash there is still a record to reconcile. A unique index allows only one open attempt per booking.

When the passenger returns, SSLCommerz may send the browser to us in a way that omits the login cookie *(unverified)*. So the return address is an API endpoint needing no login. It triggers verification, then redirects to a normal page where the passenger is logged in.

## 7. Background jobs

| Job | Every | Does |
|---|---|---|
| Expire holds | 1 minute | Closes expired holds |
| Reconcile payments | 5 minutes | Asks SSLCommerz about unresolved payments (R-20), using a lookup that is **unverified** |
| Finish trip cancellations | 1 minute, and at start-up | Resumes any cancellation still in progress |
| Consistency check | Daily | Reports records that disagree, such as an active booking on a cancelled trip (R-21) |

They run inside the API process. Each is safe to repeat, interrupt, or run twice.

**Alternative:** a job queue such as BullMQ, which needs a Redis server. Not justified for a few small jobs. **Trade-off:** free hosting may put an idle API to sleep, pausing jobs. Seats remain correct because expiry is checked on use; unsettled payments and trip cancellations would wait until the API wakes.

## 8. Errors and failures

1. Services raise errors with a code, such as `SEAT_TAKEN`. One central handler turns them into responses.
2. Unexpected errors are logged in detail, without personal data or secrets (NFR-006). Users see only a general message.

| Failure | Response |
|---|---|
| MongoDB unavailable | API reports unhealthy; no transaction is half-saved |
| Two requests collide | One wins; the other retries from a fresh read ([detail](DATABASE-DESIGN.md#57-errors-and-retries)) |
| A critical index is missing | API refuses to start |
| SSLCommerz unavailable when paying | Passenger may retry; hold not extended (C-29) |
| SSLCommerz unavailable when verifying | Payment stays unresolved; the hold may end, making it late |
| A payment cannot be settled | Shown to an admin after 24 hours |
| API stops during a trip cancellation | Resumes at start-up |
| API crashes mid-payment | Reconciliation tries to settle it; otherwise an admin sees it |
| API crashes mid-refund | Stays `PROCESSING`; gateway checked before any retry |

## 9. What this does not cover

Login method (ADR-004), API endpoints, security, testing, and hosting belong to Gate C.
