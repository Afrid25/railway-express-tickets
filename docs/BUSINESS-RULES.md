# Business Rules and Domain Model

**Project:** Railway Express Tickets
**Status:** Gate B revision 2, awaiting final approval
**Last updated:** 2026-12-10
**Related:** [Database design](DATABASE-DESIGN.md) · [System architecture](SYSTEM-ARCHITECTURE.md) · [Decision register](ASSUMPTIONS-AND-OPEN-QUESTIONS.md)

References: **C** confirmed, **A** assumed, **R** recommended, **INV** a rule that must always hold (section 8).

---

## 1. Domain model

| Term | Meaning |
|---|---|
| **Station** | A place where trains stop |
| **Route** | An ordered list of stations, in one direction |
| **Coach layout** | A reusable seat plan for one travel class |
| **Train** | A named, numbered service made of coaches, each using a coach layout |
| **Schedule** | When a train runs a route: stop times, weekdays, and validity dates |
| **Fare** | The price for one route, class, and origin–destination pair |
| **Trip** | One train running on one date (C-17). **This is what passengers book** |
| **Segment** | The stretch between two consecutive stops of a trip |
| **Journey** | The part of a trip one passenger travels, from origin to destination |
| **Seat allocation** | A claim on one seat, on one trip, for certain segments |
| **Booking** | 1–4 seats for one journey on one trip |
| **Payment** | One attempt to pay for a booking |
| **Refund** | Money owed back for one payment |

```mermaid
flowchart LR
    ST["Station"] --> RT["Route"]
    RT --> SC["Schedule"]
    CL["Coach layout"] --> TN["Train"]
    TN --> SC
    RT --> FR["Fare"]
    SC -- "opened for a date" --> TP["Trip"]
    FR -- "copied into" --> TP
    TP --> SA["Seat allocation"]
    BK["Booking"] --> SA
    BK --> PY["Payment"]
    PY --> RF["Refund"]
```

The left side is the plan, which admins edit. A trip is a **fixed copy** of the plan for one date, so editing the plan never disturbs tickets already sold (R-08, [ADR-008](decisions/ADR-008-trip-snapshots.md)).

## 2. Trips and time

1. Times are stored in UTC and shown in Asia/Dhaka time (A-02).
2. A trip's **service date** is the date it leaves its first station (A-09). A passenger boarding after midnight travels on the next calendar date, and search uses the date at *their* station.
3. The following are measured from departure at the **passenger's boarding station**:

| Rule | Limit | Source |
|---|---|---|
| Earliest booking | 10 days before the travel date | C-26 |
| Sales close | 30 minutes before departure | C-27 |
| Cancellation closes | 24 hours before departure; exactly 24 hours is still allowed | C-23 |

4. A trip is either `ON_SALE` or `CANCELLED`, and a cancelled trip never goes back on sale. "Departed" is worked out from the time, not stored.
5. Once open, a trip's stops, coaches, and fares cannot change. A mistake is fixed by cancelling it. A trip that never had a booking can be deleted and opened again (R-19).

## 3. Segments and seat allocation

Suppose a trip stops at A, B, C, and D. Stops are numbered from 0, and segment *n* runs from stop *n* to the next:

```
Stop:      0        1        2        3
           A ────── B ────── C ────── D
Segment:       0        1        2
```

A journey from stop *o* to stop *d* uses segments *o* to *d − 1*. **Two journeys conflict only if they share a segment.**

| Existing sale of seat KA-12 | New request | Segments | Result |
|---|---|---|---|
| A → B (segment 0) | B → D | 1, 2 | **Allowed:** nothing shared |
| A → C (segments 0, 1) | B → D | 1, 2 | **Refused:** segment 1 shared |
| B → C (segment 1) | A → D | 0, 1, 2 | **Refused:** segment 1 shared |
| B → C (segment 1) | A → B, and separately C → D | 0 and 2 | **Both allowed** |

A seat counts as **free** for a journey when no live allocation covers any of its segments. An allocation is *live* if it is sold, or held and not yet expired.

**Counting free seats:** count *distinct seats* taken, not allocations. One seat sold A→B and again C→D has two allocations but is one unavailable seat for a passenger travelling A→D.

