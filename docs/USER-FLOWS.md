# User Flows and Use Cases

**Project:** Railway Express Tickets
**Status:** Gate A approved (2026-12-10)
**Last updated:** 2026-12-10
**Related:** [PRD](PRD.md) · [Assumptions and open questions](ASSUMPTIONS-AND-OPEN-QUESTIONS.md)

IDs such as C-08 or U-08 are defined in the [register](ASSUMPTIONS-AND-OPEN-QUESTIONS.md). A **C** reference is a confirmed decision. An **R** reference is our recommendation and is not yet confirmed.

These flows describe what users experience. Formal booking and payment states belong to Gate B.

| Use case | Actor | Requirements |
|---|---|---|
| [UC-01 Register and log in](#uc-01-register-and-log-in) | Visitor | FR-001, FR-002 |
| [UC-02 Search for a train](#uc-02-search-for-a-train) | Visitor or passenger | FR-004 to FR-008 |
| [UC-03 Choose and hold seats](#uc-03-choose-and-hold-seats) | Passenger | FR-009 to FR-011 |
| [UC-04 Enter details and pay](#uc-04-enter-details-and-pay) | Passenger | FR-012 to FR-019 |
| [UC-05 View a ticket](#uc-05-view-a-ticket) | Passenger | FR-020, FR-021 |
| [UC-06 Cancel a booking](#uc-06-cancel-a-booking) | Passenger | FR-022, FR-023 |
| [UC-07 Admin login and dashboard](#uc-07-admin-login-and-dashboard) | Admin | FR-002, FR-003, FR-034 |
| [UC-08 Set up railway data](#uc-08-set-up-railway-data) | Admin | FR-024 to FR-028 |
| [UC-09 Open trips for sale](#uc-09-open-trips-for-sale) | Admin | FR-029 |
| [UC-10 Cancel a trip](#uc-10-cancel-a-trip) | Admin | FR-030 |
| [UC-11 Monitor bookings and payments](#uc-11-monitor-bookings-and-payments) | Admin | FR-019, FR-023, FR-031, FR-032 |
| [UC-12 Manage users](#uc-12-manage-users) | Admin | FR-033 |

---

## 1. Passenger journey

```mermaid
flowchart TD
    A["Open website"] --> B["Search: from, to, date"]
    B --> C{"Any trains?"}
    C -- "No" --> B
    C -- "Yes" --> D["Compare and filter results"]
    D --> E["View seat map and choose 1 to 4 seats"]
    E --> F{"Logged in?"}
    F -- "No" --> G["Log in or register"]
    G --> H
    F -- "Yes" --> H{"All seats still free?"}
    H -- "No" --> E
    H -- "Yes" --> I["Seats held, 10 minutes starts"]
    I --> J["Enter passenger details"]
    J --> K["Review booking"]
    K --> L["Pay at SSLCommerz sandbox"]
    L --> M{"Server verified payment?"}
    M -- "Failed, time left" --> K
    M -- "Verified in time" --> N["Booking confirmed, ticket issued"]
    M -- "Verified late" --> P["Late payment handling, UC-04"]
    M -- "No result yet" --> Q["Shown as processing"]
    I -. "10 minutes pass unpaid" .-> X["Hold expires, seats released"]
    X --> B
```

### UC-01: Register and log in

| | |
|---|---|
| **Actor** | Visitor |
| **Preconditions** | None |
| **Expected outcome** | The visitor is logged in as a passenger and returned to what they were doing |

**Main flow**
1. The visitor opens registration and enters email and password (A-05).
2. The system validates them and creates a passenger account.
3. The visitor is logged in.

**Alternative flows**
- The visitor already has an account and logs in.
- Login was requested while reserving seats: after login they return to the same trip and seat choice. No seats are held until login succeeds (A-07).

**Failure scenarios**

| Situation | System response |
|---|---|
| Email already registered | Reject, and offer login |
| Invalid email or weak password | Explain what to fix |
| Wrong email or password | One general message that does not say which was wrong |
| Repeated failed logins | Temporarily limit attempts |
| Account deactivated | Refuse login |
| Forgotten password | Depends on email, which is unresolved (U-08) |

### UC-02: Search for a train

| | |
|---|---|
| **Actor** | Visitor or passenger |
| **Preconditions** | At least one trip is on sale |
| **Expected outcome** | The user sees correct trips, times, fares, and availability |

**Main flow**
1. The user chooses origin, destination, and date.
2. The system lists trips that stop at the origin before the destination, with times, fares, and free seats per class for that journey.
3. The user filters or sorts, then opens a trip to see all its stops.

**Alternative flows**
- **Overnight train:** the search date is the day the train leaves *the user's* origin, which may be the day after it left its first station (A-09).
- **Sold out:** the trip is shown but cannot be booked (C-07).

**Failure scenarios**

| Situation | System response |
|---|---|
| Same origin and destination | Ask the user to change one |
| Date in the past or more than 10 days ahead (C-26) | Explain the valid range |
| No matching trips | Say so, and keep the search editable |
| Less than 30 minutes before departure from the user's origin (C-27) | Do not offer it for booking |
| Service unavailable | Error message with a retry option |

### UC-03: Choose and hold seats

| | |
|---|---|
| **Actor** | Passenger |
| **Preconditions** | The trip is on sale; the passenger is logged in by step 3 |
| **Expected outcome** | All chosen seats are reserved for 10 minutes, or none are |

**Main flow**
1. The user picks a class and sees the seat map for their journey.
2. The user chooses 1–4 seats (C-09).
3. The user confirms, logging in if needed.
4. The system checks every seat for every segment of the journey and holds them all together.
5. A 10-minute countdown starts. It covers everything up to payment and is never extended (C-08, C-29).

**Alternative flows**
- The seat is sold for another part of the route that does not overlap: it shows as free (C-19).
- The passenger gives up the hold: the seats are released immediately.

**Failure scenarios**

| Situation | System response |
|---|---|
| Someone else took a seat first | Hold nothing, say which seat, refresh the map |
| More than 4 seats | Refused, even if the browser allowed it |
| Passenger already has an active hold (C-30) | Offer to continue it or release it |
| An admin account tries to hold seats | Refuse (C-32) |
| Sales closed meanwhile (C-27) | Explain and return to search |

### UC-04: Enter details and pay

| | |
|---|---|
| **Actor** | Passenger; SSLCommerz sandbox |
| **Preconditions** | The passenger has an active hold |
| **Expected outcome** | The booking is confirmed only if payment is verified. A verified payment that cannot give a ticket has a refund due |

**Main flow**
1. The passenger enters a name and age for each traveller, and one contact phone for the booking (C-24). Age does not change the fare (C-34).
2. The system shows a review page with the server-calculated total and the cancellation terms. If departure is less than 24 hours away, it says the booking cannot be cancelled online (C-23).
3. The passenger chooses to pay and goes to the SSLCommerz sandbox.
4. The passenger pays, and returns to our site.
5. Our server verifies the payment directly with SSLCommerz, including amount and currency.
6. The booking is confirmed and the ticket is available.

Returning to our site is **not** proof of payment. The page shows "processing" until step 5 succeeds.

```mermaid
sequenceDiagram
    actor P as Passenger
    participant W as Website
    participant S as Our server
    participant G as SSLCommerz sandbox
    P->>W: Confirm and pay
    W->>S: Start payment
    S->>S: Check hold, calculate total
    S->>G: Create payment session
    G-->>S: Payment page address
    S-->>W: Send passenger to payment page
    P->>G: Pay
    par Notification
        G->>S: Payment notification
    and Passenger returns
        G->>W: Return to our site
        W->>S: What is the status?
    end
    S->>G: Is this payment genuine?
    G-->>S: Status, amount, currency
    S->>S: Confirm once only
    S-->>W: Confirmed
    W-->>P: Show ticket
```

**What happens to each payment**

```mermaid
flowchart TD
    A["Payment result received"] --> B{"Already processed?"}
    B -- "Yes" --> C["Do nothing more"]
    B -- "No" --> D{"Genuine, correct amount and currency?"}
    D -- "Payment failed" --> E["Passenger may retry while hold lasts"]
    D -- "Mismatch or suspicious" --> F["Do not confirm, show to admin"]
    D -- "Yes" --> G{"Hold still active?"}
    G -- "Yes" --> H["Confirm booking"]
    G -- "No" --> R{"Before sales close?"}
    R -- "No" --> J
    R -- "Yes" --> I{"All seats still free?"}
    I -- "Yes" --> H
    I -- "No" --> J["Do not confirm, full refund due"]
    J --> K["Admin approves refund"]
```

**Alternative flows**
- Payment fails or the passenger backs out: they may retry until the hold ends.
- The passenger closes the browser after paying: the notification still confirms the booking.

**Failure scenarios**

| Situation | System response |
|---|---|
| Invalid passenger details | Explain each error and keep the other entries |
| Hold expires before payment starts | Explain and return to search |
| SSLCommerz unavailable | Explain and allow retry; the hold is not extended (C-29) |
| Same notification arrives twice | Second one has no effect |
| Notification never arrives | Reconciliation checks with SSLCommerz, if lookup proves possible *(unverified)*; otherwise an admin checks (FR-019) |
| SSLCommerz does not answer during verification | Show "checking your payment" and keep asking. If the hold ends first, the payment is late |
| No definite answer after 24 hours | Show to admin for review (R-20) |
| Passenger clicks pay twice, or in two tabs | Both lead to the same payment page |
| Passenger tries to pay again while a payment is in review | Refuse and explain (R-22) |
| Passenger releases seats as the payment is verified | Whichever is recorded first applies: confirmed, or refund due (R-16) |
| Wrong amount or currency | Do not confirm; show to admin |
| SSLCommerz marks payment high risk | Do not confirm automatically; show to admin (R-11) |
| Payment succeeds after the hold ended | Before sales close, confirm if all seats are free; otherwise a full refund is due (C-31) |
| Passenger pays twice for one booking | Keep one payment; a full refund is due for the other (R-12) |
| Trip is cancelled during payment | Do not confirm; a full refund is due if the payment succeeds (R-12) |
| Sales close while the passenger holds seats | The passenger may finish before the hold ends (C-33) |
| Late payment arrives after sales close | Do not confirm, even if the seats are free; a full refund is due (C-33) |

### UC-05: View a ticket

| | |
|---|---|
| **Actor** | Passenger |
| **Preconditions** | Logged in; has at least one booking |
| **Expected outcome** | The passenger sees an accurate ticket carrying the demo notice |

**Main flow**
1. The passenger opens their booking history and selects a confirmed booking.
2. The ticket shows reference, train, date, stations and times, coach and seats, passengers, fare, and the demo notice.
3. The passenger may print it (R-06).

**Alternative flows**
- Payment is still processing: show its status, not a ticket.
- The booking is cancelled or expired: show its status; any ticket is marked invalid.

**Failure scenarios**

| Situation | System response |
|---|---|
| Booking belongs to someone else | Respond as if it does not exist |
| No bookings yet | Offer a link to search |

### UC-06: Cancel a booking

| | |
|---|---|
| **Actor** | Passenger |
| **Preconditions** | Logged in; owns a confirmed booking; at least 24 hours remain before departure from the boarding station (C-23) |
| **Expected outcome** | The whole booking is cancelled, its seats are free, its ticket is invalid, and a full refund is due |

```mermaid
flowchart TD
    A["Open confirmed booking"] --> B["Choose cancel"]
    B --> C{"At least 24 hours before departure?"}
    C -- "No" --> D["Explain why, booking unchanged"]
    C -- "Yes" --> E["Show full refund amount"]
    E --> F{"Passenger confirms?"}
    F -- "No" --> G["Booking unchanged"]
    F -- "Yes" --> H["Cancel booking, release seats, invalidate ticket"]
    H --> I["Full refund due"]
    I --> J["Admin approves refund"]
    J --> K{"Sandbox refund available?"}
    K -- "Yes" --> L["Refund through sandbox"]
    K -- "No" --> N["Record as simulated"]
    L --> O{"Succeeded?"}
    O -- "Yes" --> Q["Refund complete"]
    O -- "No" --> M["Show to admin, booking stays cancelled"]
    N --> Q
```

**Main flow**
1. The passenger opens a booking and chooses to cancel.
2. The system checks that at least 24 hours remain before departure from the boarding station, and shows the full refund amount (C-23).
3. The passenger confirms.
4. The system cancels the booking, releases the seats, and invalidates the ticket together.
5. A full refund becomes due. An admin approves it, and the passenger can follow its progress (C-28).

**Alternative flow**
- The passenger changes their mind: nothing changes.

**Failure scenarios**

| Situation | System response |
|---|---|
| Less than 24 hours before departure | Explain that online cancellation has closed (C-23) |
| Already cancelled | Show current status; no second refund |
| Cutoff passes before confirmation | Check again at confirmation and refuse |
| Refund fails | Booking stays cancelled; show to admin |
| Passenger wants to cancel one seat | Explain that only whole bookings can be cancelled (C-13) |

---

## 2. Administrator journey

```mermaid
flowchart TD
    A["Admin logs in"] --> B["Dashboard"]
    B --> C["Set up railway data"]
    B --> D["Manage trips"]
    B --> E["Monitor bookings and payments"]
    B --> F["Manage users"]
    C --> C1["Stations"]
    C1 --> C2["Routes: ordered stops"]
    C2 --> C3["Trains, coaches, seat layouts"]
    C3 --> C4["Schedules: times and running days"]
    C4 --> C5["Fares"]
    C5 --> D
    D --> D1["Open dated trips for sale"]
    D --> D2["Cancel a trip"]
    E --> E1["Resolve payments needing attention"]
```

### UC-07: Admin login and dashboard

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | An admin account exists (A-06) |
| **Expected outcome** | The admin reaches the dashboard; nobody else can |

**Main flow**
1. The admin logs in.
2. The system checks the role on the server and opens the dashboard.
3. The dashboard shows upcoming trips, bookings, and payments needing attention.

**Alternative flow**
- The session has expired: log in again.

**Failure scenarios**

| Situation | System response |
|---|---|
| A passenger opens an admin page or calls an admin function | Refuse |
| Admin's account is deactivated while logged in | Refuse further actions |

### UC-08: Set up railway data

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | Logged in as admin |
| **Expected outcome** | A train is fully defined and ready to be opened for sale |

**Main flow**
1. Add stations.
2. Create a route as an ordered list of stations.
3. Create a train with coaches, each with a class and seat layout.
4. Create a schedule: stop times, running days, and validity dates.
5. Set fares for each class and origin–destination pair (R-05).

**Alternative flows**
- Edit existing data: changes affect only future trips (R-08).
- Retire an item: it is deactivated rather than deleted, so past bookings stay readable.

**Failure scenarios**

| Situation | System response |
|---|---|
| Duplicate station code or train number | Reject |
| Route with fewer than two stops, or a repeated station | Reject |
| Stop times not in order | Reject; crossing midnight is allowed |
| Duplicate seat label in a coach | Reject |
| Missing, zero, or negative fare | Reject |
| Deactivating something future trips use | Refuse, and list those trips |
| Two admins edit the same item | The second is told it has changed |

### UC-09: Open trips for sale

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | The train has a route, coaches, a schedule, and fares |
| **Expected outcome** | Passengers can find and book the trip |

**Main flow**
1. The admin selects a schedule and a date range.
2. The system previews the dates the train runs.
3. The admin confirms.
4. The system creates one trip per date and opens it for sale.

**Alternative flow**
- Some dates already have a trip: skip them and report which.

**Failure scenarios**

| Situation | System response |
|---|---|
| Missing fares, coaches, or stop times | Refuse, and list what is missing |
| Dates in the past or outside the schedule's validity | Refuse |
| Same trip submitted twice | Only one is created |

### UC-10: Cancel a trip

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | The trip has not departed |
| **Expected outcome** | Sales stop and every booking is cancelled with a full refund due (C-25) |

**Main flow**
1. The admin selects a trip; the system shows how many bookings are affected.
2. The admin confirms with a reason.
3. Sales and new holds stop at once.
4. The system cancels every booking on the trip, one at a time, and a full refund becomes due, whatever time remains (C-25). The admin sees the progress.
5. An admin approves each refund (C-28).
6. Affected passengers see the change in their booking history. Whether they are also emailed is unresolved (U-08).

**Alternative flow**
- The trip has no bookings: it simply closes.
- The admin cancels it again: nothing is repeated; progress is shown.

**Failure scenarios**

| Situation | System response |
|---|---|
| A payment is in progress | Do not confirm it; a full refund is due if it succeeds (R-12) |
| Some refunds fail | Trip stays cancelled; failures are shown to admin |
| Server restarts partway | The work continues from the bookings that remain |
| One booking cannot be cancelled | The others continue; it is shown to admin and retried |
| A passenger cancels at the same moment | The booking is cancelled once, with one refund |

### UC-11: Monitor bookings and payments

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | Logged in as admin |
| **Expected outcome** | Every booking is visible, and known payment problems are shown |

**Main flow**
1. The admin searches bookings by reference, passenger, trip, or status.
2. The admin opens one to see its passengers, seats, payments, and history.
3. The admin reviews payments needing attention and asks the system to re-check one with SSLCommerz.
4. The admin approves each refund that is due. It goes through the SSLCommerz sandbox if that works, otherwise it is recorded as simulated (C-28). The admin cannot change the amount or decline it (R-14).

**Alternative flow**
- Re-check finds a successful payment: it follows the same rules as UC-04.

**Failure scenarios**

| Situation | System response |
|---|---|
| SSLCommerz unavailable | Leave unchanged; allow retry |
| Admin tries to mark a payment as paid by hand | Not possible; only verification confirms a payment |
| A refund is submitted twice | Only one is made |

### UC-12: Manage users

| | |
|---|---|
| **Actor** | Admin |
| **Preconditions** | Logged in as admin |
| **Expected outcome** | The admin can find accounts and control access |

**Main flow**
1. The admin searches for a user and views their account and bookings.
2. The admin deactivates or reactivates the account.

**Alternative flow**
- The user has upcoming bookings: warn the admin first. The bookings stay valid (R-15).

**Failure scenarios**

| Situation | System response |
|---|---|
| Admin tries to deactivate their own account | Refuse |
| Admin tries to view a password | Not possible; passwords are never readable |
