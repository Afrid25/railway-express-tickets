# Product Requirements Document

**Project:** Railway Express Tickets
**Status:** Gate A approved (2026-12-10)
**Last updated:** 2026-12-10
**Related:** [User flows](USER-FLOWS.md) · [Assumptions and open questions](ASSUMPTIONS-AND-OPEN-QUESTIONS.md)

**How to read this document.** The *Basis* column shows where each requirement comes from: **C** confirmed by the owner, **A** assumed, **R** recommended, **U** unresolved. The IDs are defined in the [register](ASSUMPTIONS-AND-OPEN-QUESTIONS.md). *Brief* means the original project brief listed it as a candidate feature; approving this document confirms it.

---

## 1. Project overview

Railway Express Tickets is a demonstration web application for booking train tickets in Bangladesh. Passengers search for trains, pick seats, pay through a sandbox gateway, and manage their bookings. Administrators manage the railway data and monitor bookings and payments.

It is not connected to Bangladesh Railway, and its tickets are not valid for travel (C-01, C-02).

## 2. Problem statement

Train booking looks like a simple form but is a hard inventory problem:

- One seat can be sold several times on one trip, as long as the journeys do not overlap. On a train from A to C via B, a seat can be sold A–B to one passenger and B–C to another.
- Many people may try to take the same seat at the same moment.
- Payment happens on another company's system, so confirmation can arrive late, twice, or never.

A convincing demonstration must handle all three correctly.

## 3. Product vision

A booking experience that feels real to a passenger, with seat and payment handling that would stand up to an engineer's review.

## 4. Business objectives

| ID | Objective | How we will know |
|---|---|---|
| BO-1 | Demonstrate a complete, realistic booking workflow | A visitor can go from search to ticket without help |
| BO-2 | Demonstrate sound engineering | No seat is ever sold twice for overlapping journeys, proven by automated tests |
| BO-3 | Be manageable without a developer | An admin can set up a new train and open it for sale using only the admin screens |
| BO-4 | Never be mistaken for an official service | The demo notice appears on every page and ticket |

## 5. Target users

| User | Need |
|---|---|
| Passenger (demo visitor) | Find a train, choose a seat, and book quickly |
| Administrator (project owner) | Set up railway data and see what is happening |
| Reviewer (employer, client, or engineer) | Judge the quality of the product and code |

A reviewer is an audience, not a system role.

## 6. User roles and permissions

The Passenger and Admin roles are confirmed (C-12). *Visitor* means someone not logged in.

| Action | Visitor | Passenger | Admin |
|---|:---:|:---:|:---:|
| Search trains; view timetables, fares, and seats | ✓ | ✓ | ✓ |
| Register and log in | ✓ | – | – |
| Hold seats, book, and pay | – | ✓ | – |
| View or cancel own bookings | – | ✓ | – |
| View all bookings, payments, and users | – | – | ✓ |
| Manage railway data and trips | – | – | ✓ |

Admin accounts cannot book. A person who needs both roles uses two accounts (C-32).

## 7. Functional requirements

Everything here is proposed for the MVP. Future work is in section 10.

### 7.1 Accounts

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-001 | Passenger registration | A visitor creates an account; a duplicate email is rejected | Brief, A-05 |
| FR-002 | Login and logout | A user signs in and out securely; failed logins do not reveal whether the email exists | C-11 |
| FR-003 | Access control | Users reach only what their role allows, passengers see only their own bookings, and admins cannot book | C-12, C-32 |

### 7.2 Search

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-004 | Station selection | The user picks origin and destination from active stations; they must differ | Brief |
| FR-005 | Train search | Given origin, destination, and date, the user sees every trip on sale that stops at the origin before the destination. Dates go up to 10 days ahead, and sales close 30 minutes before departure from the origin | C-11, C-26, C-27 |
| FR-006 | Filter and sort results | Results can be filtered by class and sorted by departure time, duration, or fare | Brief |
| FR-007 | Trip details | The user sees all stops and times, plus the fare for each class | Brief |
| FR-008 | Seat availability | Each class shows how many seats are free for the whole requested journey | C-19 |

