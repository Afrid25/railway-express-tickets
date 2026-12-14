# Database Design

**Project:** Railway Express Tickets
**Status:** Gate B revision 2, awaiting final approval
**Last updated:** 2026-12-10
**Related:** [Business rules](BUSINESS-RULES.md) · [System architecture](SYSTEM-ARCHITECTURE.md) · [Decision register](ASSUMPTIONS-AND-OPEN-QUESTIONS.md)

---

## 1. Summary

MongoDB Atlas with Mongoose (C-15, C-16), using 13 collections:

| Group | Collections |
|---|---|
| Accounts | `users`, `auditLogs` |
| Railway plan | `stations`, `routes`, `fares`, `coachLayouts`, `trains`, `schedules` |
| Sales | `trips`, `seatAllocations`, `bookings` |
| Money | `payments`, `refunds` |

**Compared with the brief's suggested list**

| Suggested | Decision | Why |
|---|---|---|
| Seats | **Dropped** (C-18) | A physical seat has no life outside its coach. What changes is who has it on a trip, which is `seatAllocations` |
| Coaches | **Split** | Seat plans live in `coachLayouts`; each train lists its coaches. One 60-seat plan is entered once, not once per coach |
| Tickets | **Dropped** | A ticket is a view of a confirmed booking |
| – | **Added** `trips` (C-17) | One train on one date |
| – | **Added** `seatAllocations` | Prevents double booking (section 5) |
| – | **Added** `fares`, `refunds`, `auditLogs` | C-03, C-28, R-07 |

## 2. Relationships

```mermaid
erDiagram
    users ||--o{ bookings : makes
    stations ||--o{ routes : "listed in"
    routes ||--o{ fares : "priced by"
    routes ||--o{ schedules : "run by"
    coachLayouts ||--o{ trains : "used in"
    trains ||--o{ schedules : follows
    schedules ||--o{ trips : "opened as"
    trips ||--o{ bookings : sells
    trips ||--o{ seatAllocations : "has seats claimed by"
    bookings ||--o{ seatAllocations : claims
    bookings ||--o{ payments : "paid by"
    payments ||--o| refunds : "returned by"
    users ||--o{ auditLogs : causes
```

| Relationship | Why it exists |
|---|---|
| Route → schedules | One path can be run at several times |
| Route → fares | Price depends on the journey, not the departure time |
| Layout → trains | Many coaches share one seat plan |
| Schedule → trips | One weekly plan produces many dated trips |
| Trip → allocations | Seats are sold per trip, so selling one on Monday does not affect Tuesday |
| Booking → allocations | One allocation per seat, so up to 4 |
| Booking → payments | Each attempt is kept, so nothing paid is lost |
| Payment → refund | A refund returns one particular payment |

## 3. Embed or reference?

**Embed** data that is always read together and belongs to one parent. **Reference** data that is shared or changes independently. **Copy** data that must not change after a sale.

| Data | Choice | Why |
|---|---|---|
| Seats in a layout; stops in a route | Embed | Meaningless on their own |
| Passengers in a booking | Embed | At most 4, always shown with it |
| Stops, coach list, and fares in a trip | **Copy** | Later edits must not alter sold tickets (R-08) |
| Price and stations in a booking | **Copy** | A ticket must always read the same |
| Allocations | Reference | Must be unique across *all* bookings on a trip, which embedding cannot enforce |
| Payments, refunds | Reference | Separate lifecycles (C-20) |

**Trade-off of copying:** duplicated data, and a wrong fare on an open trip cannot be edited (R-19). We accept this because a ticket that changes after purchase is worse.

## 4. Collections

**Conventions**

- Every document has `_id`, `createdAt`, and `updatedAt`, not repeated below.
- All fields are required unless marked *optional*.
- **Money is a whole number of poisha** (BDT 455.00 is `45500`), because decimals cause rounding errors.
- Plan collections use Mongoose's optimistic concurrency, so the second of two simultaneous edits is refused (UC-08).

### 4.1 `users`
Accounts for passengers and admins.

| Field | Type | Rules |
|---|---|---|
| `email` | String | Lowercase, valid email |
| `passwordHash` | String | Never returned by queries by default |
| `role` | String | `PASSENGER` or `ADMIN`; exactly one (C-32) |
| `isActive` | Boolean | Default true |

