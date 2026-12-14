# Assumptions and Open Questions

**Project:** Railway Express Tickets
**Status:** Gate A approved (2026-12-10); Gate B in review
**Last updated:** 2026-12-10

This is the single register of what is decided and what is not. Other documents cite its IDs.

| Prefix | Class | Meaning |
|---|---|---|
| **C** | Confirmed | Decided by the project owner |
| **A** | Assumed | Our working belief; not confirmed, and may be wrong |
| **R** | Recommended | Our proposal; takes effect only if approved |
| **U** | Unresolved | Needs a decision from the owner |

When an item is decided, it moves to the Confirmed section with a new C number, and its old ID is listed as closed in section 5. IDs are never reused.

---

## 1. Confirmed

### Product

| ID | Decision |
|---|---|
| C-01 | The product is a demo / portfolio project with a realistic booking workflow. It must not claim to issue official railway tickets. |
| C-02 | The country is Bangladesh. Bangladesh Railway is the reference for routes and terminology. There is no authorized integration. |
| C-03 | Admins enter and manage stations, trains, routes, schedules, coaches, seat layouts, and fares. |
| C-04 | Payments use the SSLCommerz sandbox. The MVP has no live transactions. |
| C-05 | There is no fixed deadline. Visual direction is proposed separately, before frontend UI work. |

### Booking rules

| ID | Decision |
|---|---|
| C-06 | Passengers choose seats from a visual seat map. |
| C-07 | There is no waitlist and no standing tickets. |
| C-08 | A temporary seat reservation ("hold") lasts 10 minutes. |
| C-09 | A booking has at most 4 seats. |
| C-10 | Passenger information is name, age, and phone. C-24 says how each is collected. |
| C-11 | Login is required to book, but not to search. |
| C-12 | The roles are Passenger and Admin. Support staff may be considered later. |
| C-13 | Cancellation initially applies to the whole booking. |
| C-14 | Refund percentages and cutoffs must not be invented. C-23 is the only approved policy; any change needs approval. |

### Technical

| ID | Decision |
|---|---|
| C-15 | Frontend: Next.js, TypeScript, Tailwind CSS, shadcn/ui. Backend: Node.js, Express, JavaScript ES Modules, REST. Database: MongoDB with Mongoose. |
| C-16 | The database is hosted on MongoDB Atlas and must support transactions and reliable concurrent reservations. |
| C-17 | A Trips collection represents one train journey on one date. |
| C-18 | Physical seat configurations are stored within coaches. There is no separate Seats collection unless the Gate B analysis gives a strong reason. |
| C-19 | Seat reservations are tracked per trip and journey segment. |
| C-20 | Booking and payment have separate state machines. |
| C-21 | OpenAPI is the API contract. Frontend types are generated from it where practical. |
| C-22 | The design must cover double-booking prevention, payment idempotency, reservation expiration, and payment reconciliation. |

### Added during Gate A review

| ID | Decision | Replaces |
|---|---|---|
| C-23 | **Cancellation:** a passenger may cancel for a full refund until 24 hours before departure. After that there is no online cancellation. Time is measured from departure at the passenger's boarding station. | U-01 |
| C-24 | **Passenger contact:** name and age are collected per passenger, and one contact phone per booking. | U-02 |
| C-25 | **Trip cancelled by admin:** its bookings are cancelled and refunded in full, whatever time remains. | U-03 |
| C-26 | **Booking window:** passengers can book up to 10 days ahead. The limit is a setting. | U-04 |
| C-27 | **Sales closing:** sales close 30 minutes before departure from the passenger's boarding station. | U-05 |
| C-28 | **Refund handling:** an admin approves each refund. The SSLCommerz sandbox refund is used if it works; otherwise the refund is recorded as simulated. | U-06 |
| C-29 | **Hold timing:** the 10 minutes start when the passenger confirms seats, cover passenger details and payment, and are never extended. | R-02 |
| C-30 | **Hold limit:** one active hold per account. | R-03 |
| C-31 | **Late payment:** if payment is verified after the hold expired, the same seats are re-claimed when all are free. Otherwise the booking is not confirmed and a full refund is due. Applies only before sales close; see C-33. | R-04 |
| C-32 | **Separate accounts:** an admin account cannot book as a passenger. Anyone who needs both uses two accounts. | R-10 |
| C-33 | **Sales-closing boundary:** once sales close, no new holds start, but existing ones may finish. A late payment received after sales close is always refunded in full, even if the seats are free. | R-13 |
| C-34 | **No child fare in the MVP:** each passenger's age is stored, but the fare is the same at any age. | U-07 |