### 7.3 Booking

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-009 | Seat map | The passenger sees each coach's layout, with every seat shown as free or taken for their journey | C-06 |
| FR-010 | Hold seats | The passenger reserves 1–4 seats for 10 minutes. Either all are held or none are. An account has one active hold at a time | C-08, C-09, C-30 |
| FR-011 | Hold expiry | Unpaid seats become available again when the hold ends, and the passenger is told. The hold is never extended | C-08, C-29 |
| FR-012 | Passenger details | The passenger enters a name and age for each traveller and one contact phone for the booking; invalid entries are explained. Age does not affect the fare | C-10, C-24, C-34 |
| FR-013 | Booking review | The passenger sees the journey, seats, travellers, a total calculated by the server, and the cancellation terms | Brief, C-23 |

### 7.4 Payment

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-014 | Start payment | The passenger goes to the SSLCommerz sandbox to pay the server's total. A booking has one open attempt at a time | C-04, C-22 |
| FR-015 | Verify payment | A booking is confirmed only after our server checks the payment directly with SSLCommerz, including amount and currency | C-22 |
| FR-016 | Handle repeated notifications | Receiving the same payment result many times has the same effect as once. If two attempts both succeed, one confirms the booking and the other has a refund due | C-22, R-12 |
| FR-017 | Handle failed payments | The passenger can retry until the hold ends | Brief |
| FR-018 | Handle late payments | A payment verified after the hold ended never takes another passenger's seat. Before sales close, the booking is confirmed if all its seats are free. In every other case a full refund is due | C-22, C-31, C-33 |
| FR-019 | Reconcile payments | The system finds payments with no final result and checks them; those it cannot settle are shown to an admin | C-22 |

### 7.5 Tickets and booking management

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-020 | Ticket | A confirmed booking has a printable ticket with a unique reference and the demo notice | C-01, R-06 |
| FR-021 | Booking history | The passenger sees their bookings and each one's status | Brief |
| FR-022 | Cancel a booking | Until 24 hours before departure from the boarding station, the passenger can cancel a whole booking for a full refund. Its seats are released and its ticket becomes invalid | C-13, C-23 |
| FR-023 | Process and track refunds | An admin approves each refund. It goes through the SSLCommerz sandbox if that works, otherwise it is recorded as simulated. Passenger and admin see whether it is due, in progress, or complete | C-28 |

### 7.6 Administration

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-024 | Manage stations | Admin adds, edits, and deactivates stations | C-03 |
| FR-025 | Manage trains, coaches, and seat layouts | Admin defines a train, its coaches, their class, and their seat layout | C-03, C-18 |
| FR-026 | Manage routes | Admin defines an ordered list of stops | C-03 |
| FR-027 | Manage schedules | Admin sets stop times, running days, and validity dates | C-03 |
| FR-028 | Manage fares | Admin sets fares; a trip missing a fare cannot be sold for that journey | C-03, R-05 |
| FR-029 | Manage trips | Admin opens dated trips for sale from a schedule; no duplicates for the same train and date | C-17 |
| FR-030 | Cancel a trip | Admin stops sales; every booking on the trip is cancelled and refunded in full. The work continues after a server restart | C-25, C-28 |
| FR-031 | Monitor bookings | Admin searches and views bookings | Brief |
| FR-032 | Monitor payments | Admin views payments, including those needing attention | Brief, C-22 |
| FR-033 | Manage users | Admin views accounts and deactivates or reactivates them | Brief |
| FR-034 | Dashboard | Admin sees key counts: upcoming trips, bookings, payments needing attention | Brief |
| FR-035 | Audit record | Admin changes to fares, trips, bookings, and refunds are recorded with who and when | R-07 |

### 7.7 Site-wide

| ID | Requirement | Expected outcome | Basis |
|---|---|---|---|
| FR-036 | Demo notice | Every page and ticket states that this is a demo | C-01, R-01 |

## 8. Non-functional requirements

All numeric targets are **recommendations** for a portfolio project, to be confirmed.