**Indexes:** unique `email`.

### 4.2 `stations`

| Field | Type | Rules |
|---|---|---|
| `code` | String | Short, uppercase |
| `name` | String | Not empty |
| `isActive` | Boolean | Default true |

**Indexes:** unique `code`; `name`.

### 4.3 `routes`

| Field | Type | Rules |
|---|---|---|
| `name` | String | Not empty |
| `stationIds` | [ObjectId → stations] | Ordered; at least 2; no repeats |
| `isActive` | Boolean | Default true |

**Indexes:** unique `name`. The station list is fixed once a schedule uses it; a different path is a new route.

### 4.4 `fares`

| Field | Type | Rules |
|---|---|---|
| `routeId` | ObjectId → routes | |
| `classCode` | String | From the configured class list (A-11) |
| `fromStationId`, `toStationId` | ObjectId → stations | On the route, in travel order |
| `amount` | Integer (poisha) | Greater than 0 |

**Indexes:** unique (`routeId`, `classCode`, `fromStationId`, `toStationId`).

### 4.5 `coachLayouts`

| Field | Type | Rules |
|---|---|---|
| `name` | String | Not empty |
| `classCode` | String | From the configured class list |
| `seats` | [{`label`, `row`, `column`}] | 1–120; no repeated label or position |
| `isActive` | Boolean | Default true |

**Indexes:** unique `name`. Seats and class are fixed once a trip uses the layout; a change means a new layout.

### 4.6 `trains`

| Field | Type | Rules |
|---|---|---|
| `number` | String | Not empty |
| `name` | String | Not empty |
| `coaches` | [{`code`, `layoutId` → coachLayouts}] | At least 1; unique `code` within the train |
| `isActive` | Boolean | Default true |

**Indexes:** unique `number`.

### 4.7 `schedules`

| Field | Type | Rules |
|---|---|---|
| `trainId`, `routeId` | ObjectId | |
| `departureTime` | String | `HH:mm`, Dhaka time |
| `stopTimes` | [{`arrivalOffset`, `departureOffset`}] | Minutes after first departure; one per station, in order, increasing |
| `daysOfWeek` | [Integer] | At least one, 0–6 |
| `validFrom`, `validTo` | String | `YYYY-MM-DD`, in order |
| `isActive` | Boolean | Default true |

**Indexes:** `trainId`. Minute offsets handle midnight without special cases: 02:10 the next day is simply a larger number.

### 4.8 `trips`
One train on one date. Everything below except `status` and `cancellation` is fixed when the trip opens (INV-15).

| Field | Type | Rules |
|---|---|---|
| `trainId`, `routeId`, `scheduleId` | ObjectId | |
| `trainNumber`, `trainName` | String | Copied |
| `serviceDate` | String | `YYYY-MM-DD` at the first station |
| `status` | String | `ON_SALE` or `CANCELLED` |
| `stops` | [{`stationId`, `stationName`, `arrivalAt`, `departureAt`}] | Copied; UTC; first has no arrival, last no departure |
| `coaches` | [{`code`, `classCode`, `layoutId`, `seatCount`}] | Copied |
| `fares` | [{`classCode`, `fromStop`, `toStop`, `amount`}] | Copied; stops by number |
| `cancellation` | {`state`, `reason`, `by`, `startedAt`, `completedAt`, `lastError`} | *Optional*; `state` is `IN_PROGRESS` or `DONE` |

**Indexes**

| Index | Purpose |
|---|---|
| Unique (`trainId`, `serviceDate`) | INV-16 |
| (`stops.stationId`, `stops.departureAt`) | Passenger search |
| (`status`, `serviceDate`) | Admin lists |
| `cancellation.state` | Resuming cancellations after a restart |

### 4.9 `seatAllocations`
One document per claimed seat, per booking. It exists only while the seat is held or sold.

| Field | Type | Rules |
|---|---|---|
| `tripId` | ObjectId → trips | |
| `coachCode`, `seatLabel` | String | Exist on the trip |
| `classCode` | String | Copied, for counting |
| `segments` | [Integer] | At least 1; whole numbers from 0; consecutive; no repeats; fixed once saved (5.3) |
| `bookingId` | ObjectId → bookings | |
| `expiresAt` | Date or null | A date while held, **null once sold** |