How this is enforced is in [Database design, section 5](DATABASE-DESIGN.md#5-preventing-double-booking).

## 4. Hold

A hold is not a separate record. It is a booking in the `HELD` state, plus its seat allocations with an expiry time. One record cannot disagree with itself.

```mermaid
stateDiagram-v2
    state "Free" as Free
    state "Held (has expiry time)" as Held
    state "Sold (no expiry time)" as Sold
    [*] --> Free
    Free --> Held: passenger confirms seats
    Held --> Sold: payment verified in time
    Held --> Free: 10 minutes pass, released, or trip cancelled
    Sold --> Free: booking cancelled
    Free --> Sold: late payment, seat reclaimed (C-31)
```

*This shows one seat, for one set of segments.*

1. All requested seats are held, or none are (INV-02).
2. The expiry is set once and never extended (C-29).
3. One active hold per account (C-30).
4. The expiry *time* decides whether a hold is live, not whether cleanup has run (INV-05).
5. The passenger may release a hold early.
6. When a hold ends, **all** its seats are freed, even if someone wanted only one.
7. When actions collide, the database lets one win; the other re-reads and decides afresh. Every collision is listed in [ADR-007](decisions/ADR-007-hold-expiry.md#collisions).

| If these happen together | Result |
|---|---|
| Payment and expiry | Confirmed, or the payment is late |
| Payment and release | Confirmed and the release refused, or released and a refund due |
| Payment and another passenger's new hold | One gets the seats; never both |
| Release and expiry | Seats freed once |

## 5. Booking

```mermaid
stateDiagram-v2
    [*] --> HELD: seats held
    HELD --> CONFIRMED: payment verified in time
    HELD --> EXPIRED: time runs out or passenger releases
    HELD --> CANCELLED: admin cancels trip
    EXPIRED --> CONFIRMED: late payment, all C-31 conditions met
    CONFIRMED --> CANCELLED: passenger or admin cancels
    CANCELLED --> [*]
```

| From | To | Conditions | Happens together with |
|---|---|---|---|
| – | `HELD` | Trip on sale, within C-26 and C-27, 1–4 free seats, no other active hold, user is a passenger | Seats held; price fixed |
| `HELD` | `CONFIRMED` | Payment verified; hold not expired. **Allowed after sales close (C-33)** | Seats become sold |
| `HELD` | `EXPIRED` | Time ran out (`TIMEOUT`), or passenger released it (`RELEASED`) | Seats freed |
| `HELD` | `CANCELLED` | Admin cancels the trip | Seats freed |
| `EXPIRED` | `CONFIRMED` | Reason was `TIMEOUT`; payment verified; **before sales close**; trip on sale; **all original seats free** | Seats become sold |
| `CONFIRMED` | `CANCELLED` | Passenger, at least 24 hours before departure; or admin cancels the trip | Seats freed; refund becomes due |

Each change happens only if the booking is still in the "From" state. Anything not listed is refused. `EXPIRED` normally ends the story; the one exception is C-31.

**The states in the original brief**

| Suggested | Decision |
|---|---|
| `PENDING`, `PENDING_PAYMENT` | Merged into `HELD`. Both meant "seats reserved, not paid", and payment progress belongs to the payment |
| `CONFIRMED`, `CANCELLED`, `EXPIRED` | Kept |
| `REFUND_PENDING`, `REFUNDED` | Moved to the refund. A refund can exist without a cancelled booking, as when someone pays twice |

**Tickets** are not separate records. A ticket is the printable view of a `CONFIRMED` booking, so a cancelled booking *cannot* have a valid one.

## 6. Payment

Each attempt to pay is its own record. It answers one question: *did the money arrive?*

```mermaid
stateDiagram-v2
    [*] --> PENDING: attempt started
    PENDING --> SUCCEEDED: verified, correct, low risk
    PENDING --> FAILED: gateway says no, or replaced by a new attempt
    PENDING --> REVIEW: wrong amount, high risk, or no answer in 24 hours
    FAILED --> SUCCEEDED: gateway later reports success
    FAILED --> REVIEW: late result is wrong, risky, or still unknown
    REVIEW --> SUCCEEDED: re-check comes back clean
    REVIEW --> FAILED: confirmed that no money arrived
    REVIEW --> REJECTED: admin rejects, refund due
    SUCCEEDED --> [*]
    REJECTED --> [*]
```

`FAILED` can still become `SUCCEEDED`, because the gateway knows best whether money moved. `REJECTED` is allowed only when money did arrive.

### 6.1 Verification

A payment counts only after **our server asks SSLCommerz** and the transaction ID, amount, and currency all match (FR-015). The browser returning to our site, or a notification arriving, only prompts that check.

### 6.2 Starting a payment

**A booking has at most one open (`PENDING`) attempt.** A unique index enforces this, so two clicks, two tabs, or two devices cannot open two at once.

1. Check that the hold is active and passenger details are complete.
2. Save a `PENDING` attempt with a new transaction ID.
3. Ask SSLCommerz for a payment page, and save its address.

If step 2 is refused because an attempt is already open:

| The open attempt | Response |
|---|---|
| Has a payment page | Send the passenger to that same page |
| Is under 30 seconds old with no page yet | "Preparing your payment, please wait" |
| Is older with no page | Its creation failed, and the passenger was never sent there. Mark it `FAILED` and start again |

**Trying again:** we first ask SSLCommerz about the open attempt. If it succeeded, apply it. Otherwise mark it `FAILED` and start another. **An old payment page might still be payable**, so a replaced attempt keeps being checked until we have a definite answer.

While an attempt is in `REVIEW`, no new attempt may start, because the passenger may already have paid (R-22).

**This controls double payment but cannot prevent it.** A passenger with an old page open could pay on both.

### 6.3 When several attempts succeed

1. The **first one our server verifies** that can confirm the booking does so. This may not be the first one paid.
2. **Every other** successful attempt gets its own refund due (R-12).
3. If two are verified at the same instant, both try to change the same booking. One wins; the other retries, finds it confirmed, and becomes a refund.
4. If none can confirm it, as when all are late, each gets a refund due.
5. If the booking is later cancelled, only the payment that confirmed it creates a new refund. The others already have theirs.

*Example:* a passenger pays twice, then cancels in time. First payment: confirmed the booking, refunded on cancellation. Second: refunded as a duplicate. Two payments, two refunds.

### 6.4 What a verified payment does

Check in order; the **first matching row applies**. "Arrives" means when our server verifies the payment (R-17). On any retry, start again from row 1.

| # | Situation | Result | Source |
|---|---|---|---|
| 1 | This payment was already applied or rejected | Nothing | C-22 |
| 2 | Wrong amount or currency, or high risk | `REVIEW`; booking unchanged | FR-015, R-11 |
| 3 | Another payment already confirmed this booking | Refund due | R-12 |
| 4 | Booking or trip is cancelled | Refund due | R-12, C-25 |
| 5 | Hold still active | **Confirm**, even after sales close | C-33 |
| 6 | Passenger had released the hold | Refund due | R-16 |
| 7 | Sales have closed | Refund due, **even if seats are free** | C-33 |
| 8 | All original seats are free | **Confirm** | C-31 |
| 9 | Otherwise | Refund due | C-31 |

Rows 3–9 all set the payment to `SUCCEEDED`, because the money did arrive.

**A consequence to accept knowingly:** if SSLCommerz is slow or down, a passenger who paid *on time* may be verified late and lose the seats. They get a refund, not a ticket. Keeping the seats longer would extend the hold, which C-29 forbids.

### 6.5 Reconciliation

1. Every 5 minutes we ask SSLCommerz about each payment over 10 minutes old without a definite answer (R-20).
2. After 24 hours without one, it moves to `REVIEW`. We do not call it failed, because we do not know.
3. A daily check looks for records that disagree, such as a cancelled paid booking with no refund, and shows them to an admin (R-21).

**Reconciliation can fail** if SSLCommerz is down, our server is asleep, or lookup by transaction ID is not available. **That lookup is unverified.** Without it, lost notifications need a manual check of SSLCommerz's merchant records. See [ADR-006](decisions/ADR-006-payment-integration.md).

## 7. Refund

```mermaid
stateDiagram-v2
    [*] --> DUE: money must be returned
    DUE --> PROCESSING: admin approves (C-28)
    PROCESSING --> COMPLETED: refunded or recorded as simulated
    PROCESSING --> FAILED: gateway refuses
    FAILED --> PROCESSING: admin retries
    COMPLETED --> [*]
```

| Reason | Cause | Source |
|---|---|---|
| `PASSENGER_CANCELLED` | Cancelled in time | C-23 |
| `TRIP_CANCELLED` | Admin cancelled the trip | C-25 |
| `LATE_PAYMENT` | Late, and not eligible to confirm | C-31, C-33, R-16 |
| `DUPLICATE_PAYMENT` | Paid twice | R-12 |
| `PAYMENT_REJECTED` | Admin rejected a payment in review | R-18 |

1. A refund is for the full amount received. There is at most one per payment (INV-09).
2. The system creates it automatically; **nothing is sent until an admin approves** (C-28).
3. Approval cannot change the amount or decline it (R-14).
4. If the sandbox refund is unavailable, it is recorded as `SIMULATED`.
5. If the system stops mid-refund, it must ask the gateway what happened before retrying, so money is never sent twice.

## 8. Rules that must always hold

| ID | Rule | Enforced by |
|---|---|---|
| INV-01 | A seat never has two allocations sharing a segment of the same trip | **Database:** unique index |
| INV-02 | A booking holds all its seats or none | **Transaction** |
| INV-03 | A booking has 1–4 seats, on one trip, for one journey, in one class; its segments exactly match that journey | Validation ([detail](DATABASE-DESIGN.md#53-validating-segments)) |
| INV-04 | An account has at most one active hold | **Database:** unique index |
| INV-05 | An expired hold never blocks another passenger, even if cleanup has not run | Expiry checked inside the hold **transaction** |
| INV-06 | A booking is confirmed only by a payment our server verified | Conditional update in a **transaction** |
| INV-07 | A payment result is applied at most once, however often it is reported | Conditional update in a **transaction** |
| INV-08 | Every payment **we have verified** as successful either confirmed its booking or has a refund due | Same **transaction** as INV-07 |
| INV-09 | A payment has at most one refund, sent only after approval | **Database:** unique index, plus conditional update |
| INV-10 | A cancelled or expired booking holds **none** of its seats and has no valid ticket | **Transaction**, freeing all seats together; ticket derived from booking state |
| INV-11 | A cancelled trip ends with no held or confirmed bookings, even after a restart | Resumable workflow (section 9) |
| INV-12 | Prices are calculated by the server and fixed when seats are held | Server calculation |
| INV-13 | After sales close, no hold starts and no late payment confirms a booking | Check against server time |
| INV-14 | Admin accounts never hold seats | Role check |
| INV-15 | An open trip's stops, coaches, and fares never change | No edit operation exists |
| INV-16 | A train has at most one trip per service date | **Database:** unique index |
| INV-17 | A booking has at most one open payment attempt | **Database:** unique index |

INV-06 to INV-08 cover payments we know about. They cannot cover one SSLCommerz never tells us of (section 6.5).

Wherever possible the *database* refuses a violation, so a bug in our code cannot break the rule.

## 9. Cancelling a trip

Decision record: [ADR-010](decisions/ADR-010-trip-cancellation.md).

A trip may have hundreds of bookings, too many for one safe transaction. So progress is stored in the database and a job finishes the work.

```mermaid
flowchart TD
    A["Admin cancels trip"] --> B["Save: trip CANCELLED, cancellation IN_PROGRESS"]
    B --> C{"Any active bookings left?"}
    C -- "Yes" --> D["Take one booking"]
    D --> E["One transaction: cancel if still active, free all seats, create refund if paid"]
    E -- "Saved" --> C
    E -- "Failed" --> F["Record error, try others, retry later"]
    F --> C
    C -- "No" --> G{"2 minutes since cancellation?"}
    G -- "No" --> C
    G -- "Yes" --> H["Cancellation DONE"]
    R["Server restarts"] -.-> S["Job finds IN_PROGRESS trips"]
    S -.-> C
```

### 9.1 Steps

1. **Start.** Change the trip from `ON_SALE` to `CANCELLED` and mark its cancellation `IN_PROGRESS`, in one update. New holds stop at once. Cancelling again only shows progress.
2. **Find work.** List bookings on the trip still `HELD` or `CONFIRMED`. *This question is the to-do list*, so there is no progress marker to lose.
3. **Handle each** in its own transaction:
   - Set it to `CANCELLED`, *only if* still active.
   - Delete all its allocations.
   - If it was confirmed, create a refund due for the payment that confirmed it.
4. **Repeat** until none remain. A failing booking is skipped, recorded, shown to an admin, and retried on every later run. It is never given up on.
5. **Finish.** Mark `DONE` when none remain **and** 2 minutes have passed. A hold or payment that was mid-transaction at the moment of cancellation could still appear, but MongoDB ends any transaction after 60 seconds by default, so after 2 minutes none can.

The admin sees bookings remaining, errors, and refunds awaiting approval. `DONE` means every booking is resolved, not that every refund has been sent.

### 9.2 Why it survives a restart

| Server stops | On restart |
|---|---|
| Before step 1 is saved | Trip still on sale; admin tries again |
| After step 1 | Job finds `IN_PROGRESS` and continues |
| During a booking | That transaction is undone; the booking is still active, so it is found again |
| After a booking | It is no longer active, so it is skipped |
| Before `DONE` is saved | Job finds nothing left and marks it |

As a final safeguard, the daily check (R-21) looks for active bookings on *any* cancelled trip.

### 9.3 Why nobody is refunded twice

1. A booking is cancelled only *if still active*, and its refund is created in the same transaction. A second attempt matches nothing.
2. `refunds` has a unique index on `paymentId`, so the database refuses a second refund for the same payment.
3. If a passenger cancels at the same moment, one wins. Either way there is one refund.

| Payment on the trip | Refund |
|---|---|
| Confirmed a booking that was still active | One, created here |
| Already has a refund (earlier cancellation, duplicate, or late) | Keeps its existing one |
| Still `PENDING` | One if it later succeeds (6.4, row 4) |
| In `REVIEW` | One if rejected, or if it clears |
| `FAILED` | None, unless it later succeeds |

## 10. Passenger data

How long to keep passenger details is **unresolved (U-13)**. A proposal is in [Database design, section 8.1](DATABASE-DESIGN.md#81-proposed-retention-and-anonymization-r-23).
