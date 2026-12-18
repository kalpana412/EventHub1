# EventHub — Complete Functional Test Scenarios

Generated: 2026-12-16
Scope: Entire application (Auth, Browse/Filter, Event Detail & Booking, Booking Management, Refund, Admin Events, Admin Bookings, Sandbox Limits, Security)
Sources: `eventhub-domain` skill (business-rules, user-flows, api-reference), `frontend/app/**`, `frontend/components/**`, `frontend/lib/**`, `backend/src/services|validators|repositories|routes|middleware/**`

Numbering: TC-001–099 Happy Path · TC-100–199 Business Rules · TC-200–299 Security · TC-300–399 Negative · TC-400–499 Edge Cases · TC-500–599 UI State

Test accounts: `rahulshetty1@gmail.com` / `Magiclife1!` (User A) · `rahulshetty1@yahoo.com` / `Magiclife1!` (User B)

---

## ⚠ Code vs. Documentation Discrepancies (found while reading code)

These are flagged so scenarios assert **actual intended behaviour** and the gaps get triaged. Scenarios that exercise them are marked **[DISCREPANCY]** or **[SUSPECTED BUG]**.

| # | Documented | Actual code | Scenario |
|---|---|---|---|
| D1 | Duplicate register → 409 "Email already registered" | `ValidationError` → **400** | TC-302 |
| D2 | Invalid login → 401 "Invalid credentials" | **400** "Invalid email or password" | TC-303 |
| D3 | Static event `availableSeats` is fixed | Per-user computed for **all** events (static included): `availableSeats − user's booked qty` | TC-104 |
| D4 | Bookings page shows sandbox warning banner | No banner exists on `/bookings` | TC-507 |
| D5 | Events page shows 9 (rules) / 12 (flows) per page | Code uses `limit: 12` | TC-506 |
| D6 | Cross-user access → 403 | GET by id/ref → 403; **DELETE** by id → **404** (query scoped to owner) | TC-201, TC-203 |
| D7 | Cities: Bangalore/Mumbai/Hyderabad/Delhi/Chennai | Filter dropdown also has **Pune**; event form City is free text; API accepts any string for city/category | TC-411 |
| D8 | Register password min 6 | UI enforces strong password (8+, upper, digit, special); API only min 6 | TC-310, TC-311 |
| S1 | — | FIFO booking prune runs **before** event-exists and seat checks → a failed booking still deletes the oldest booking | TC-113 |
| S2 | — | Same-event FIFO fallback calls `decrementSeats` → **permanently** lowers a static event's DB seats for **all** users | TC-114 |
| S3 | — | PUT event changing `totalSeats` does not touch `availableSeats` → available can exceed total | TC-416 |
| S4 | — | API phone check counts characters, not digits (`"+1 (2) 3-4 5"` passes) | TC-317 |
| S5 | — | Non-numeric booking id / negative page → Prisma error → 500 | TC-418, TC-419 |
| S6 | — | Emoji-leading title → `title[0]` is a lone UTF-16 surrogate in booking ref | TC-406 |

---

## Happy Path

### TC-001: Register a new account
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Email `qa+<timestamp>@test.com` not registered
**Steps**:
1. Navigate to `/register`
2. Enter unique email, password `Strong1!pass`, confirm password `Strong1!pass`
3. Click `register-btn`
**Expected Results**: Redirected to `/`; `eventhub_token` saved in localStorage; navbar `user-email-display` shows the email; API returns 201 `{ success, token, user: { id, email } }`
**Business Rule**: Flow 1 — Registration issues JWT and redirects home
**Suggested Layer**: E2E

### TC-002: Login with valid credentials
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Test account exists
**Steps**:
1. Navigate to `/login`
2. Enter `rahulshetty1@gmail.com` / `Magiclife1!`
3. Submit
**Expected Results**: Redirected to `/`; token stored; navbar shows user email; `GET /api/auth/me` returns `{ user: { userId, email } }`
**Business Rule**: Flow 1 — Login issues JWT (7-day expiry)
**Suggested Layer**: E2E

### TC-003: Logout
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Click `logout-btn`
**Expected Results**: Redirected to `/login`; `eventhub_token` removed from localStorage; navigating to `/events` redirects back to `/login`
**Business Rule**: Auth — `logout()` clears token
**Suggested Layer**: E2E

### TC-004: Browse events list
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Logged in; seed run (10 static events)
**Steps**:
1. Click `nav-events`
**Expected Results**: "Upcoming Events" heading; `event-card` elements visible including all 10 static events (marked "Featured"); each card shows title, category, city, price, seats indicator and `book-now-btn`
**Business Rule**: Flow 2; static events shared across all users
**Suggested Layer**: E2E

### TC-005: Search events by keyword
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Go to `/events`
2. Type `Marathon` in "Search events, venues…"
**Expected Results**: After 300 ms debounce URL gets `?search=Marathon`; only "Marathon Chennai" shown. Repeat with a venue string and a description word — both match (search covers title, description, venue)
**Business Rule**: Flow 2 — search across title, description, venue
**Suggested Layer**: API (matching logic) + E2E (one smoke)

### TC-006: Filter events by category
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Go to `/events`
2. Select "Workshop" in category dropdown
**Expected Results**: URL contains `category=Workshop`; only Workshop events shown ("Digital Marketing Workshop", "Photography Workshop" + any own Workshop events)
**Business Rule**: Flow 2 — category filter
**Suggested Layer**: API + E2E smoke

### TC-007: Filter events by city
**Category**: Happy Path
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Go to `/events`
2. Select "Bangalore" in city dropdown
**Expected Results**: URL contains `city=Bangalore`; only Bangalore events (e.g. "Tech Conference Bangalore", "Food Festival Bangalore")
**Business Rule**: Flow 2 — city filter
**Suggested Layer**: API + E2E smoke

### TC-008: Combine search + category + city filters
**Category**: Happy Path
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. Set search `Festival`, category `Festival`, city `Delhi`
**Expected Results**: Only "Holi Festival Delhi"; all three params in URL; reloading page restores filter controls from URL
**Business Rule**: Flow 2 — filters combine with AND
**Suggested Layer**: API

### TC-009: View event detail page
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. On `/events` click `book-now-btn` of any event
**Expected Results**: Navigates to `/events/:id`; breadcrumb "Events / <title>"; shows category badge, date, time, venue, city, "Available X / Y seats", price per ticket, description (if any), booking form with quantity 1
**Business Rule**: Flow 3 step 1–2
**Suggested Layer**: E2E

### TC-010: Book a static event (single ticket)
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Logged in; bookings cleared
**Steps**:
1. Open "Tech Conference Bangalore"
2. Fill Full Name, `customer-email`, Phone (10 digits)
3. Click `#confirm-booking`
**Expected Results**: "Booking Confirmed! 🎉" card; `.booking-ref` starts with `T-`; Customer, Tickets = 1, Total = $1,499; "View My Bookings" and "Browse More Events" links
**Business Rule**: Flow 3; booking ref format; totalPrice = price × qty
**Suggested Layer**: E2E

### TC-011: Book multiple tickets with +/- controls
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Logged in; event with ≥ 10 available seats
**Steps**:
1. Open event detail
2. Click "+" 2 times (`#ticket-count` = 3), fill form, confirm
**Expected Results**: Price summary updates live to "$P × 3 tickets"; confirmation shows Tickets = 3, Total = 3 × price
**Business Rule**: Price calculation; quantity 1–10
**Suggested Layer**: E2E