| ID | Area | Requirement |
|---|---|---|
| NFR-001 | API security | Every input is validated, and every protected endpoint checks role and ownership on the server |
| NFR-002 | Reliability | An interrupted booking does not leave seats blocked after its hold ends. An interrupted payment or trip cancellation resumes automatically, or is shown to an admin |
| NFR-003 | Seat consistency | With 50 simultaneous attempts for one seat, exactly one succeeds |
| NFR-004 | Payment integrity | Prices, roles, and payment status sent by the browser are never trusted |
| NFR-005 | Performance | 95% of searches respond within 1 second, excluding free-hosting start-up delay |
| NFR-006 | Privacy | Only approved passenger data is collected; no card data is stored; personal data and secrets are never logged |
| NFR-007 | Usability | All passenger flows work on a phone-sized screen |
| NFR-008 | Accessibility | Passenger pages target WCAG 2.2 AA; seat status is never shown by colour alone |
| NFR-009 | Maintainability | Critical booking and payment logic is tested, with at least 80% coverage overall |
| NFR-010 | Configurability | Secrets and environment settings live outside the code |
| NFR-011 | Observability | Errors and payment events are logged with enough detail to trace a booking |

## 9. MVP scope

The MVP is FR-001 to FR-036. It is complete when a passenger can search, book, pay, view, and cancel, using data an admin entered.

If scope must shrink, cut in this order: FR-034 dashboard, FR-006 filter and sort, FR-035 audit record. Seat consistency, payment verification, and the demo notice are never cut.

## 10. Future features

Items marked with a U ID are unresolved. They are listed here provisionally and move into the MVP if the owner decides so.

- Support staff role (C-12)
- Cancelling individual seats (C-13)
- Password reset and email verification (U-08)
- Email or SMS notifications (U-08)
- PDF tickets and QR codes
- Return journeys (A-03)
- Child or concession fares (C-34)
- Bangla interface (U-11)
- Reports and analytics
- File import of schedules

## 11. Business constraints

- No claim to issue official tickets (C-01)
- No live payments (C-04)
- Cancellation follows C-23 only; no other refund or cutoff policy without approval (C-14)
- Fixed technology stack (C-15)
- No real railway data feed; all data is entered by admins (C-03)

## 12. Assumptions