Two consequences to be aware of:

- A ticket bought less than 24 hours before departure can never be cancelled online (C-23, C-27). Passengers are told this before paying.
- Every refund waits for an admin, including those for late payments and cancelled trips (C-28). None is automatic.

---

## 2. Assumed

| ID | Assumption | If it is wrong |
|---|---|---|
| A-01 | All prices are in Bangladeshi taka (BDT). | The fare model needs a currency field |
| A-02 | All times are shown in Asia/Dhaka time. | Time handling changes |
| A-03 | Bookings are one-way. A return journey is two bookings. | Search, hold, and payment flows grow |
| A-04 | A booking covers one trip, one origin–destination pair, and one travel class. Its seats may be in different coaches. | Fare and hold logic change |
| A-05 | Passengers register with email and password. | Sign-in design changes |
| A-06 | Admin accounts are created by a controlled setup step. Nobody can register as an admin. | An invitation flow is needed |
| A-07 | Visitors can view the seat map without logging in. Login is requested when they reserve seats. | The login prompt moves earlier |
| A-08 | There are no discounts of any kind (C-34 confirms this for age). Every seat in a class costs the same for the same journey. | The fare model changes |
| A-09 | Trains may run past midnight, so a trip's date is its departure date from its first station. | Overnight search results would be wrong |
| A-10 | SSLCommerz must reach our server over a public address to deliver payment notifications, so local development needs a tunnel. *Not verified; see section 6.* | Development setup is simpler |
| A-11 | Travel classes are a fixed list in configuration. C-03 does not list classes as admin-managed. | A classes screen and collection are needed |
| A-12 | One copy of the API runs, sized for Atlas's free tier. | Capacity needs review |
| A-13 | A passenger may make several bookings on the same trip, one after another. C-09 and C-30 limit each booking and hold, not the total. | A per-trip limit is needed |

---

## 3. Recommended

**None of these is confirmed.** The Gate B design relies on R-05, R-08, R-11, R-12, R-14, and R-16 to R-23. The proposed ADRs in `decisions/` also await approval.

| ID | Recommendation | Why | Alternative |
|---|---|---|---|
| R-01 | Show a permanent "Demo: not a valid railway ticket" notice on the site and on every ticket. Do not use the Bangladesh Railway logo. | Supports C-01 and prevents confusion | A notice on tickets only |
| R-05 | Set one explicit fare per route, class, and origin–destination pair. | Transparent and easy for admins to check | Calculate from distance |
| R-06 | Treat an on-screen, printable ticket as the MVP ticket. | Meets the need without extra libraries | PDF and QR code |
| R-07 | Keep an audit record of admin changes to fares, trips, and bookings. | Makes disputes and mistakes traceable | No audit record |
| R-08 | Changes to a route, coach, or fare affect only future trips. Existing trips keep what was sold. | Otherwise an edit could invalidate sold seats | Apply changes immediately |
| R-09 | Ask demo users not to enter other people's real details. | Names and phone numbers are personal data | Accept only sample data |
| R-11 | Do not confirm a payment that SSLCommerz marks high risk; show it to an admin. | Follows the gateway's advice | Confirm it anyway |
| R-12 | Refund in full any payment that cannot lead to a ticket and that C-31 does not cover: a second payment for one booking, or a payment for a trip cancelled meanwhile. | The passenger received nothing for it | Decide case by case |
| R-14 | Admin approval releases a refund but cannot change its amount or decline it. | The approved policy sets the amount | Let admins adjust or decline |
| R-15 | Deactivating a passenger's account leaves their existing bookings valid. | Blocking access should not silently cancel travel | Cancel their bookings |
| R-16 | If a passenger *releases* a hold and its payment then succeeds, refund it. C-31 covers only holds that ran out. | They chose to give the seats up | Re-claim as in C-31 |
| R-17 | A payment "arrives" when our server verifies it. | Our own clock is the only one we control | Use SSLCommerz's payment time |
| R-18 | For a payment in review, an admin may re-check it or reject it with a full refund, but never confirm it by hand. | Keeps FR-015 absolute | Let admins confirm by hand |
| R-19 | An open trip cannot be edited. Mistakes are fixed by cancelling it; one that never had a booking can be deleted and reopened. | Editing could corrupt sold seats | Allow limited edits, such as fares |
| R-20 | Check unresolved payments every 5 minutes once they are 10 minutes old. After 24 hours without a definite answer, move them to review rather than calling them failed. | Settles lost notifications promptly, without claiming to know what we do not | Other timings |
| R-21 | Run a daily consistency check that reports disagreeing records to an admin. It changes nothing. | Catches what other safeguards miss | Rely on the other safeguards |
| R-22 | Do not allow a new payment attempt while one is in review. | The passenger may already have paid | Allow it and refund duplicates |
| R-23 | Anonymize passenger details after a set period, keeping the business record. Suggested periods are in `DATABASE-DESIGN.md` section 8.1. | Avoids holding personal data without a reason | Keep everything, or erase demo data regularly |