**Indexes**

| Index | Purpose |
|---|---|
| **Unique (`tripId`, `coachCode`, `seatLabel`, `segments`)** | **INV-01: prevents double booking.** `segments` is its only array |
| `bookingId` | Find or free a booking's seats |

### 4.10 `bookings`

| Field | Type | Rules |
|---|---|---|
| `reference` | String | Random, not guessable from another |
| `userId`, `tripId` | ObjectId | |
| `status` | String | `HELD`, `CONFIRMED`, `EXPIRED`, `CANCELLED` |
| `endReason` | String | *Optional*: `TIMEOUT`, `RELEASED`, `PASSENGER`, `TRIP_CANCELLED` |
| `origin`, `destination` | {`stationId`, `stationName`, `stop`, `time`} | Copied; origin before destination |
| `classCode` | String | |
| `seats` | [{`coachCode`, `seatLabel`, `fare`, `passenger`}] | 1–4 |
| `seats.passenger` | {`name`, `age`} | Empty when held; required before payment (C-24) |
| `contactPhone` | String | Empty when held; required before payment (C-24) |
| `totalAmount` | Integer (poisha) | Sum of seat fares |
| `holdExpiresAt`, `salesCloseAt` | Date | Set when held |
| `paidBy` | {`paymentId`, `amount`, `gatewayReference`} | *Optional*; set on confirmation |
| `history` | [{`from`, `to`, `reason`, `by`, `at`}] | Every state change; no personal data |
| `anonymizedAt` | Date | *Optional*; only if R-23 is approved |

**Indexes**

| Index | Purpose |
|---|---|
| Unique `reference` | Lookup |
| **Unique `userId`, only where `status` is `HELD`** | **INV-04: one active hold** |
| (`userId`, `createdAt` descending) | Booking history |
| (`tripId`, `status`) | Trip cancellation, admin |
| (`status`, `holdExpiresAt`) | Expiry cleanup |

### 4.11 `payments`

| Field | Type | Rules |
|---|---|---|
| `bookingId`, `userId` | ObjectId | |
| `transactionId` | String | Ours; at most 30 characters (SSLCommerz limit) |
| `amount` | Integer (poisha) | Copied from the booking |
| `currency` | String | `BDT` |
| `status` | String | `PENDING`, `SUCCEEDED`, `FAILED`, `REVIEW`, `REJECTED` |
| `statusReason` | String | *Optional*; why it failed or needs review |
| `outcome` | String | *Optional*: `BOOKING_CONFIRMED` or `REFUND_DUE` |
| `gatewayUrl`, `gatewayReference` | String | *Optional* |
| `receivedAmount`, `receivedCurrency`, `riskLevel` | Integer, String, String | *Optional*; as verified |
| `nextCheckAt` | Date | *Optional*; set while the result is not definite, **even if marked `FAILED`** |
| `events` | [{`type`, `at`, `summary`}] | Last 20, for tracing. **Never card data** |

**Indexes:** unique `transactionId`; **unique `bookingId` only where `status` is `PENDING`** (INV-17); `nextCheckAt`; `status`.

### 4.12 `refunds`