The full list is in the [register](ASSUMPTIONS-AND-OPEN-QUESTIONS.md#2-assumed). The most consequential are:

- **A-04:** a booking covers one trip, one journey, and one class.
- **A-08:** every seat in a class costs the same for the same journey.
- **A-09:** trains may run past midnight.

Open questions U-08 to U-12 remain unresolved. None blocks Gate B.

## 13. Dependencies

| Dependency | Needed for | Status |
|---|---|---|
| SSLCommerz sandbox account | Payment | Not confirmed; owner to register |
| MongoDB Atlas account | Any running backend | Approved (C-16); account not yet set up |
| Public web address | Payment notifications | Not decided (U-09, A-10) |
| Sample railway data | A usable demo | Not decided (U-10) |
| Visual direction | Frontend UI | Deferred (C-05) |

## 14. Acceptance criteria

The MVP is accepted when all of these pass.

| ID | Criterion | Covers |
|---|---|---|
| AC-01 | A visitor can search without logging in, and must log in to hold seats | FR-002, FR-005 |
| AC-02 | Search never returns a trip that visits the destination before the origin | FR-005 |
| AC-03 | On a route A–B–C, one seat can be sold A–B and B–C to different people | FR-008, FR-010 |
| AC-04 | While that seat is sold A–B, nobody can hold it for A–C | FR-008, FR-010 |
| AC-05 | With 50 simultaneous attempts for one seat, exactly one succeeds | NFR-003 |
| AC-06 | If one of several chosen seats is taken, none are held | FR-010 |
| AC-07 | A fifth seat is refused by the server | FR-010 |
| AC-08 | An unpaid seat can be held by someone else once 10 minutes have passed | FR-011 |
| AC-09 | Opening the payment success page without paying does not confirm a booking | FR-015 |
| AC-10 | A payment with the wrong amount or currency does not confirm a booking | FR-015 |
| AC-11 | Delivering one payment notification five times produces one confirmation | FR-016 |
| AC-12 | A late payment never takes a seat someone else now holds | FR-018 |
| AC-13 | A payment whose notification never arrives is still resolved or shown to an admin | FR-019 |
| AC-14 | A passenger cannot view or cancel another passenger's booking | FR-003 |
| AC-15 | A passenger cannot reach any admin function | FR-003 |
| AC-16 | After cancellation, the seats can be sold again and the ticket shows as invalid | FR-022 |
| AC-17 | An admin can set up and open a new trip without a developer | FR-024 to FR-029 |
| AC-18 | Every page and ticket shows the demo notice | FR-036 |
| AC-19 | Exactly 24 hours or more before departure from the boarding station, a passenger can cancel and a full refund becomes due | FR-022, FR-023 |
| AC-20 | Less than 24 hours before that departure, the server refuses cancellation | FR-022 |
| AC-21 | No refund is carried out until an admin approves it, and approving twice refunds once | FR-023 |
| AC-22 | When an admin cancels a trip, sales stop and every booking is cancelled with a full refund due | FR-030 |
| AC-23 | A date more than 10 days ahead cannot be booked | FR-005, FR-010 |
| AC-24 | Seats cannot be held less than 30 minutes before departure from the boarding station; the train's departure from its first station does not matter | FR-005, FR-010 |
| AC-25 | A booking for several travellers needs a name and age for each, and one contact phone | FR-012 |
| AC-26 | An account with an active hold cannot create a second one | FR-010 |
| AC-27 | Starting payment does not extend the hold | FR-011 |
| AC-28 | An admin account cannot hold seats or book | FR-003 |
| AC-29 | A late payment before sales close confirms the booking only if all its seats are free; otherwise a full refund is due | FR-018 |
| AC-30 | A late payment after sales close is never confirmed, even if all its seats are free; a full refund is due | FR-018 |
| AC-31 | A hold that started before sales close can still be paid for until it expires | FR-010, FR-018 |
| AC-32 | Passengers of different ages pay the same fare for the same journey and class | FR-012, FR-013 |
| AC-33 | Segments that are empty, repeated, out of range, not consecutive, or not whole numbers are refused; calculated segments exactly match the journey for every pair of stops | FR-010 |
| AC-34 | When one seat of an expired multi-seat booking is taken, that booking is expired and **all** its seats are freed | FR-011 |
| AC-35 | The API does not start if an index that prevents double booking is missing | NFR-003 |
| AC-36 | When payment and another passenger's hold collide as a hold expires, exactly one gets the seats; if the payment loses, a refund is due | FR-011, FR-018 |
| AC-37 | When payment and release collide, the booking is either confirmed with the release refused, or released with a refund due (R-16) | FR-011, FR-018 |
| AC-38 | Two passengers taking *different* seats of one expired booking at the same moment both succeed | FR-010, FR-011 |
| AC-39 | If the API is stopped partway through cancelling a trip, then after restart every booking is cancelled and each payment that had confirmed one has exactly one refund | FR-030 |
| AC-40 | Cancelling a trip twice, or at the same moment as a passenger cancels, creates at most one refund per payment | FR-022, FR-030 |
| AC-41 | Several simultaneous "pay" requests for one booking create one open attempt | FR-014 |
| AC-42 | If two attempts for one booking succeed while it can still be confirmed, even at the same moment, one confirms it and the other has a refund due | FR-016 |
| AC-43 | While SSLCommerz is unavailable for verification, the booking is not confirmed, the passenger is told, and checking resumes later | FR-015, FR-019 |
| AC-44 | A payment without a definite answer after 24 hours is shown to an admin and is not labelled failed (R-20) | FR-019 |
| AC-45 | A refund made without the gateway is clearly labelled simulated | FR-023 |

AC-13 and AC-43 depend on SSLCommerz features that are still **unverified**. There are no criteria for data retention, because U-13 is open.


## 15. Out of scope

- Selling valid railway tickets, or connecting to Bangladesh Railway
- Live payments
- National ID collection or verification
- Waitlists and standing tickets
- Live train tracking
- Native mobile apps
- Ticket checking on board or at stations
- Freight, catering, or other railway services