### TC-012: Book a user-created event
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Logged in; user created event "Zeta Fest" with 50 seats
**Steps**:
1. Open "Zeta Fest" detail, book 2 tickets
**Expected Results**: Ref starts with `Z-`; returning to detail shows "48 / 50 seats"
**Business Rule**: Booking ref first letter; seat count reduces on booking
**Suggested Layer**: E2E

### TC-013: View My Bookings list
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has ≥ 1 booking
**Steps**:
1. Click `nav-bookings`
**Expected Results**: "My Bookings" heading; `booking-card` per booking, newest first; each shows ref, event title, city, quantity, total, "View Details" link and `cancel-booking-btn`
**Business Rule**: Flow 4 step 1–2
**Suggested Layer**: E2E

### TC-014: View booking detail page
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has a booking
**Steps**:
1. On `/bookings` click "View Details"
**Expected Results**: `/bookings/:id`; breadcrumb "My Bookings / <ref>"; ref badge + "confirmed" status; Event Details (title, category, date, venue, city), Customer Details, Payment Summary (tickets, price/ticket, Total Paid), Refund section, Booking Information (Booked on, Booking ID #id); "Cancel Booking" button
**Business Rule**: Flow 4 step 3–4
**Suggested Layer**: E2E

### TC-015: Cancel booking from detail page
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has a booking with quantity N
**Steps**:
1. Open booking detail
2. Click "Cancel Booking" → dialog "Cancel this booking?" mentioning "release N seat(s)"
3. Click "Yes, cancel it"
**Expected Results**: Toast "Booking cancelled successfully"; redirect to `/bookings`; booking no longer listed; `GET /api/bookings/:id` → 404
**Business Rule**: Flow 4 step 6
**Suggested Layer**: E2E

### TC-016: Cancel booking from bookings list card
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has ≥ 2 bookings
**Steps**:
1. On `/bookings` click `cancel-booking-btn` on one card, confirm
**Expected Results**: Toast "Booking cancelled successfully"; only that card disappears; other bookings remain
**Business Rule**: Flow 4 — cancel individual booking
**Suggested Layer**: E2E

### TC-017: Clear all bookings
**Category**: Happy Path
**Priority**: P0
**Preconditions**: User has ≥ 2 bookings
**Steps**:
1. On `/bookings` click "Clear all bookings"
2. Accept the native confirm "Clear all your bookings? This cannot be undone."
**Expected Results**: Button shows "Clearing…" then list is replaced by "No bookings yet" empty state; API returns `"N booking(s) cleared"`
**Business Rule**: Rule 4 — "Clear All Bookings" removes all in one go
**Suggested Layer**: E2E

### TC-018: Check refund eligibility — single ticket
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Booking with quantity = 1
**Steps**:
1. Open booking detail
2. Click `check-refund-btn`
**Expected Results**: `refund-spinner` "Checking your refund eligibility…" visible; then `refund-result` "Eligible for refund. Single-ticket bookings qualify for a full refund." (green)
**Business Rule**: Rule 8 — qty 1 eligible
**Suggested Layer**: E2E (Component for logic)

### TC-019: Create event via Admin UI
**Category**: Happy Path
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. Navigate to `/admin/events` (Admin dropdown → Events)
2. Fill `event-title-input`, Category, City, Venue, future Date & Time, Price, Total Seats
3. Click `add-event-btn`
**Expected Results**: Toast "Event created!"; form resets; new row in `event-table-row` table with Edit/Delete; event appears on `/events` without "Featured" badge
**Business Rule**: Flow 5 steps 1–4
**Suggested Layer**: E2E

### TC-020: Edit own event via Admin UI
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has a created event
**Steps**:
1. On `/admin/events` click `edit-event-btn`
2. Verify heading "✏️ Edit Event" and form pre-filled (date in local time)
3. Change title and price, submit
**Expected Results**: Toast "Event updated!"; table row and `/events/:id` show new values; form returns to "+ New Event"
**Business Rule**: Flow 5 step 5
**Suggested Layer**: E2E

### TC-021: Delete own event via Admin UI
**Category**: Happy Path
**Priority**: P1
**Preconditions**: User has a created event
**Steps**:
1. Click `delete-event-btn` → dialog "Delete this event?" → "Delete event"
**Expected Results**: Row removed immediately (optimistic); toast "Event deleted"; `GET /api/events/:id` → 404
**Business Rule**: Flow 5 step 6
**Suggested Layer**: E2E

### TC-022: Admin Bookings — view and filter
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User has ≥ 1 booking
**Steps**:
1. Navigate to `/admin/bookings`
2. Click "View" on a row
3. Change status filter to "Confirmed"
**Expected Results**: Header "N total bookings"; table columns Ref/Customer/Event/Qty/Total/Status/Date/Actions; modal "Booking — <ref>" shows all fields; filter keeps confirmed rows
**Business Rule**: Admin bookings management
**Suggested Layer**: E2E

### TC-023: Admin Bookings — cancel a booking
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User has a booking
**Steps**:
1. On `/admin/bookings` click "Cancel" → "Yes, cancel it"
**Expected Results**: Toast "Booking cancelled"; row removed; total count decrements
**Business Rule**: Booking cancellation
**Suggested Layer**: E2E

### TC-024: Post-booking navigation links
**Category**: Happy Path
**Priority**: P2
**Preconditions**: Booking just confirmed
**Steps**:
1. Click "View My Bookings"; go back, book again, click "Browse More Events"
**Expected Results**: First → `/bookings` with new booking at top; second → `/events`
**Business Rule**: Flow 3 step 7
**Suggested Layer**: E2E

### TC-025: Get booking by reference (API)
**Category**: Happy Path
**Priority**: P2
**Preconditions**: User owns booking with ref `T-ABC123`
**Steps**:
1. `GET /api/bookings/ref/T-ABC123` with user token
**Expected Results**: 200 with booking incl. `event` object
**Business Rule**: API reference — lookup by ref
**Suggested Layer**: API

---

## Business Rules

### TC-100: Booking ref first letter matches event title
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. Book "Bollywood Night Mumbai", "IPL Cricket Finals", "Holi Festival Delhi"
**Expected Results**: Refs start with `B-`, `I-`, `H-` respectively; each matches `/^[A-Z0-9]-[A-Z0-9]{6}$/`
**Business Rule**: Rule 7 — `[FIRST_LETTER]-[6_RANDOM]`
**Suggested Layer**: API (+1 E2E)

### TC-101: Booking ref uppercases lowercase title letter
**Category**: Business Rule
**Priority**: P1
**Preconditions**: Create event titled `yoga retreat`
**Steps**:
1. Book it
**Expected Results**: Ref starts with `Y-` (not `y-`)
**Business Rule**: Rule 7 — first letter uppercase
**Suggested Layer**: Unit (`randomRef`) + API

### TC-102: Seat count reduces on booking (user event)
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Own event with 20 seats, no bookings
**Steps**:
1. Book 4 tickets
2. `GET /api/events/:id`, view detail page and `/admin/events` row
**Expected Results**: `availableSeats` = 16 everywhere ("16 / 20 seats", "16/20")
**Business Rule**: Rule 6 — `totalSeats − sum(user bookings)`
**Suggested Layer**: API + E2E

### TC-103: Seat count restores on cancellation
**Category**: Business Rule
**Priority**: P0
**Preconditions**: TC-102 state (16/20)
**Steps**:
1. Cancel the 4-ticket booking
**Expected Results**: `availableSeats` back to 20; also true after "Clear all bookings"
**Business Rule**: Rule 4 — cancellation immediately frees seats
**Suggested Layer**: API + E2E

### TC-104: Static event seats are per-user [DISCREPANCY D3]
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User A and User B have no bookings on "Photography Workshop" (50 seats)
**Steps**:
1. User A books 3 tickets
2. User A `GET /api/events/:id`; User B `GET /api/events/:id`
**Expected Results**: User A sees 47; User B still sees 50; DB `availableSeats` unchanged. Confirm with product whether docs ("fixed DB field") or code is correct
**Business Rule**: Rule 2 sandbox isolation + Rule 6
**Suggested Layer**: API

### TC-105: Same user can book same event multiple times
**Category**: Business Rule
**Priority**: P1
**Preconditions**: Own event 10 seats
**Steps**:
1. Book 3, then 2, then 5 tickets on the same event
**Expected Results**: All 3 succeed with distinct refs; available goes 7 → 5 → 0 (SOLD OUT)
**Business Rule**: Rule 6 — allows repeated booking for testing
**Suggested Layer**: API

### TC-106: totalPrice = price × quantity
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. Book 4 tickets of "Holi Festival Delhi" ($199) via API
2. Send `totalPrice: 1` in the request body
**Expected Results**: Response `totalPrice` = 796 (client value ignored); UI confirmation and detail "Total Paid" = $796
**Business Rule**: Rule 9
**Suggested Layer**: API

### TC-107: Booking status always "confirmed"
**Category**: Business Rule
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. `POST /api/bookings` with `status: "cancelled"`
**Expected Results**: Created booking has `status: "confirmed"`
**Business Rule**: Data model — status always "confirmed"
**Suggested Layer**: API

### TC-108: Max 6 user events — FIFO pruning
**Category**: Business Rule
**Priority**: P0
**Preconditions**: User has exactly 6 created events E1 (oldest)…E6
**Steps**:
1. Create E7
**Expected Results**: 201; user still has 6 dynamic events; E1 is gone (`GET /api/events/E1` → 404); E2–E7 present
**Business Rule**: Rule 3 — FIFO replacement at 6
**Suggested Layer**: API (+1 E2E)

### TC-109: Static events do not count toward the 6-event limit
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User has 5 created events
**Steps**:
1. Create a 6th event
**Expected Results**: No pruning (all 6 kept); 10 static events still present; `pagination.total` = 16
**Business Rule**: Rule 3
**Suggested Layer**: API

### TC-110: FIFO event prune cascades to its bookings
**Category**: Business Rule
**Priority**: P1
**Preconditions**: 6 own events; user has 2 bookings on oldest event E1
**Steps**:
1. Create E7
**Expected Results**: E1 deleted and its 2 bookings deleted (cascade); other bookings intact
**Business Rule**: Rule 3 + Booking.eventId cascade delete
**Suggested Layer**: API

### TC-111: Max 9 bookings — FIFO pruning
**Category**: Business Rule
**Priority**: P0
**Preconditions**: User has exactly 9 bookings B1 (oldest)…B9 across different events
**Steps**:
1. Create booking B10 on an event different from B1's
**Expected Results**: 201; user still has 9 bookings; B1 deleted; B10 present
**Business Rule**: Rule 4 — FIFO replacement at 9
**Suggested Layer**: API (+1 E2E)

### TC-112: Booking FIFO prefers oldest booking of a different event
**Category**: Business Rule
**Priority**: P1
**Preconditions**: 9 bookings; oldest (B1) is on event X, second oldest (B2) on event Y
**Steps**:
1. Create new booking on event X
**Expected Results**: B2 (event Y) is pruned, not B1; seats for X reflect B1 + new booking
**Business Rule**: Discovered — `findOldestUserBookingExcludingEvent`
**Suggested Layer**: API

### TC-113: Failed booking at limit should not prune [SUSPECTED BUG S1]
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User has 9 bookings
**Steps**:
1. `POST /api/bookings` with `eventId: 999999` (non-existent)
2. `POST /api/bookings` with quantity exceeding available seats on an own event
**Expected Results**: Expected: 404 / 400 and still 9 bookings. Actual code prunes before validation → count drops to 8 → **raise defect if reproduced**
**Business Rule**: Rule 4 (pruning only on a successful new booking)
**Suggested Layer**: API

### TC-114: Same-event FIFO fallback burns static seats globally [SUSPECTED BUG S2]
**Category**: Business Rule
**Priority**: P1
**Preconditions**: User A has 9 bookings, all on static event "Marathon Chennai"; note User B's view of its seats
**Steps**:
1. User A books Marathon Chennai again (qty 2)
2. User B `GET /api/events/:id`
**Expected Results**: Expected: User B's seats unaffected (isolation). Actual code calls `decrementSeats` on the shared static row → User B sees 2 fewer seats permanently → **raise defect**
**Business Rule**: Rule 2 sandbox isolation; static events immutable
**Suggested Layer**: API

### TC-115: Static events cannot be edited
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. `PUT /api/events/<static id>` with a valid full payload
**Expected Results**: 403 "Cannot modify a static event"; event unchanged
**Business Rule**: Static events are immutable
**Suggested Layer**: API

### TC-116: Static events cannot be deleted
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. `DELETE /api/events/<static id>`
**Expected Results**: 403 "Cannot delete a static event"; event still listed
**Business Rule**: Static events are immutable
**Suggested Layer**: API

### TC-117: Static events are read-only in Admin UI
**Category**: Business Rule
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Open `/admin/events`
**Expected Results**: Static rows show "Featured" badge and italic "Read-only" instead of Edit/Delete buttons
**Business Rule**: Static events immutable
**Suggested Layer**: E2E

### TC-118: Deleting an event cascades to its bookings
**Category**: Business Rule
**Priority**: P1
**Preconditions**: Own event with 2 bookings
**Steps**:
1. Delete event via Admin UI
2. Open `/bookings`
**Expected Results**: Both bookings gone; `GET /api/bookings/:id` → 404
**Business Rule**: Flow 5 step 6 — cascade delete
**Suggested Layer**: API

### TC-119: Refund ineligible for multi-ticket booking
**Category**: Business Rule
**Priority**: P0
**Preconditions**: Booking with quantity = 3
**Steps**:
1. Open booking detail, click `check-refund-btn`
**Expected Results**: After spinner: "Not eligible for refund. Group bookings (3 tickets) are non-refundable." (red)
**Business Rule**: Rule 8 — qty > 1 not eligible
**Suggested Layer**: Component (+1 E2E)

### TC-120: Refund boundary — quantity 2
**Category**: Business Rule
**Priority**: P1
**Preconditions**: Booking with quantity = 2
**Steps**:
1. Check refund eligibility
**Expected Results**: Not eligible; message shows "(2 tickets)"
**Business Rule**: Rule 8 boundary
**Suggested Layer**: Component

### TC-121: Refund check makes no API call
**Category**: Business Rule
**Priority**: P3
**Preconditions**: Booking detail open
**Steps**:
1. Monitor network, click `check-refund-btn`, wait for result
**Expected Results**: No network request issued; result appears after ~4 s
**Business Rule**: Rule 8 — client-side only
**Suggested Layer**: Component

### TC-122: Booking list ordered newest first
**Category**: Business Rule
**Priority**: P2
**Preconditions**: User creates bookings B1, B2, B3 in order
**Steps**:
1. `GET /api/bookings`; open `/bookings`
**Expected Results**: Order B3, B2, B1
**Business Rule**: Discovered — `orderBy createdAt desc`
**Suggested Layer**: API

### TC-123: Events list ordered static first, then newest
**Category**: Business Rule
**Priority**: P3
**Preconditions**: User has 2 own events
**Steps**:
1. `GET /api/events?limit=20`
**Expected Results**: 10 static events first, then own events newest first
**Business Rule**: Discovered — `orderBy [isStatic desc, createdAt desc]`
**Suggested Layer**: API

### TC-124: Updating event title does not change existing refs
**Category**: Business Rule
**Priority**: P3
**Preconditions**: Own event "Alpha Meetup" with booking `A-xxxxxx`
**Steps**:
1. Rename event to "Beta Meetup"; book again
**Expected Results**: Old booking keeps `A-` prefix; new booking gets `B-`; old booking detail shows new event title
**Business Rule**: Rule 7
**Suggested Layer**: API

### TC-125: JWT expires after 7 days
**Category**: Business Rule
**Priority**: P2
**Preconditions**: None
**Steps**:
1. Login, decode token
**Expected Results**: `exp − iat` = 604800 s; payload contains `userId`, `email`
**Business Rule**: Auth — 7-day expiry
**Suggested Layer**: Unit / API

### TC-126: Password stored hashed
**Category**: Business Rule
**Priority**: P2
**Preconditions**: Register a new user
**Steps**:
1. Inspect `User.password` in DB
**Expected Results**: bcrypt hash (`$2a$10$…`), never plaintext; not returned in any API response
**Business Rule**: Auth — bcryptjs
**Suggested Layer**: Unit / API

---

## Security

### TC-200: Cross-user booking detail shows "Access Denied"
**Category**: Security
**Priority**: P0
**Preconditions**: User A owns booking id X
**Steps**:
1. User A books, captures id X, logs out
2. User B logs in, navigates to `/bookings/X`
**Expected Results**: "Access Denied" / "You are not authorized to view this booking."; no booking data rendered; API returns 403
**Business Rule**: Flow 6; Rule 2
**Suggested Layer**: E2E + API

### TC-201: Cross-user booking lookup by reference
**Category**: Security
**Priority**: P0
**Preconditions**: User A owns ref R
**Steps**:
1. User B `GET /api/bookings/ref/R`
**Expected Results**: 403 "You do not own this booking"; no booking body
**Business Rule**: Rule 2 — cross-user → 403
**Suggested Layer**: API

### TC-202: Booking list isolation
**Category**: Security
**Priority**: P0
**Preconditions**: Users A and B each have bookings
**Steps**:
1. User B `GET /api/bookings`, `GET /api/bookings?eventId=<event A booked>`, open `/admin/bookings`
**Expected Results**: Only User B's bookings in every case
**Business Rule**: Rule 2
**Suggested Layer**: API

### TC-203: User cannot cancel another user's booking [DISCREPANCY D6]
**Category**: Security
**Priority**: P0
**Preconditions**: User A owns booking X
**Steps**:
1. User B `DELETE /api/bookings/X`
**Expected Results**: Rejected (actual: 404 "not found"; docs imply 403); User A's booking still exists
**Business Rule**: Rule 2
**Suggested Layer**: API

### TC-204: "Clear all" only clears own bookings
**Category**: Security
**Priority**: P0
**Preconditions**: Users A and B both have bookings
**Steps**:
1. User B `DELETE /api/bookings`
**Expected Results**: User B's count → 0; User A's bookings untouched
**Business Rule**: Rule 2
**Suggested Layer**: API

### TC-205: User events invisible to other users
**Category**: Security
**Priority**: P0
**Preconditions**: User A created event E
**Steps**:
1. User B: `GET /api/events` (search by E's title), `GET /api/events/E`, open `/events/E`
**Expected Results**: Not in list; 404; "Event not found" page
**Business Rule**: Rule 2 — users see only own dynamic events
**Suggested Layer**: API (+ E2E for page)

### TC-206: User cannot edit/delete another user's event
**Category**: Security
**Priority**: P0
**Preconditions**: User A created event E
**Steps**:
1. User B `PUT /api/events/E` (valid payload) and `DELETE /api/events/E`
**Expected Results**: Both 404; E unchanged for User A
**Business Rule**: Rule 2
**Suggested Layer**: API

### TC-207: User cannot book another user's event
**Category**: Security
**Priority**: P1
**Preconditions**: User A created event E
**Steps**:
1. User B `POST /api/bookings` with `eventId: E`
**Expected Results**: 404 "Event with id E not found"; no booking created
**Business Rule**: Rule 2
**Suggested Layer**: API

### TC-208: Protected endpoints require token
**Category**: Security
**Priority**: P0
**Preconditions**: None
**Steps**:
1. Call `GET /api/events`, `GET /api/bookings`, `POST /api/bookings`, `POST /api/events`, `DELETE /api/bookings`, `GET /api/auth/me` with no Authorization header
**Expected Results**: All 401 `{ success:false, error:"Unauthorized" }`
**Business Rule**: Error scenarios — missing token 401
**Suggested Layer**: API

### TC-209: Invalid / tampered / expired token rejected
**Category**: Security
**Priority**: P0
**Preconditions**: Valid token T
**Steps**:
1. Send `Bearer garbage`; T with one payload char altered; token signed with another secret; token with `alg: none`; expired token; `Token T` (wrong scheme)
**Expected Results**: All 401 ("Invalid or expired token" / "Unauthorized")
**Business Rule**: Auth middleware — JWT verify
**Suggested Layer**: API

### TC-210: Forged userId in token payload
**Category**: Security
**Priority**: P1
**Preconditions**: User B token
**Steps**:
1. Re-encode payload with User A's `userId` without re-signing
**Expected Results**: 401; no access to User A data
**Business Rule**: Auth — signature verification
**Suggested Layer**: API

### TC-211: Unauthenticated UI routes redirect to login
**Category**: Security
**Priority**: P0
**Preconditions**: localStorage empty
**Steps**:
1. Visit `/`, `/events`, `/events/1`, `/bookings`, `/bookings/1`, `/admin/events`, `/admin/bookings`
**Expected Results**: Each redirects to `/login`; no protected content flashes
**Business Rule**: AuthGuard — non-public paths require user
**Suggested Layer**: E2E

### TC-212: Stale token in browser is cleared
**Category**: Security
**Priority**: P1
**Preconditions**: Set `eventhub_token` = invalid string in localStorage
**Steps**:
1. Load `/events`
**Expected Results**: `/auth/me` fails → token removed → redirect to `/login`
**Business Rule**: useAuth token validation; 401 interceptor
**Suggested Layer**: E2E

### TC-213: Mass assignment on event create
**Category**: Security
**Priority**: P1
**Preconditions**: Logged in as User B
**Steps**:
1. `POST /api/events` with valid fields plus `isStatic: true`, `userId: <User A>`, `availableSeats: 99999`
**Expected Results**: Created with `isStatic:false`, `userId` = User B, `availableSeats` = `totalSeats`; event is editable/deletable by B and invisible to A
**Business Rule**: Static immutability; sandbox isolation
**Suggested Layer**: API

### TC-214: Mass assignment on event update
**Category**: Security
**Priority**: P1
**Preconditions**: Own event E
**Steps**:
1. `PUT /api/events/E` with valid fields plus `isStatic: true`, `userId: <other>`, `availableSeats: 0`
**Expected Results**: Those fields ignored; E remains non-static, owned by caller, seats unchanged
**Business Rule**: Static immutability
**Suggested Layer**: API

### TC-215: Mass assignment on booking create
**Category**: Security
**Priority**: P1
**Preconditions**: Logged in as User B
**Steps**:
1. `POST /api/bookings` with valid fields plus `userId: <User A>`, `bookingRef: "X-000000"`, `totalPrice: 0`
**Expected Results**: Booking owned by B; server-generated ref matching event title; server-computed price
**Business Rule**: Rule 7, Rule 9, Rule 2
**Suggested Layer**: API

### TC-216: Stored XSS in event fields
**Category**: Security
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Create event with title `<img src=x onerror=alert(1)>` and description `<script>alert(1)</script>`
2. View `/events`, `/events/:id`, `/admin/events`, book it and view `/bookings/:id`
**Expected Results**: Rendered as literal text everywhere; no dialog fires
**Business Rule**: Security — output encoding
**Suggested Layer**: E2E

### TC-217: Stored XSS in booking customer fields
**Category**: Security
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. API-create booking with `customerName: "<script>alert(1)</script>"`
2. View `/bookings`, `/bookings/:id`, `/admin/bookings` modal
**Expected Results**: Literal text, no script execution
**Business Rule**: Security — output encoding
**Suggested Layer**: E2E

### TC-218: SQL-injection style search input
**Category**: Security
**Priority**: P2
**Preconditions**: User A has own events
**Steps**:
1. User B `GET /api/events?search=' OR 1=1 --` and `?category=' OR '1'='1`
**Expected Results**: 200 with empty/normal results; never returns User A's events; no 500
**Business Rule**: Rule 2; Prisma parameterisation
**Suggested Layer**: API

### TC-219: Malicious imageUrl rejected
**Category**: Security
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. `POST /api/events` with `imageUrl: "javascript:alert(1)"`
**Expected Results**: 400 "Image URL must be a valid URL"
**Business Rule**: Event validator — isURL
**Suggested Layer**: API

### TC-220: Login does not reveal whether email exists
**Category**: Security
**Priority**: P2
**Preconditions**: None
**Steps**:
1. Login with unknown email; login with known email + wrong password
**Expected Results**: Identical status and message "Invalid email or password"
**Business Rule**: Auth service — generic error
**Suggested Layer**: API

### TC-221: Logout prevents back-navigation to protected data
**Category**: Security
**Priority**: P2
**Preconditions**: Logged in on `/bookings`
**Steps**:
1. Logout, press browser Back
**Expected Results**: Redirected to `/login`; bookings not displayed
**Business Rule**: AuthGuard
**Suggested Layer**: E2E

### TC-222: Booking ID enumeration
**Category**: Security
**Priority**: P2
**Preconditions**: Multiple users with bookings
**Steps**:
1. As User B iterate `GET /api/bookings/1..50`
**Expected Results**: Own → 200; others → 403; never 200 with another user's data
**Business Rule**: Rule 2
**Suggested Layer**: API

---

## Negative

### TC-300: Login with wrong password (UI)
**Category**: Negative
**Priority**: P0
**Preconditions**: Non-demo account exists
**Steps**:
1. Login with correct email, wrong password
**Expected Results**: Error toast "Invalid email or password"; stays on `/login`; no token stored
**Business Rule**: Auth
**Suggested Layer**: E2E

### TC-301: Failed login with demo email shows helper nudge
**Category**: Negative
**Priority**: P2
**Preconditions**: None
**Steps**:
1. Login with `rahulshetty1@gmail.com` and wrong password
**Expected Results**: Amber panel "⚠️ Looks like you're using sample test credentials!" instead of error toast
**Business Rule**: Discovered — `DEMO_EMAILS` handling in login page
**Suggested Layer**: E2E

### TC-302: Register with existing email [DISCREPANCY D1]
**Category**: Negative
**Priority**: P0
**Preconditions**: Account exists
**Steps**:
1. Register same email (UI and API)
**Expected Results**: Error toast / response "Email already registered"; status actual 400 (docs say 409); no second user row
**Business Rule**: Unique email
**Suggested Layer**: API + E2E

### TC-303: Login invalid credentials status code [DISCREPANCY D2]
**Category**: Negative
**Priority**: P1
**Preconditions**: None
**Steps**:
1. `POST /api/auth/login` with wrong password
**Expected Results**: Error "Invalid email or password"; actual 400 (docs say 401 "Invalid credentials") — align docs or code
**Business Rule**: Error scenarios table
**Suggested Layer**: API

### TC-304: Login form client validation
**Category**: Negative
**Priority**: P1
**Preconditions**: None
**Steps**:
1. Submit empty form; submit `abc` as email; submit 5-char password
**Expected Results**: "Enter a valid email"; "Password must be at least 6 characters"; no network call
**Business Rule**: Login validation
**Suggested Layer**: Component

### TC-305: Register — passwords do not match
**Category**: Negative
**Priority**: P1
**Preconditions**: None
**Steps**:
1. Enter valid email, `Strong1!pass`, confirm `Strong1!pasS`
**Expected Results**: "Passwords do not match"; no API call
**Business Rule**: Register validation
**Suggested Layer**: Component

### TC-306: Register — weak password
**Category**: Negative
**Priority**: P1
**Preconditions**: None
**Steps**:
1. Try `short1!`, `alllowercase1!`, `NoDigits!!`, `NoSpecial123`
**Expected Results**: "Password does not meet the requirements below"; failing rule indicators remain unchecked
**Business Rule**: Register password rules (8+, upper, digit, special)
**Suggested Layer**: Component

### TC-307: Auth API missing / malformed fields
**Category**: Negative
**Priority**: P1
**Preconditions**: None
**Steps**:
1. `POST /api/auth/register` and `/login` with `{}`, `{email:"bad"}`, `{email:"a@b.co", password:"12345"}`
**Expected Results**: 400 "Validation failed" with `details` for `email` and/or `password`
**Business Rule**: Auth route validation
**Suggested Layer**: API

### TC-308: Booking form — empty submit
**Category**: Negative
**Priority**: P0
**Preconditions**: On event detail page
**Steps**:
1. Click `#confirm-booking` with empty fields
**Expected Results**: "Name must be at least 2 chars", "Enter a valid email", "Enter a valid 10-digit phone"; no API call
**Business Rule**: Booking validation
**Suggested Layer**: Component (+1 E2E)

### TC-309: Booking form — invalid individual fields
**Category**: Negative
**Priority**: P1
**Preconditions**: On event detail page
**Steps**:
1. Name `A`; email `john@`; phone `12345`
**Expected Results**: Corresponding field errors; others valid
**Business Rule**: Booking validation (name ≥ 2, valid email, ≥ 10 digits)
**Suggested Layer**: Component

### TC-310: Booking API validation errors
**Category**: Negative
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. `POST /api/bookings` missing each required field in turn; `customerName:"A"`; `customerEmail:"x"`; `customerPhone:"12345"`; `customerPhone:"98765abcde"`
**Expected Results**: 400 "Validation failed" with matching `details[].field` and message
**Business Rule**: bookingValidator
**Suggested Layer**: API

### TC-311: API accepts weak password the UI blocks [DISCREPANCY D8]
**Category**: Negative
**Priority**: P2
**Preconditions**: None
**Steps**:
1. `POST /api/auth/register` with password `abcdef`
**Expected Results**: Actual 201; UI policy not enforced server-side → flag to product
**Business Rule**: Register password rules
**Suggested Layer**: API

### TC-312: Quantity out of range via API
**Category**: Negative
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. `POST /api/bookings` with quantity 0, -1, 11, 2.5, "abc"
**Expected Results**: All 400 "Quantity must be an integer between 1 and 10"
**Business Rule**: quantity 1–10
**Suggested Layer**: API

### TC-313: Insufficient seats
**Category**: Negative
**Priority**: P0
**Preconditions**: Own event with 3 seats
**Steps**:
1. `POST /api/bookings` quantity 4
**Expected Results**: 400 "Only 3 seat(s) available, but 4 requested"; no booking created
**Business Rule**: Error scenarios — insufficient seats
**Suggested Layer**: API

### TC-314: Book a non-existent event
**Category**: Negative
**Priority**: P1
**Preconditions**: Logged in, < 9 bookings
**Steps**:
1. `POST /api/bookings` with `eventId: 999999`
**Expected Results**: 404 "Event with id 999999 not found"
**Business Rule**: Booking requires event
**Suggested Layer**: API

### TC-315: Create event with past date
**Category**: Negative
**Priority**: P0
**Preconditions**: Logged in
**Steps**:
1. Admin form with yesterday's date; API with past ISO date
**Expected Results**: UI "Must be a future date" (no call); API 400 "Event date must be in the future"
**Business Rule**: eventDate must be future
**Suggested Layer**: API + Component

### TC-316: Create event — missing / invalid fields
**Category**: Negative
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Submit empty admin form
2. API: price -1, price "abc", totalSeats 0, totalSeats 1.5, eventDate "not-a-date"
**Expected Results**: UI: "Title is required", "Venue is required", "City is required", "Event date is required", "Enter a valid price (≥ 0)", "Must have at least 1 seat". API: 400 with field-specific messages
**Business Rule**: eventValidator
**Suggested Layer**: API + Component

### TC-317: Phone with fewer than 10 digits accepted by API [SUSPECTED BUG S4]
**Category**: Negative
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. `POST /api/bookings` with `customerPhone: "+1 (2) 3-4 5"` (12 chars, 5 digits)
**Expected Results**: Expected 400 (min 10 digits). Actual likely 201 since validator checks string length → defect
**Business Rule**: customerPhone min 10 digits
**Suggested Layer**: API

### TC-318: Partial event update rejected
**Category**: Negative
**Priority**: P2
**Preconditions**: Own event E
**Steps**:
1. `PUT /api/events/E` with only `{ title: "New" }`
**Expected Results**: 400 Validation failed (PUT reuses create validator — all fields required). Confirm intended
**Business Rule**: Discovered — PUT uses `validateCreateEvent`
**Suggested Layer**: API

### TC-319: Edit event to a past date
**Category**: Negative
**Priority**: P2
**Preconditions**: Own event E
**Steps**:
1. Edit E in Admin UI and set past date
**Expected Results**: "Must be a future date"; API 400 if bypassed
**Business Rule**: eventDate future
**Suggested Layer**: Component + API

### TC-320: Non-existent booking detail
**Category**: Negative
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Visit `/bookings/999999`
**Expected Results**: "Booking not found" — "This booking doesn't exist or may have been cancelled." + "View My Bookings" button
**Business Rule**: Booking detail 404 state
**Suggested Layer**: E2E

### TC-321: Non-existent event detail
**Category**: Negative
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Visit `/events/999999`
**Expected Results**: "Event not found" + "Browse Events" button
**Business Rule**: Event detail 404 state
**Suggested Layer**: E2E

### TC-322: Cancel already-cancelled booking
**Category**: Negative
**Priority**: P2
**Preconditions**: Booking X cancelled
**Steps**:
1. `DELETE /api/bookings/X` again; reopen stale `/bookings/X` tab and click Cancel
**Expected Results**: API 404; UI shows error toast and closes dialog
**Business Rule**: Cancellation idempotency
**Suggested Layer**: API

### TC-323: Delete already-deleted event
**Category**: Negative
**Priority**: P3
**Preconditions**: Event E deleted
**Steps**:
1. `DELETE /api/events/E`; delete from stale admin table
**Expected Results**: API 404; UI rolls row back and shows error toast
**Business Rule**: Optimistic delete rollback
**Suggested Layer**: API + Component

### TC-324: Dismiss "Clear all bookings" confirm
**Category**: Negative
**Priority**: P2
**Preconditions**: User has bookings
**Steps**:
1. Click "Clear all bookings", dismiss confirm
**Expected Results**: No API call; bookings remain
**Business Rule**: Clear All requires confirmation
**Suggested Layer**: E2E

### TC-325: Dismiss cancel / delete dialogs
**Category**: Negative
**Priority**: P3
**Preconditions**: Booking and own event exist
**Steps**:
1. Open cancel-booking dialog → close; open delete-event dialog → close
**Expected Results**: Nothing deleted
**Business Rule**: Confirmation dialogs
**Suggested Layer**: Component

### TC-326: Unknown API route
**Category**: Negative
**Priority**: P3
**Preconditions**: None
**Steps**:
1. `GET /api/nope`
**Expected Results**: 404 JSON response
**Business Rule**: app.js 404 handler
**Suggested Layer**: API

---

## Edge Cases

### TC-400: Quantity boundaries in UI
**Category**: Edge Case
**Priority**: P0
**Preconditions**: Event with ≥ 10 seats
**Steps**:
1. Observe "−" at qty 1; click "+" until it disables
**Expected Results**: "−" disabled at 1; "+" disabled at 10; "(max 10)" label; `#ticket-count` never exceeds 10
**Business Rule**: quantity 1–10
**Suggested Layer**: Component (+E2E)

### TC-401: Max quantity capped by available seats
**Category**: Edge Case
**Priority**: P1
**Preconditions**: Own event with 3 seats
**Steps**:
1. Open detail page
**Expected Results**: "(max 3)"; "+" disabled at 3; seats text amber (≤ 10)
**Business Rule**: `maxQty = min(10, availableSeats)`
**Suggested Layer**: Component

### TC-402: Book exactly all remaining seats → sold out
**Category**: Edge Case
**Priority**: P0
**Preconditions**: Own event with 5 seats
**Steps**:
1. Book 5 tickets; revisit detail page and `/events`
**Expected Results**: 201; detail shows "SOLD OUT" (red); `#confirm-booking` reads "Sold Out" and disabled; card button "Sold Out"; further API booking qty 1 → 400 "Only 0 seat(s) available…"
**Business Rule**: Seat availability
**Suggested Layer**: API + E2E

### TC-403: Event with 1 seat
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Own event totalSeats = 1
**Steps**:
1. Book 1; cancel; book again
**Expected Results**: Sold out after booking; available again after cancel
**Business Rule**: Seat restore
**Suggested Layer**: API

### TC-404: Booking ref for digit-leading title
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Own event "2027 Expo"
**Steps**:
1. Book it
**Expected Results**: Ref starts with `2-` — confirm acceptable ("letter" rule)
**Business Rule**: Rule 7
**Suggested Layer**: Unit

### TC-405: Booking ref for title with leading whitespace
**Category**: Edge Case
**Priority**: P3
**Preconditions**: API-create event with title `"   apex"`
**Steps**:
1. Book it
**Expected Results**: Title trimmed on save → ref `A-`
**Business Rule**: Rule 7; validator trim
**Suggested Layer**: API

### TC-406: Booking ref for emoji / non-Latin title [SUSPECTED BUG S6]
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Own events "🎉 Party", "école", "ñandú"
**Steps**:
1. Book each
**Expected Results**: `É-`, `Ñ-` refs. For emoji, ref begins with a lone surrogate (corrupted char) → verify ref is valid UTF-8 / retrievable via `/bookings/ref/:ref`; raise defect if broken
**Business Rule**: Rule 7
**Suggested Layer**: Unit + API

### TC-407: Free event (price 0)
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Own event price 0
**Steps**:
1. Book 3 tickets
**Expected Results**: Total $0 in summary, confirmation, detail; booking succeeds
**Business Rule**: price ≥ 0
**Suggested Layer**: API

### TC-408: Decimal price rounding in display
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Own event price 99.99
**Steps**:
1. Book 3 tickets
**Expected Results**: API `totalPrice` 299.97; UI shows "$300" (formatter drops cents) — verify acceptable, flag if precise cents required
**Business Rule**: Rule 9
**Suggested Layer**: API + Unit

### TC-409: 9th booking does not prune; 10th does
**Category**: Edge Case
**Priority**: P0
**Preconditions**: User has 8 bookings
**Steps**:
1. Create 9th → count; create 10th → count
**Expected Results**: After 9th: 9 (none pruned). After 10th: 9 (oldest pruned)
**Business Rule**: Rule 4 boundary
**Suggested Layer**: API

### TC-410: 6th event does not prune; 7th does
**Category**: Edge Case
**Priority**: P0
**Preconditions**: User has 5 events
**Steps**:
1. Create 6th → count; create 7th → count
**Expected Results**: 6 then 6 (oldest removed)
**Business Rule**: Rule 3 boundary
**Suggested Layer**: API

### TC-411: Non-standard city/category [DISCREPANCY D7]
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. Create event with city "Pune" via UI; API with city "Atlantis" and category "Party"
2. Filter `/events` by Pune
**Expected Results**: Accepted (no allow-list); Pune filter shows event. Confirm whether enums should be enforced
**Business Rule**: Data model city/category lists
**Suggested Layer**: API

### TC-412: Customer email normalisation
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. Book with `John.Doe+qa@GMAIL.com`
**Expected Results**: Stored/displayed as `johndoe@gmail.com` (express-validator `normalizeEmail`). Confirm whether altering user-entered email is desired
**Business Rule**: Discovered — validator normalisation
**Suggested Layer**: API

### TC-413: Name/phone boundaries
**Category**: Edge Case
**Priority**: P2
**Preconditions**: On event detail
**Steps**:
1. Name exactly 2 chars `Al`; name `"  A "` (padded); phone exactly 10 digits; phone `+91 98765 43210`; phone 9 digits
**Expected Results**: `Al` OK; padded single char rejected; 10 digits OK; formatted number OK; 9 digits rejected
**Business Rule**: Booking validation boundaries
**Suggested Layer**: Component + API

### TC-414: Event date just in the future
**Category**: Edge Case
**Priority**: P3
**Preconditions**: Logged in
**Steps**:
1. API create with `eventDate` = now + 1 minute; = now
**Expected Results**: +1 min → 201; now → 400
**Business Rule**: eventDate > now
**Suggested Layer**: API

### TC-415: Large totalSeats / price values
**Category**: Edge Case
**Priority**: P3
**Preconditions**: Logged in
**Steps**:
1. API create with totalSeats 2147483647 and 2147483648; price 99999999.99
**Expected Results**: Max int accepted; overflow gives 400 (not 500); price stored without precision loss
**Business Rule**: totalSeats ≥ 1 Int; price Decimal
**Suggested Layer**: API

### TC-416: Changing totalSeats on edit [SUSPECTED BUG S3]
**Category**: Edge Case
**Priority**: P1
**Preconditions**: Own event 50 seats, user booked 10 (40 available)
**Steps**:
1. Edit totalSeats → 20; then → 100
**Expected Results**: Expected availableSeats recomputed (10 then 90). Actual `availableSeats` DB value untouched → shows "40 / 20" then "40 / 100" → defect
**Business Rule**: Rule 6 — available = total − booked
**Suggested Layer**: API

### TC-417: Pagination params
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. `GET /api/events?page=0`, `?page=abc`, `?limit=0`, `?page=999`, `?limit=1000`
**Expected Results**: page 0/abc → page 1; limit 0 → 10; page 999 → empty `data`, correct `total`; limit 1000 → note no upper cap
**Business Rule**: Discovered — service defaults
**Suggested Layer**: API

### TC-418: Negative page / limit [SUSPECTED BUG S5]
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. `GET /api/events?page=-1`, `GET /api/bookings?limit=-5`
**Expected Results**: Expected 400 or clamp; verify no 500 leaking Prisma error text
**Business Rule**: Robust input handling
**Suggested Layer**: API

### TC-419: Non-numeric IDs [SUSPECTED BUG S5]
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. `GET /api/bookings/abc`, `DELETE /api/bookings/abc`, `GET /api/events/abc`, visit `/bookings/abc`
**Expected Results**: Expected 400/404; check for 500 with stack/message leakage; UI shows "Booking not found"
**Business Rule**: Error handling
**Suggested Layer**: API

### TC-420: Search edge inputs
**Category**: Edge Case
**Priority**: P3
**Preconditions**: Logged in
**Steps**:
1. Search `tech` (lowercase), `%`, `_`, 500-char string, whitespace only
**Expected Results**: Case-insensitive match for `tech` (MySQL collation); `%`/`_` treated literally; long string → empty state, no error; whitespace handled sanely
**Business Rule**: Flow 2 search
**Suggested Layer**: API

### TC-421: Email case on register/login
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Register `Case.User@Test.com`
**Steps**:
1. Login with `case.user@test.com`; register `CASE.USER@TEST.COM`
**Expected Results**: Consistent behaviour: either both treated as same account (login OK, register "Email already registered") or both distinct — document actual
**Business Rule**: Unique email
**Suggested Layer**: API

### TC-422: Concurrent bookings at the 9-booking limit
**Category**: Edge Case
**Priority**: P2
**Preconditions**: User has 9 bookings
**Steps**:
1. Fire 3 `POST /api/bookings` in parallel
**Expected Results**: Final count ≤ 9; no 500s (race on count/prune)
**Business Rule**: Rule 4
**Suggested Layer**: API

### TC-423: Concurrent bookings for last seats
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Own event with 2 seats
**Steps**:
1. Fire 2 parallel bookings of qty 2
**Expected Results**: Exactly one succeeds; other 400; available never negative
**Business Rule**: Seat availability
**Suggested Layer**: API

### TC-424: Double-click "Confirm Booking"
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Valid booking form
**Steps**:
1. Double-click `#confirm-booking` quickly
**Expected Results**: Exactly one booking created (button in loading state blocks second submit)
**Business Rule**: Booking integrity
**Suggested Layer**: E2E

### TC-425: Clear all with zero bookings
**Category**: Edge Case
**Priority**: P3
**Preconditions**: No bookings
**Steps**:
1. `DELETE /api/bookings`; click "Clear all bookings" on empty page
**Expected Results**: 200 "0 booking(s) cleared"; empty state persists
**Business Rule**: Clear All
**Suggested Layer**: API

### TC-426: Booking a deleted event from a stale page
**Category**: Edge Case
**Priority**: P2
**Preconditions**: Event detail open in tab 1; event deleted in tab 2
**Steps**:
1. Submit booking in tab 1
**Expected Results**: Error toast "Event with id N not found"; no booking
**Business Rule**: Booking requires event
**Suggested Layer**: E2E

### TC-427: Logged-in user visits /login or /register
**Category**: Edge Case
**Priority**: P3
**Preconditions**: Logged in
**Steps**:
1. Visit `/login` then `/register`
**Expected Results**: Document behaviour (AuthGuard allows public paths; no redirect to home) — logging in as another user replaces token
**Business Rule**: AuthGuard public paths
**Suggested Layer**: E2E

### TC-428: Invalid imageUrl host on detail page
**Category**: Edge Case
**Priority**: P3
**Preconditions**: Own event with `imageUrl: https://example.org/pic.jpg`
**Steps**:
1. Open `/events/:id`
**Expected Results**: Page renders (image or placeholder) — no Next.js unconfigured-host crash
**Business Rule**: Optional imageUrl
**Suggested Layer**: E2E

---

## UI State

### TC-500: Refund spinner lasts ~4 seconds
**Category**: UI State
**Priority**: P1
**Preconditions**: Booking detail open
**Steps**:
1. Click `check-refund-btn`
**Expected Results**: Button hides; `refund-spinner` visible immediately; `refund-result` appears ≈4 s later, spinner gone
**Business Rule**: Rule 8 — 4-second spinner
**Suggested Layer**: Component (fake timers)

### TC-501: Events page loading skeletons
**Category**: UI State
**Priority**: P3
**Preconditions**: Delay `/api/events` via route mock
**Steps**:
1. Load `/events`
**Expected Results**: 12 skeleton cards until data arrives
**Business Rule**: Loading state
**Suggested Layer**: Component / E2E with mock

### TC-502: Events page API error + retry
**Category**: UI State
**Priority**: P2
**Preconditions**: Mock `/api/events` → 500
**Steps**:
1. Load `/events`; remove mock; click "Retry"
**Expected Results**: "Couldn't load events" + Retry; after retry, events render
**Business Rule**: Error state
**Suggested Layer**: E2E with mock

### TC-503: Events empty state
**Category**: UI State
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Search `zzzz-no-match`
**Expected Results**: "No events found" — "Try adjusting your filters or search terms…"
**Business Rule**: Empty state
**Suggested Layer**: E2E

### TC-504: Sandbox banner on events page
**Category**: UI State
**Priority**: P1
**Preconditions**: Logged in
**Steps**:
1. Load `/events` (10+ events on page)
2. Filter to category Workshop (≤ 5 results)
**Expected Results**: Step 1: amber banner "Your sandbox holds up to 9 bookings and you can create up to 6 custom events…". Step 2: banner hidden (shown only when > 5 cards on page)
**Business Rule**: Rule 5 — sandbox warning
**Suggested Layer**: E2E / Component

### TC-505: Admin events limit banner
**Category**: UI State
**Priority**: P3
**Preconditions**: Logged in
**Steps**:
1. Open `/admin/events`
**Expected Results**: Banner "You can add up to 6 events. Once the limit is reached, your oldest event is automatically replaced…"
**Business Rule**: Rule 3
**Suggested Layer**: Component

### TC-506: Events pagination [DISCREPANCY D5]
**Category**: UI State
**Priority**: P1
**Preconditions**: 10 static + 6 own events (16 total)
**Steps**:
1. Load `/events`; go to page 2
**Expected Results**: Page 1 has 12 cards; page 2 has 4; URL `?page=2`; filters preserved across pages
**Business Rule**: Flow 2 pagination (12 per page in code)
**Suggested Layer**: E2E

### TC-507: Bookings page banner [DISCREPANCY D4]
**Category**: UI State
**Priority**: P2
**Preconditions**: User has 8–9 bookings
**Steps**:
1. Open `/bookings`
**Expected Results**: Per docs a booking-limit banner should appear; current code has none → confirm requirement
**Business Rule**: Rule 5
**Suggested Layer**: E2E

### TC-508: Bookings empty state
**Category**: UI State
**Priority**: P1
**Preconditions**: No bookings
**Steps**:
1. Open `/bookings`; click "Browse Events"
**Expected Results**: "No bookings yet" + description; button goes to `/events`
**Business Rule**: Empty state
**Suggested Layer**: E2E

### TC-509: Bookings error state
**Category**: UI State
**Priority**: P3
**Preconditions**: Mock `/api/bookings` → 500
**Steps**:
1. Open `/bookings`
**Expected Results**: "Couldn't load bookings" + Retry
**Business Rule**: Error state
**Suggested Layer**: E2E with mock

### TC-510: Live price summary
**Category**: UI State
**Priority**: P1
**Preconditions**: Event detail open
**Steps**:
1. Toggle quantity 1 → 2 → 1
**Expected Results**: "$P × 1 ticket" / "$P × 2 tickets" (pluralisation) and Total update each click
**Business Rule**: Rule 9
**Suggested Layer**: Component

### TC-511: Seat colour thresholds
**Category**: UI State
**Priority**: P3
**Preconditions**: Events with 0, 10, 11 available seats
**Steps**:
1. View detail and admin table
**Expected Results**: 0 → red "SOLD OUT"/"0/N"; ≤10 → amber; >10 → green
**Business Rule**: Seat indicator
**Suggested Layer**: Component

### TC-512: Featured badge & banner for static events only
**Category**: UI State
**Priority**: P2
**Preconditions**: Static and own event exist
**Steps**:
1. Open both detail pages
**Expected Results**: Static: "Featured" + "This is a featured event — always available for practice"; own event: neither
**Business Rule**: isStatic display
**Suggested Layer**: Component

### TC-513: Edit form toggles and cancels
**Category**: UI State
**Priority**: P2
**Preconditions**: Own event exists
**Steps**:
1. Click Edit → heading "✏️ Edit Event"; click Cancel
**Expected Results**: Form resets to empty "+ New Event"; field errors cleared
**Business Rule**: Admin edit flow
**Suggested Layer**: Component

### TC-514: Admin events empty-ish and total count
**Category**: UI State
**Priority**: P3
**Preconditions**: Logged in, no own events
**Steps**:
1. Open `/admin/events`
**Expected Results**: Static rows listed; header "10 total"; pagination appears only when > 10 rows
**Business Rule**: Admin list
**Suggested Layer**: E2E

### TC-515: Admin bookings filter "Cancelled" shows empty state
**Category**: UI State
**Priority**: P3
**Preconditions**: User has bookings
**Steps**:
1. Select "Cancelled"
**Expected Results**: "No bookings found" (cancellation deletes; status never "cancelled")
**Business Rule**: Status always confirmed
**Suggested Layer**: E2E

### TC-516: Clear-all button busy state
**Category**: UI State
**Priority**: P3
**Preconditions**: Delay `DELETE /api/bookings`
**Steps**:
1. Click "Clear all bookings", accept
**Expected Results**: Text "Clearing…", button disabled until done
**Business Rule**: Loading state
**Suggested Layer**: Component

### TC-517: Navbar active link & user email
**Category**: UI State
**Priority**: P3
**Preconditions**: Logged in
**Steps**:
1. Visit `/`, `/events/1`, `/bookings`
**Expected Results**: `nav-home`/`nav-events`/`nav-bookings` highlighted respectively (nested paths highlight parent); `user-email-display` shows email; Admin dropdown opens and closes on outside click
**Business Rule**: Navigation
**Suggested Layer**: Component

### TC-518: Filter state persists via URL
**Category**: UI State
**Priority**: P2
**Preconditions**: Logged in
**Steps**:
1. Open `/events?search=Food&category=Festival&city=Bangalore` directly
**Expected Results**: Inputs pre-populated; results filtered; clearing filters removes params
**Business Rule**: Flow 2
**Suggested Layer**: E2E

### TC-519: Booking cancel dialog copy
**Category**: UI State
**Priority**: P3
**Preconditions**: Booking with qty 3, ref R
**Steps**:
1. Open cancel dialog from detail and from list card
**Expected Results**: Text mentions ref R and "release 3 seat(s)"; confirm button "Yes, cancel it" shows loading while pending
**Business Rule**: Cancellation UX
**Suggested Layer**: Component

---

## Coverage Summary

| Category | Range | Count |
|---|---|---|
| Happy Path | TC-001 – TC-025 | 25 |
| Business Rule | TC-100 – TC-126 | 27 |
| Security | TC-200 – TC-222 | 23 |
| Negative | TC-300 – TC-326 | 27 |
| Edge Case | TC-400 – TC-428 | 29 |
| UI State | TC-500 – TC-519 | 20 |
| **Total** | | **151** |

Priority: P0 = critical path / core rule · P1 = important · P2 = secondary · P3 = cosmetic / low risk.
Next step: run `/test-strategy docs/test-scenarios.md` to assign the final pyramid layers.