---

## 4. Unresolved

**None of these blocks Gate B.** They remain open, and no answer is assumed beyond what is stated.

| ID | Question | Our recommendation | Blocks Gate B? | Needed by |
|---|---|---|---|---|
| U-08 | Does the MVP send email? Password reset and email verification depend on it. | No email in the MVP; defer both | **No.** It adds a feature without changing booking data. Without email, passengers learn of a cancelled trip (C-25) only from their booking history. | Gate C |
| U-09 | Where will it be hosted? | Decide after the architecture | **No.** Gate B does not depend on the host. Login cookies and payment callbacks do. | Gate C |
| U-10 | Who supplies demo data? An empty portfolio site demonstrates nothing. | A small, clearly labelled sample set, loaded only on request | **No.** It affects content, not structure. | Gate D |
| U-11 | English, Bangla, or both? | English first | **No.** Bangla could need a second name field for stations, which is easy to add. | Before UI work |
| U-13 | How long are passenger names and phone numbers kept? | R-23: 7 days for unpaid bookings, 90 days after travel for others. Not approved | **No.** It adds one field and a clean-up job. | Gate C |
| U-12 | What is the visual direction? | Separate proposal (C-05) | **No.** It affects only the interface. | Before UI work |

---

## 5. Closed items

| Old ID | Subject | Now |
|---|---|---|
| U-01 | Cancellation cutoff and refund | C-23 |
| U-02 | Phone per passenger or per booking | C-24 |
| U-03 | Bookings on a cancelled trip | C-25 |
| U-04 | Booking window | C-26 |
| U-05 | Sales closing time | C-27 |
| U-06 | How refunds are carried out | C-28 |
| R-02 | Hold timing | C-29 |
| R-03 | One active hold per account | C-30 |
| R-04 | Late payment | C-31 |
| R-10 | Separate admin and passenger accounts | C-32 |
| R-13 | Late payment after sales close | C-33 |
| U-07 | Child fare | C-34 |

**Alternatives not chosen for U-01:** deductions modelled on Bangladesh Railway, because published figures conflict ([rail.cc](https://rail.cc/bangladesh/xbd), [digibanglatech](https://digibanglatech.news/171123)); and a full refund until departure, as unrealistic.

---

## 6. Facts still to verify

| Topic | What we know | Still to check | Needed by |
|---|---|---|---|
| SSLCommerz payment confirmation | After a notification, the merchant calls the Order Validation API and checks status, amount, and currency ([validation docs](https://sandbox-gw.sslcommerz.com/doc/v4/order-validation.html), [developer portal](https://developer.sslcommerz.com/)) | **Unverified:** lookup by our transaction ID, how the browser is returned, and status values. The documentation was unreachable from our machine twice on 2026-12-10. ADR-006 lists what depends on this | Before the payment phase |
| SSLCommerz risky payments | The portal advises holding a payment marked high risk while the customer is verified | Whether the sandbox can produce one | Payment phase |
| SSLCommerz refunds | Third-party tools show a refund call exists; one article says it needs a registered server IP | **Unverified:** whether it works in the sandbox, and whether refund status can be checked. C-28 provides a fallback | Payment phase |
| Seat-allocation design | A prototype on a local MongoDB passed (`DATABASE-DESIGN.md` section 5.9) | Repeat with the real code, Mongoose, and Atlas | First booking task |
| SSLCommerz sandbox account | Nobody has confirmed one exists | Owner to register for sandbox credentials | Payment phase |
| Bangladesh Railway ID rule | Intercity booking has needed ID verification since March 2023 ([Dhaka Tribune](https://www.dhakatribune.com/bangladesh/304972/nid-mandatory-for-intercity-rail-travel-from-march)) | Nothing: the demo deliberately omits this (C-10) | – |
| Bangladesh Railway booking window and class names | Not confirmed by our search | Official portal | Data entry |