| Field | Type | Rules |
|---|---|---|
| `paymentId`, `bookingId`, `userId` | ObjectId | |
| `amount` | Integer (poisha) | The amount received |
| `gatewayReference` | String | Copied; needed to ask for the refund *(unverified, ADR-006)* |
| `reason` | String | See [business rules, section 7](BUSINESS-RULES.md#7-refund) |
| `status` | String | `DUE`, `PROCESSING`, `COMPLETED`, `FAILED` |
| `method` | String | *Optional*: `SANDBOX` or `SIMULATED` |
| `gatewayRefundId`, `failureReason` | String | *Optional* |
| `approvedBy`, `approvedAt`, `completedAt` | ObjectId, Date, Date | *Optional* |

**Indexes:** unique `paymentId` (INV-09); (`status`, `createdAt`).

### 4.13 `auditLogs`

| Field | Type | Rules |
|---|---|---|
| `actorId` | ObjectId → users | |
| `action` | String | Such as `TRIP_CANCELLED` |
| `entityType`, `entityId` | String, ObjectId | |
| `changes` | Object | Before and after; no secrets or personal data |

**Indexes:** (`entityType`, `entityId`, `createdAt`). Added to, never edited.

## 5. Preventing double booking

Decision record: [ADR-005](decisions/ADR-005-seat-allocation.md).

### 5.1 The danger

The obvious approach is "check the seat is free, then save". Two requests can both check before either saves:

```mermaid
sequenceDiagram
    actor R as Rahim
    participant DB as Database
    actor K as Karim
    R->>DB: Is KA-12 free?
    K->>DB: Is KA-12 free?
    DB-->>R: Yes
    DB-->>K: Yes
    R->>DB: Save my allocation
    K->>DB: Save my allocation
    Note over DB: Seat sold twice
```

**A transaction alone does not fix this.** MongoDB stops two transactions changing the *same* document, but here each adds a *different* new one, so it sees no conflict.

### 5.2 The solution: a unique index on segments

Each allocation lists its segments. The index is unique on trip + coach + seat + segments. Because `segments` is a list, MongoDB makes **one index entry per segment**:

| Allocation | Index entries |
|---|---|
| Rahim: KA-12, A→C, segments [0, 1] | (KA-12, **0**), (KA-12, **1**) |
| Karim: KA-12, B→D, segments [1, 2] | (KA-12, **1**), (KA-12, **2**) |

Both need (KA-12, **1**), so the database accepts one and refuses the other, however close together they arrive. Segments [0] and [1, 2] share no entry, so both are accepted.

MongoDB documents that a unique index on a list [applies across separate documents](https://www.mongodb.com/docs/manual/core/index-unique/), which is exactly what we need.

### 5.3 Validating segments

The index can only compare the values it is given. A list that is empty or too short would leave a seat unprotected, so the values are checked at three levels:

| Level | Check |
|---|---|
| **Calculation** | The browser sends two stations, **never segments**. One server function finds their stop numbers *o* and *d* on the trip, requires *o < d*, and returns *o* to *d − 1* |
| **Model** (Mongoose) | At least one value; whole numbers from 0; each exactly one more than the last, so repeats are impossible; cannot be changed after saving |
| **Database** (MongoDB schema validation) | A list of at least one whole number, none below 0, no repeats. This applies even if code bypasses the model |

The server also checks that the last segment exists on the trip, and that each coach and seat exactly matches the trip's layout. Otherwise "ka-12" and "KA-12" would count as different seats.

| Bad value | Why it matters |
|---|---|
| `[]` | Conflicts with no real journey, so **the seat could be sold twice** |
| `[1]` when the journey uses 1 and 2 | Segment 2 is unprotected, so **the seat could be sold twice** |
| `[1, 1]` | Harmless to the index, but reveals a bug |
| `["1"]` | Text is not the number 1, so **the seat could be sold twice** |
| `[1, 3]` | Impossible for a train journey |

The second case is the one the model and database cannot detect, so the calculation function needs the most thorough tests (AC-33).

### 5.4 Only one array in the index

| Field | Type | Array? |
|---|---|---|
| `tripId` | ObjectId | No |
| `coachCode` | String | No |
| `seatLabel` | String | No |
| `segments` | [Integer] | **Yes, the only one** |

MongoDB [allows at most one](https://www.mongodb.com/docs/manual/core/indexes/index-types/index-multikey/) array field in a compound index, so this is valid. Each document describes one seat, which is why `seatLabel` is not a list.

### 5.5 Holding seats, step by step

Before the transaction: check the user's role and the requested seats, and refuse repeats.

Inside **one transaction**:

1. Read the trip. Stop unless it is on sale and sales are open. Calculate segments and price.
2. If this user's previous hold has expired, close it (5.6).
3. Find allocations that overlap the requested seats.
4. If any is live, stop: "seat taken".
5. Close every booking that owns an expired one (5.6).
6. Create the booking as `HELD`.
7. Create one allocation per seat, in seat order.

If anything fails, all of it is undone and nothing is held. Step 4 gives a friendly message in ordinary cases. **The index is the real protection.**

### 5.6 Expired allocations

**The index does not know about time.** After 10 minutes an allocation still exists, and still owns its index keys:

| | Seat map says | Saving a new allocation |
|---|---|---|
| Hold active | Taken | Refused |
| **Hold expired, not yet cleaned up** | **Free** | **Refused, unless the old one is deleted first** |
| Old allocation deleted | Free | Accepted |

The middle row is why step 5 exists: it deletes the old allocation, and step 7 saves the new one in the same transaction.

**Closing an expired booking** always follows the same steps, whether done by a new hold or the cleanup job:

1. Set the booking to `EXPIRED` with reason `TIMEOUT`, *only if* it is still `HELD` and past its expiry.
2. If that matched, delete **all** its allocations, found by `bookingId`, not just the seat someone wants.
3. If it did not match, delete nothing and start again from a fresh read.

*Example:* Rahim's expired booking held KA-12, KA-13, and KA-14. Karim requests only KA-12. Rahim's whole booking is closed, Karim gets KA-12, and KA-13 and KA-14 become free for anyone. Freeing only KA-12 would leave a booking marked expired that still blocks two seats.

**Safety check:** if an expired-looking allocation belongs to a `CONFIRMED` booking, something is wrong. It is *not* deleted: the seat is treated as taken and the problem is logged.

**Why not let MongoDB delete them?** Its automatic deletion (a "TTL index") runs on its own schedule and would not update the booking. See [ADR-007](decisions/ADR-007-hold-expiry.md), which also covers collisions between payment, release, expiry, and new holds.

### 5.7 Errors and retries

| Error | Meaning | Response |
|---|---|---|
| **Write conflict** (labelled `TransientTransactionError`) | Another transaction is changing the same thing *now* | MongoDB's driver runs the transaction again |
| **Duplicate key** (11000), on seats | Someone *already saved* an overlapping allocation | Not retried by the driver. We restart from step 1, up to 3 attempts. The fresh read normally reports "seat taken", or clears the old one if expired |
| **Duplicate key**, on one active hold | The user already has a hold | Same restart; if it is still active, offer to continue or release it |
| **Duplicate key**, on booking reference | Random reference already used | Restart with a new one |
| **Unknown commit result** | Connection lost while saving | The driver retries the commit. If still unknown, the passenger tries again; if the first did succeed, they are offered that hold |
| Anything else | Unexpected | Undo, log, show a general error |

Rules for the code:

1. A duplicate-key error **ends the transaction**. It must not be caught inside and ignored.
2. Every attempt re-reads everything, including the time.
3. A transaction may run several times, so it must do nothing but database work.
4. Operations inside a transaction run one after another, never in parallel.
5. Wait a short random time between our own attempts. Saving in seat order also reduces conflicts between bookings that share several seats.
6. Stop after 5 seconds in total and report a temporary problem *(proposed)*.

### 5.8 Alternatives considered

| Approach | Why not |
|---|---|
| Check then save | Sells seats twice (5.1) |
| Lock the whole trip | Correct, but passengers buying *different* seats would block each other |
| One document per seat with a bit per segment | Fast, but nothing records *who* holds each bit, so one bug could free another passenger's seat |
| One document per seat per segment | Equally safe, but 4 seats over 10 segments needs 40 documents instead of 4 |
| **One document per seat with a segment list** | **Chosen:** database-enforced, few documents, records the owner |

**Trade-off:** safety depends on the index existing. At start-up the server checks INV-01's and INV-04's indexes, including that they are unique, and **refuses to start without them**.

### 5.9 Prototype test

On 2026-12-10 we tested this design with a throwaway script against a real local MongoDB 8.3. It is not part of the repository.

| Test | Result |
|---|---|
| 50 buyers at once for one seat, 10 rounds | Exactly 1 winner every round |
| The same, using "check then save" in a transaction *without* the index | **All 50 "won"**, confirming the danger in 5.1 |
| A→B and B→C accepted, then A→C refused | As designed |
| Random overlapping 2-seat requests | No overlaps, no partial holds |
| Empty, repeated, text, negative, or fractional segments | All refused by the database |
| A second array in an index | Refused by MongoDB |
| Expired allocation left in place | Still blocks a plain save (5.6) |
| One seat of an expired 3-seat booking taken | Whole booking expired, nothing left behind |
| Payment against a new hold, 200 collisions, run twice | Both outcomes occurred; never both, always a refund when payment lost |
| Payment against release, 200 collisions, run twice | Both outcomes occurred; never both |
| 20 identical payment results | Applied once |
| Two payments for one booking, 20 times | One confirmed, one refund due |
| Trip cancellation stopped partway, then resumed by two workers | All cancelled; 20 paid bookings, 20 refunds |

**Limits:** it used the MongoDB driver directly rather than Mongoose, on one local database rather than Atlas. The interruption was simulated by stopping the work, not by killing a server. SSLCommerz was not involved. A segment beyond the last stop was accepted by the database, as expected, because only the server can check that.

The real code still needs its own automated tests for AC-03 to AC-06 and AC-33 to AC-42. **Write the seat tests before any other booking code.**

## 6. Transactions

A transaction makes several changes succeed or fail together.

| Operation | Changes | Transaction? |
|---|---|---|
| Hold seats | Booking, allocations | **Yes** |
| Expire or release a hold | Booking, allocations | **Yes** |
| Apply a verified payment | Payment, then booking and allocations, or refund | **Yes** |
| Cancel a booking | Booking, allocations, refund | **Yes** |
| Cancel a trip | Trip, then each booking with its seats and refund | One per booking ([why](BUSINESS-RULES.md#9-cancelling-a-trip)) |
| Reject a payment in review | Payment, refund | **Yes** |
| Approve a refund | One document | No: a single conditional update is enough |
| Open trips | One document each | No: the unique index prevents duplicates |

1. **Never contact SSLCommerz inside a transaction.** A slow reply would hold locks, and an undone transaction cannot undo a payment.
2. **Every state change is conditional**: "set to `CONFIRMED` *if still* `HELD`". If nothing matched, someone got there first.
3. Use majority write concern and snapshot reads. Section 5.7 describes retries.

**Why duplicate notifications are harmless:** the transaction starts with "set this payment to `SUCCEEDED` if it is not already". Of five identical notifications, one matches. The other four match nothing and stop.

## 7. Main queries

| Query | How |
|---|---|
| Search | Trips where one stop is the origin, leaving on the chosen date, and another is the destination; then keep those with origin first |
| Free seats per class | Total seats minus *distinct* seats with a live, overlapping allocation |
| Seat map | Trip's layouts, plus live overlapping allocations |
| Booking history | By `userId`, newest first, in pages |

Availability shown on screen may be a moment old. It is checked again when seats are held.

## 8. Limits and data lifecycle

- Atlas's [free tier](https://www.mongodb.com/docs/atlas/reference/free-shared-limitations/) allows 0.5 GB and 100 operations per second. That suits a demo, but not heavy load testing: the 50-request test (AC-05) should run on a local database.
- Allocations are deleted when seats are freed. The booking keeps its own copy of seat details.
- The free tier's backup options need checking at Gate C.

### 8.1 Proposed retention and anonymization (R-23)

**U-13 is still open. Nothing here is approved, and every period is only a suggestion.** We have not researched legal requirements.

**Principle:** keep the *business* record (trip, seats, price, status) and remove the *person* (name, age, phone) once no longer needed.

| Data | Proposed period | Then |
|---|---|---|
| Passenger details on bookings never paid for | 7 days after the hold ended | Anonymize |
| Passenger details on other bookings | 90 days after the travel date | Anonymize |
| Payments and refunds | Kept; they hold no names or card data | – |
| Account email | Until the person asks for deletion | Anonymize |
| Audit records | Kept; personal data is never written to them | – |
| Server logs | 30 days; personal data is never logged (NFR-006) | Delete |

**Anonymizing a booking** replaces each name with "Removed", clears ages and the contact phone, and records `anonymizedAt`. It cannot be undone.

**It must wait** while the booking has a payment or refund still unresolved, or a journey that has not finished.

**How:** a daily job finds bookings past their period without `anonymizedAt`. It is safe to repeat. Bookings gain one field and nothing else in the design changes, so U-13 does not block Gate B.

**Deleting an account** would anonymize its email, remove its password, deactivate it, and anonymize its past bookings. It would be refused while a trip is upcoming or a refund unfinished. This is not an MVP feature; an admin can deactivate accounts (FR-033).

**Limit:** anonymized details remain in any backups until those expire.

| Alternative | Why not recommended |
|---|---|
| Keep everything | Holds personal data without a reason |
| Delete whole bookings | Breaks payment history |
| Erase all demo data regularly | Simplest, and sensible for a public demo, but removes visitors' booking history |
