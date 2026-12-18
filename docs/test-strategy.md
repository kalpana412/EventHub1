# EventHub — Test Strategy (Full Application)

Generated: 2026-12-16
Input: `docs/test-scenarios.md` (151 scenarios: TC-001 – TC-519)
Consumer: `/generate-tests`
Sources scanned: `backend/src/services/*`, `controllers/*`, `validators/*`, `middleware/*`, `repositories/*`, `routes/*`; `frontend/app/**`, `frontend/components/**`, `frontend/lib/**`; `tests/booking-management.spec.js`; `playwright.config.ts`; `eventhub-domain` and `playwright-best-practices` skills.

---

## 1. Layer Distribution Summary

| Layer | Primary TCs | + Secondary (defense-in-depth) | Est. test cases | Focus | Est. run time |
|---|---|---|---|---|---|
| **Unit** | 30 | 0 | ~110 (parametrised) | Pure functions, service branching with mocked repositories, express-validator chains, JWT middleware | < 3 s |
| **API / Integration** | 52 | 23 | ~95 | HTTP contract, DB state, sandbox isolation, FIFO limits, seat math, error codes, concurrency | 45–90 s |
| **Component** | 53 | 6 | ~75 | Single page or component render states with **all `/api/**` calls mocked** | 1.5–2.5 min |
| **E2E** | 16 | 4 (assertions folded into journeys) | **9 tests** | Critical multi-page, full-stack journeys only | 2.5–3.5 min |
| **Total** | **151** | 33 | ~290 | | ~6 min |

**Shape:** Unit ~110 → API ~95 → Component ~75 → E2E 9. That is a pyramid by test-case count. Today the repo is the opposite: **6 tests, all E2E**.

### Layer definitions (how `/generate-tests` must implement each)

The only test dependency installed today is `@playwright/test`. Layers are defined so that almost nothing new is needed.

| Layer | Runner and location | How it works | Prerequisites |
|---|---|---|---|
| Unit | `node:test` (built into Node, no new dependency) → `backend/test/unit/*.test.js`; add `"test:unit": "node --test backend/test/unit"` | `mock.method(bookingRepository, 'countUserBookings', …)` works because the services call methods on the shared exported repository objects. Validators: `for (const v of chain.slice(0, -1)) await v.run(req); validationResult(req)` | **Export** `randomRef` and `generateUniqueRef` from `bookingService.js` (for example `module.exports._internal = { randomRef, generateUniqueRef }`) or move them to `src/utils/bookingRef.js`. `JWT_SECRET` must be set in env. |
| API | Playwright `request` fixture → `tests/api/*.api.spec.js` | Calls `API_URL` (default `http://localhost:3001/api`) directly. **Each test registers its own unique user** (`qa+<ts>@test.com`) so FIFO and clear-all never touch the shared demo accounts. | Backend and seeded MySQL running. A helper `tests/helpers/api.js` with `registerUser`, `authHeaders`, `createEvent`, `createBooking`, `clearBookings`. |
| Component | Playwright `page` + `page.route('**/api/**')` → `tests/component/*.ct.spec.js` | The real Next.js frontend runs, but the backend is fully mocked. Auth: set `localStorage.eventhub_token` with `page.addInitScript` and mock `GET /api/auth/me`. Timers: `page.clock.install()` / `fastForward(4000)` (never `waitForTimeout`). | Frontend dev server only. Components such as `RefundEligibility` and `BookingForm` are not exported from their page files, so true isolated component testing would need extraction. Page-level mocking is chosen instead (see Rationale R10). |
| E2E | Playwright `page` → `tests/<feature>.spec.js` | Full stack with no mocks. Setup and teardown go through the **API helper**, not the UI. Only the journey under test uses the UI. | Frontend + backend + DB. |

> ⚠ **Environment:** `playwright.config.ts` `baseURL` points at the remote `https://eventhub.rahulshettyacademy.com`, while the `playwright-best-practices` skill specifies `http://localhost:3000`. API tests tagged `@destructive` (TC-114 permanently lowers a **shared static event's** seat count) and the concurrency tests (TC-422/423) **must run only against a local, reseeded DB**. Make `baseURL` and `API_URL` come from env vars.

### Handling known discrepancies and suspected bugs
- **Discrepancies D1–D8** (the docs and the code disagree): assert the **current code behaviour** and add `test.info().annotations.push({ type: 'discrepancy', description: 'D1 …' })`. Update the test when product decides which is right.
- **Suspected bugs S1–S6**: assert the **expected (correct) behaviour** inside `test.fail()` with `{ type: 'issue', description: 'S1 …' }`. The suite stays green, and the test flips to "unexpected pass" once the bug is fixed.

---

## 2. Master Assignment Table (all 151 scenarios)

Legend: **U** Unit · **A** API · **C** Component · **E** E2E. "Also" = additional layers for defense in depth.

| TC | Title | Primary | Also | Target (source) |
|---|---|---|---|---|
| TC-001 | Register new account | E | A | `register/page.tsx:33`, `authService.register` `authService.js:16` |
| TC-002 | Login valid | E | A | `login/page.tsx:36`, `authService.login` `authService.js:27`, `useAuth.login` |
| TC-003 | Logout | E | | `Navbar.jsx` `logout-btn`, `useAuth.logout` |
| TC-004 | Browse events list | E | | `events/page.tsx:14`, `EventCard.jsx:52` |
| TC-005 | Search by keyword | A | C | `GET /api/events?search` → `eventRepository.findAll`; `EventFilters.jsx:28` debounce |
| TC-006 | Filter by category | A | | `GET /api/events?category` |
| TC-007 | Filter by city | A | | `GET /api/events?city` |
| TC-008 | Combined filters | A | | `eventRepository.findAll` AND/OR clause |
| TC-009 | Event detail page | C | | `EventDetailPage` `events/[id]/page.tsx:160` |
| TC-010 | Book static event (1 ticket) | E | | `BookingForm` `events/[id]/page.tsx:69` → `POST /api/bookings` |
| TC-011 | Multi-ticket +/- | C | | `BookingForm` qty controls |
| TC-012 | Book user-created event | E | | Admin `EventForm` → `BookingForm` → seat display |
| TC-013 | Bookings list | E | | `BookingsContent` `bookings/page.tsx:14` (folded into journey) |
| TC-014 | Booking detail page | C | | `BookingDetailPage` `bookings/[id]/page.tsx:91` |
| TC-015 | Cancel from detail | E | | `useCancelBooking` → `DELETE /api/bookings/:id` |
| TC-016 | Cancel from list card | C | | `BookingCard.jsx` + `ConfirmDialog.jsx` |
| TC-017 | Clear all bookings | E | | `bookings/page.tsx` `handleClearAll` → `DELETE /api/bookings` |
| TC-018 | Refund eligible (qty 1) | C | E | `RefundEligibility` `bookings/[id]/page.tsx:21` |
| TC-019 | Create event (Admin UI) | E | | `EventForm.jsx:29` → `eventService.createEvent` |
| TC-020 | Edit own event | C | A | `EventForm.jsx` prefill / `toLocalDT:23`; `PUT /api/events/:id` |
| TC-021 | Delete own event | C | A | `admin/events/page.tsx` `confirmDelete` (optimistic); `DELETE /api/events/:id` |
| TC-022 | Admin bookings view/filter | C | | `AdminBookingsPage` `admin/bookings/page.tsx:67` |
| TC-023 | Admin bookings cancel | C | | `admin/bookings/page.tsx` `confirmCancel` |
| TC-024 | Post-booking nav links | E | | `BookingConfirmation` `events/[id]/page.tsx:27` (folded into journey) |
| TC-025 | Get booking by ref | A | | `bookingService.getBookingByRef` `bookingService.js:61` |
| TC-100 | Ref first letter = title | U | A, E | `randomRef` `bookingService.js:11` |
| TC-101 | Ref uppercases letter | U | | `randomRef` |
| TC-102 | Seats reduce on booking | A | E | `withPersonalSeats` `eventService.js:6` |
| TC-103 | Seats restore on cancel | A | E | `cancelBooking` `bookingService.js:126` + `withPersonalSeats` |
| TC-104 | Static seats per-user (D3) | A | | `withPersonalSeats`, `getBookedQuantitiesForEvents` |
| TC-105 | Same event, repeat bookings | A | | `createBooking` seat check `bookingService.js:68` |
| TC-106 | totalPrice = price × qty | U | A | `createBooking` price line |
| TC-107 | Status always confirmed | U | | `createBooking` → `prisma.booking.create` data |
| TC-108 | Max 6 events FIFO | U | A | `createEvent` `eventService.js:48`, `MAX_USER_DYNAMIC_EVENTS:20` |
| TC-109 | Static not counted in 6 | U | | `eventRepository.countUserDynamic` call contract |
| TC-110 | Event prune cascades bookings | A | | Prisma cascade (`schema.prisma`) |
| TC-111 | Max 9 bookings FIFO | U | A | `createBooking`, `MAX_USER_BOOKINGS` `bookingService.js:9` |
| TC-112 | FIFO prefers other event | U | A | `findOldestUserBookingExcludingEvent` branch |
| TC-113 | Prune before validation (S1) | U | A | `createBooking` statement order |
| TC-114 | Same-event fallback burns seats (S2) | U | A | `createBooking` → `eventRepository.decrementSeats` |
| TC-115 | Static edit → 403 | A | | `updateEvent` `eventService.js:73` |
| TC-116 | Static delete → 403 | A | | `deleteEvent` `eventService.js:93` |
| TC-117 | Static read-only in admin | C | | `admin/events/page.tsx` "Read-only" branch |
| TC-118 | Event delete cascades | A | | `DELETE /api/events/:id` + cascade |
| TC-119 | Refund ineligible qty 3 | C | | `RefundEligibility` |
| TC-120 | Refund boundary qty 2 | C | | `RefundEligibility` |
| TC-121 | Refund makes no API call | C | | `RefundEligibility` (assert no `/api` request) |
| TC-122 | Bookings newest first | A | | `bookingRepository.findAll` orderBy |
| TC-123 | Events static-first order | A | | `eventRepository.findAll` orderBy |
| TC-124 | Rename keeps old refs | A | | `updateEvent` + `generateUniqueRef` |
| TC-125 | JWT 7-day expiry | U | | `signToken` `authService.js:7` (via `login`) |
| TC-126 | Password hashed | U | A | `authService.register` bcrypt; response omits password |
| TC-200 | Cross-user "Access Denied" | E | A | `getBookingById` `bookingService.js:54` → `BookingDetailPage` `is403` |
| TC-201 | Cross-user by ref → 403 | A | | `getBookingByRef` |
| TC-202 | Booking list isolation | A | | `bookingRepository.findAll where userId` |
| TC-203 | Cross-user cancel (D6 → 404) | A | | `cancelBooking` + `bookingRepository.findById` (scoped) |
| TC-204 | Clear-all only own | A | | `clearAllBookings` `bookingService.js:121` |
| TC-205 | Other's events invisible | A | | `eventRepository.findById/findAll` ownership clause |
| TC-206 | Edit/delete other's event | A | | `updateEvent` / `deleteEvent` → 404 |
| TC-207 | Book other's event | A | | `createBooking` → `eventRepository.findById` |
| TC-208 | Token required | A | | `authMiddleware.js:4` on all routers |
| TC-209 | Invalid/tampered token | U | A | `authMiddleware.js` `jwt.verify` catch |
| TC-210 | Forged userId payload | U | | `authMiddleware.js` |
| TC-211 | Unauth UI redirects | E | | `AuthGuard.tsx:9` |
| TC-212 | Stale token cleared | E | | `useAuth` mount + `client.js` 401 interceptor |
| TC-213 | Mass assignment, event create | A | | `createEvent` explicit payload |
| TC-214 | Mass assignment, event update | A | | `updateEvent` explicit payload |
| TC-215 | Mass assignment, booking | A | | `createBooking` explicit data |
| TC-216 | Stored XSS in event fields | E | | Event title/description rendered on 4 pages |
| TC-217 | Stored XSS in customer fields | C | | `BookingCard`, `BookingDetailPage`, `BookingModal` |
| TC-218 | Injection in search | A | | `eventRepository.findAll` (Prisma parameterised) |
| TC-219 | `javascript:` imageUrl | U | | `eventValidator.js:55` |
| TC-220 | No user enumeration | A | | `authService.login` generic error |
| TC-221 | Back after logout | E | | `AuthGuard` (folded into auth journey) |
| TC-222 | Booking ID enumeration | A | | `getBookingById` |
| TC-300 | Wrong password toast | C | | `login/page.tsx` submit catch |
| TC-301 | Demo-email nudge | C | | `login/page.tsx` `DEMO_EMAILS` |
| TC-302 | Duplicate register (D1) | A | | `authService.register` → `ValidationError` 400 |
| TC-303 | Login error code (D2) | A | | `authService.login` → 400 |
| TC-304 | Login client validation | C | | `login/page.tsx:36` `validate` |
| TC-305 | Passwords don't match | C | | `register/page.tsx:33` |
| TC-306 | Weak password rules | C | | `register/page.tsx` `PASSWORD_RULES` |
| TC-307 | Auth API field validation | U | A | `validateAuth` `authRoutes.js:7` |
| TC-308 | Booking form empty submit | C | | `BookingForm.validate` `events/[id]/page.tsx:88` |
| TC-309 | Booking form invalid fields | C | | `BookingForm.validate` |
| TC-310 | Booking API validation | U | A | `validateCreateBooking` `bookingValidator.js:15` |
| TC-311 | API accepts weak password (D8) | A | | `validateAuth` min 6 |
| TC-312 | Quantity out of range | U | | `bookingValidator.js:38` |
| TC-313 | Insufficient seats | A | | `createBooking` → `InsufficientSeatsError` |
| TC-314 | Book non-existent event | A | | `createBooking` → `NotFoundError` |
| TC-315 | Past event date | U | C | `eventValidator.js:37`; `EventForm.validate:63` |
| TC-316 | Event missing/invalid fields | U | C | `validateCreateEvent`; `EventForm.validate` |
| TC-317 | Phone digit count (S4) | U | | `bookingValidator.js:32` |
| TC-318 | Partial PUT rejected | A | | `eventRoutes` PUT uses `validateCreateEvent` |
| TC-319 | Edit to past date | C | | `EventForm.validate` (edit mode) |
| TC-320 | Booking not found page | C | | `BookingDetailPage` isError branch |
| TC-321 | Event not found page | C | | `EventDetailPage` isError branch |
| TC-322 | Cancel twice | A | | `cancelBooking` → 404 |
| TC-323 | Delete deleted event | C | A | `confirmDelete` rollback; `deleteEvent` 404 |
| TC-324 | Dismiss clear-all confirm | C | | `handleClearAll` `window.confirm` |
| TC-325 | Dismiss cancel/delete dialogs | C | | `ConfirmDialog.jsx` |
| TC-326 | Unknown API route | A | | `app.js` 404 handler |
| TC-400 | Quantity boundaries UI | C | | `BookingForm` `maxQty` |
| TC-401 | Max qty capped by seats | C | | `BookingForm` `Math.min(10, availableSeats)` |
| TC-402 | Book all seats → sold out | A | C | `createBooking`; `soldOut` render |
| TC-403 | 1-seat event | A | | seat math |
| TC-404 | Digit-leading title ref | U | | `randomRef` |
| TC-405 | Leading whitespace title | A | | `eventValidator` trim → `randomRef` |
| TC-406 | Emoji/non-Latin ref (S6) | U | A | `randomRef` `title[0]`; `GET /bookings/ref/:ref` round trip |
| TC-407 | Free event | A | | price 0 path |
| TC-408 | Decimal price display | A | C | `totalPrice`; `fmt_price` rounding in pages |
| TC-409 | 9th vs 10th booking | U | A | `createBooking` `count >= MAX_USER_BOOKINGS` |
| TC-410 | 6th vs 7th event | U | A | `createEvent` `count >= MAX_USER_DYNAMIC_EVENTS` |
| TC-411 | Non-standard city/category (D7) | A | | `eventValidator` (no allow-list) |
| TC-412 | Email normalisation | U | | `bookingValidator.js:26` `normalizeEmail` |
| TC-413 | Name/phone boundaries | U | C | `bookingValidator`; `BookingForm.validate` |
| TC-414 | Date just in future | U | | `eventValidator.js:37` custom |
| TC-415 | Large seats/price | A | | Prisma Int/Decimal limits (needs DB) |
| TC-416 | totalSeats edit (S3) | U | A | `updateEvent` payload omits `availableSeats` |
| TC-417 | Pagination defaults | U | A | `getEvents` / `getBookings` `Number(x) \|\| default` |
| TC-418 | Negative page/limit (S5) | A | | `findAll` skip/take → Prisma error |
| TC-419 | Non-numeric IDs (S5) | A | | `Number('abc')` → Prisma → `errorHandler` |
| TC-420 | Search edge inputs | A | | MySQL collation / `contains` |
| TC-421 | Email case on auth | A | | `userRepository.findByEmail` + collation |
| TC-422 | Concurrent at 9 limit | A | | `createBooking` count/prune race |
| TC-423 | Concurrent last seats | A | | `createBooking` seat check race |
| TC-424 | Double-click confirm | C | | `Button loading={isPending}` |
| TC-425 | Clear all when empty | A | | `clearAllBookings` |
| TC-426 | Book deleted event (stale) | C | | `BookingForm` onError toast |
| TC-427 | Logged-in visits /login | C | | `AuthGuard` `PUBLIC_PATHS` |
| TC-428 | External imageUrl host | C | | `next/image` in `EventDetailPage` |
| TC-500 | Refund spinner 4 s | C | | `RefundEligibility` `setTimeout` (`page.clock`) |
| TC-501 | Events skeletons | C | | `events/page.tsx` isLoading |
| TC-502 | Events error + retry | C | | `events/page.tsx` isError |
| TC-503 | Events empty state | C | | `events/page.tsx` empty branch |
| TC-504 | Sandbox banner > 5 cards | C | | `events/page.tsx:75` |
| TC-505 | Admin events banner | C | | `admin/events/page.tsx` |
| TC-506 | Events pagination 12/page (D5) | C | A | `events/page.tsx:24` `limit: 12`; `Pagination.jsx` |
| TC-507 | Bookings banner missing (D4) | C | | `bookings/page.tsx` (no banner) |
| TC-508 | Bookings empty state | C | | `bookings/page.tsx` |
| TC-509 | Bookings error state | C | | `bookings/page.tsx` |
| TC-510 | Live price summary | C | | `BookingForm` total |
| TC-511 | Seat colour thresholds | C | | `EventCard.SeatsIndicator:26`, detail, admin |
| TC-512 | Featured badge/banner | C | | `EventDetailPage` `isStatic` |
| TC-513 | Edit form toggle/cancel | C | | `EventForm` `isEditing` |
| TC-514 | Admin table total/pagination | C | | `admin/events/page.tsx` |
| TC-515 | Admin "Cancelled" filter empty | C | | `admin/bookings/page.tsx` `STATUS_OPTIONS` |
| TC-516 | Clear-all busy state | C | | `bookings/page.tsx` `clearing` |
| TC-517 | Navbar active/email | C | | `Navbar.jsx` `isActive` |
| TC-518 | Filters persist via URL | C | | `EventFilters.jsx` ↔ `useSearchParams` |
| TC-519 | Cancel dialog copy | C | | `BookingCard`, `BookingDetailPage` `ConfirmDialog` |

---

## 3. Layer Assignments by File (input for `/generate-tests`)

`a`/`c`/`e` suffix = the secondary-layer slice of a TC whose primary is elsewhere.

### 3.1 Unit — `backend/test/unit/` (node:test)

| File | TCs | Function under test |
|---|---|---|
| `bookingRef.test.js` | TC-100, 101, 404, 406 | `randomRef` `bookingService.js:11`; `generateUniqueRef:21` (mock `findByRef` to return a collision 10 times → timestamp fallback still has the right prefix) |
| `bookingService.test.js` | TC-106, 107, 111, 112, 113 (`test.fail`), 114 (`test.fail`), 409 | `createBooking:68` with mocked `bookingRepository`, `eventRepository`, `prisma.booking.create` |
| `eventService.test.js` | TC-108, 109, 410, 416 (`test.fail`), 417 | `createEvent:48`, `updateEvent:73`, `getEvents:23` |
| `authService.test.js` | TC-125, 126 | `register:16`, `login:27` (decode the JWT: `exp − iat === 604800`; stored password matches `/^\$2[ab]\$10\$/`) |
| `authMiddleware.test.js` | TC-209, 210 | `authMiddleware.js:4` with fake `req`/`res` |
| `validators.test.js` | TC-219, 307, 310, 312, 315, 316, 317 (`test.fail`), 412, 413, 414 | `validateCreateBooking`, `validateCreateEvent`, `validateAuth` (table-driven) |

### 3.2 API — `tests/api/`

| File | TCs |
|---|---|
| `auth.api.spec.js` | TC-001a, 002a, 126a, 208, 209a, 220, 302 (D1), 303 (D2), 307a, 311 (D8), 421 |
| `events.api.spec.js` | TC-005, 006, 007, 008, 020a, 021a, 108a, 110, 115, 116, 118, 123, 213, 214, 218, 318, 323a, 410a, 411 (D7), 415, 416a (`test.fail`), 417a, 420, 506a |
| `bookings.api.spec.js` | TC-025, 100a, 102, 103, 104 (D3), 105, 106a, 111a, 112a, 113a (`test.fail`), 122, 124, 310a, 313, 314, 322, 402, 403, 405, 406a, 407, 408, 409a, 425 |
| `security.api.spec.js` | TC-200a, 201, 202, 203 (D6), 204, 205, 206, 207, 215, 222 |
| `robustness.api.spec.js` | TC-326, 418 (`test.fail`), 419 (`test.fail`) |
| `destructive.api.spec.js` `@destructive` (local DB only) | TC-114a (`test.fail`), 422, 423 |

### 3.3 Component — `tests/component/` (Playwright + `page.route` mocks)

| File | TCs | Page or component |
|---|---|---|
| `auth-forms.ct.spec.js` | TC-300, 301, 304, 305, 306, 427 | `login/page.tsx`, `register/page.tsx`, `AuthGuard` |
| `events-list.ct.spec.js` | TC-005c, 501, 502, 503, 504, 506, 518 | `events/page.tsx`, `EventFilters.jsx`, `Pagination.jsx` |
| `event-detail.ct.spec.js` | TC-009, 011, 308, 309, 321, 400, 401, 402c, 408c, 413c, 424, 426, 428, 510, 511, 512 | `events/[id]/page.tsx` (`BookingForm`, `BookingConfirmation`), `EventCard.SeatsIndicator` |
| `bookings-list.ct.spec.js` | TC-016, 324, 507 (D4), 508, 509, 516, 519 | `bookings/page.tsx`, `BookingCard.jsx`, `ConfirmDialog.jsx` |
| `booking-detail.ct.spec.js` | TC-014, 018, 119, 120, 121, 217, 320, 500 | `bookings/[id]/page.tsx` (`RefundEligibility`) |
| `admin-events.ct.spec.js` | TC-020, 021, 117, 315c, 316c, 319, 323, 325, 505, 513, 514 | `admin/events/page.tsx`, `EventForm.jsx` |
| `admin-bookings.ct.spec.js` | TC-022, 023, 515 | `admin/bookings/page.tsx` |
| `navigation.ct.spec.js` | TC-517 | `Navbar.jsx` |

### 3.4 E2E — `tests/` (9 tests)

| File | Test | TCs covered |
|---|---|---|
| `auth-flow.spec.js` | Register → logout → back button blocked → login | TC-001, 003, 221, 002 |
| `auth-flow.spec.js` | Unauthenticated and stale-token redirects | TC-211, 212 |
| `booking-journey.spec.js` | Browse → book static event → ref prefix → View My Bookings → card listed | TC-004, 010, 100e, 024, 013 |
| `event-booking.spec.js` | Create event in Admin UI → book 2 tickets → ref = title letter → seats drop | TC-019, 012, 100e, 102e |
| `booking-management.spec.js` (rewrite) | Cancel from detail → toast → redirect → seats restored | TC-015, 103e |
| `booking-management.spec.js` | Clear all bookings (native confirm) → empty state | TC-017 |
| `booking-management.spec.js` | Refund check on a real 1-ticket booking | TC-018e |
| `cross-user-security.spec.js` | User A books → User B opens `/bookings/:id` → "Access Denied" | TC-200 |
| `xss.spec.js` | Event with script payload rendered on events, detail, admin and booking pages | TC-216 |

---

## 4. Decision Rationale — Contested Assignments

### R1. Booking ref prefix (TC-100) → Unit + API + E2E
The domain skill calls it "a key business rule to validate". `randomRef` (`bookingService.js:11`) is pure, so Unit covers every character class cheaply (letters, lowercase, digits, non-Latin, emoji — TC-101/404/406). API proves the service really passes `event.title` and not something else. E2E keeps one assertion inside the existing booking journeys (no separate test). The existing E2E-only test (old TC-102) is the "pure logic at E2E" anti-pattern.

### R2. FIFO limits (TC-108/111/112/113/114/409/410) → Unit + API, **no E2E**
The interesting behaviour is *which* record is pruned and *in what order* relative to validation. Those are branches in `createBooking:68` and `createEvent:48`. Unit tests with `mock.method` on the repositories assert call order directly (for example, S1: `bookingRepository.delete` must not be called when `eventRepository.findById` returns null). API confirms real DB state with a fresh user. Reaching 10 bookings through the UI is about 10 full booking flows (~2 min), flaky, and proves nothing extra; the UI only shows a static banner (TC-504, Component).

### R3. Input validation (TC-307/310/312/315/316/317/412/413/414/219) → Unit, plus one API contract test per validator
`express-validator` chains can be run directly against a fake `req`, which makes table-driven tests of every field and boundary cost milliseconds. One API test per validator (TC-307a, TC-310a) proves the chain is wired to the route and returns the `{ success:false, error:'Validation failed', details[] }` envelope. Client-side form validation (TC-304/305/306/308/309/315c/316c/319) is Component. **Zero validation at E2E.**

### R4. Seat math (TC-102/103/104/105/402/403) → API (+E2E for 102/103)
`withPersonalSeats` (`eventService.js:6`) depends on a `groupBy` query, so unit-testing it with mocks would only test the mock. API is the lowest layer with real meaning. TC-102/103 also get one E2E assertion each because "seat count reduces / restores" is listed in CLAUDE.md as a key business rule, and the UI reads `availableSeats` through React Query cache invalidation (`useCreateBooking` / `useCancelBooking`). Only E2E catches a stale cache.

### R5. Cross-user access (TC-200) → E2E + API; TC-201–207 → API only
TC-200 needs the full chain: backend 403 → axios interceptor sets `err.status` (`client.js`) → `BookingDetailPage` checks `status === 403` → "Access Denied". A regression in any link breaks it, and only E2E covers the whole chain. The other isolation rules are pure backend contracts, so API only. TC-203 asserts the **current** 404 (D6).

### R6. Auth guard (TC-211/212/221) → E2E
`AuthGuard`, `useAuth` (token in localStorage → `/auth/me`) and the 401 interceptor (`window.location.href = '/login'`) interact through real navigation. Mocking `/auth/me` would hide exactly the bugs these tests exist to catch. They are cheap E2E tests (no login for 211/212) and are folded into 2 tests.

### R7. Stored XSS: TC-216 → E2E, TC-217 → Component
TC-216 must prove that a payload survives the real API (the validator only trims and does not sanitise) and stays inert on 4 different pages. That is a full-stack data path. TC-217 only checks how customer fields render, so mocked data is enough.

### R8. Refund eligibility (TC-018/119/120/121/500) → Component (+1 E2E)
The logic is client-only (`RefundEligibility`, `bookings/[id]/page.tsx:21`) and time-based. Component tests use `page.clock.install()` plus `fastForward(4000)` to check spinner → result in milliseconds, with no real 4-second wait and no `waitForTimeout`. One E2E (TC-018e) remains because the domain lists refund as a key feature and it confirms the real `booking.quantity` reaches the component.

### R9. Filtering and search (TC-005–008, 420) → API; URL wiring (TC-518) → Component
Matching logic lives in `eventRepository.findAll` (the API layer). The frontend only debounces input and syncs it to the URL (`EventFilters.jsx`), which Component tests check by asserting the mocked request's query string. TC-518 was pushed down from E2E: nothing in it needs a real backend.

### R10. Why "Component" = page-level with mocked API (not Playwright CT or RTL)
`RefundEligibility`, `BookingForm`, `BookingConfirmation` and others are **not exported** from their `page.tsx` files, and they depend on `next/navigation`, React Query and the Toast context. Real component mounting would need code extraction and provider wrappers. Page-level tests with `page.route('**/api/**')` isolate the UI from the backend, reuse the existing runner and locators, and follow `playwright-best-practices` §6. If these components are extracted later, the tests can move to `@playwright/experimental-ct-react` unchanged in intent.

### R11. Bookings list and detail rendering (TC-013, TC-014)
Both are E2E today (old TC-001/TC-002). TC-014 (every section and field renders) → **Component**: it is single-page rendering that mocks can drive, including edge data. TC-013 stays E2E but is **folded into the booking journey** as its final assertion, not run as a standalone test.

### R12. Concurrency (TC-422/423) and global side effects (TC-114) → API `@destructive`
Races need `Promise.all` over raw HTTP calls, which only the API layer can produce deterministically. TC-114 permanently decrements a shared static event's seats, so it runs only against a local, reseeded DB and never against the shared remote environment.

### R13. Error responses (TC-302/303/313/314/322/326/418/419) → API
These are HTTP status and message contracts from `errorHandler.js`. How the UI shows them (a toast) is tested once per page in Component (TC-300, TC-426). Testing status codes at E2E would be an anti-pattern.

### R14. Admin event CRUD: TC-019 → E2E; TC-020/021 → Component + API
Creating an event is the start of the user-event booking journey (TC-012), so it stays E2E. Edit pre-fill (`toLocalDT` timezone conversion) and optimistic delete with rollback are UI-state concerns that need controllable responses (for example, a forced 404 for rollback in TC-323), which only mocks can provide.

---

## 5. Anti-Patterns in Existing Tests (`tests/booking-management.spec.js`)

| # | Location | Anti-pattern | Fix |
|---|---|---|---|
| 1 | Whole file | **Ice-cream cone**: 6/6 tests are E2E; no Unit, API or Component tests exist | Implement §3.1–3.3; keep about 9 E2E tests |
| 2 | `:156–168` (old TC-102) | **Pure logic at E2E**: booking-ref format tested only through the browser | Unit `bookingRef.test.js` + API; keep one prefix assertion inside the journey |
| 3 | `:71–86`, `:89–118` (old TC-001/002) | Single-page rendering tested at E2E | TC-014 → Component; TC-013 folded into the journey |
| 4 | `:3` | Hardcoded `BASE_URL` to the **remote production host**, duplicating the config; the best-practices skill says `localhost:3000` | Use `page.goto('/login')` with config `baseURL` from env |
| 5 | `:9–16`, `:56–64` (every test) | **UI-driven setup**: logs in and clears bookings through the UI in every test (~5–8 s overhead each) | API helper: `POST /api/auth/login` → `addInitScript` sets token; `DELETE /api/bookings` for cleanup |
| 6 | `:58` | Non-waiting `isVisible()` right after `goto` while skeletons are showing → takes a different branch depending on timing | Clean up via API (fix 5); never branch on non-waiting visibility checks |
| 7 | All tests | **Shared demo account** `rahulshetty1@gmail.com` on a shared remote env: clear-all can wipe another run's data, and FIFO pruning interferes | Register a unique user per test file through the API |
| 8 | `:27–33` | Non-deterministic data: books "first available" event, which may be static or user-created and changes with DB state | Create a dedicated event through the API with a known title |
| 9 | `:102` | Fragile CSS chain `span.font-mono.font-bold` | Ask devs for `data-testid="booking-ref-badge"`; meanwhile scope by role/text |
| 10 | `:33` | Tag selector `locator('h3')` | `getByRole('heading')` scoped to the card |
| 11 | `:43`, `:138` | Class locator `.confirm-booking-btn` when `#confirm-booking` exists; `:188/191` uses `#confirm-dialog-yes` when `data-testid="confirm-dialog-yes"` exists | `page.locator('#confirm-booking')` / `getByTestId('confirm-dialog-yes')` |
| 12 | `:127–144` | Booking flow copy-pasted instead of reusing `bookEvent()` | Reuse the helper or a POM (`tests/pages/EventDetailPage.js`) |
| 13 | `:104–117` | Weak assertions: checks section headings, not values (quantity, total, email) | Assert field values (now in Component TC-014) |
| 14 | Test titles | **Stale IDs**: old numbering no longer matches `docs/test-scenarios.md` | Rename: old TC-001→TC-013, TC-002→TC-014, TC-006→TC-024, TC-102→TC-100, TC-003→TC-015, TC-004→TC-017 |

What the file does well: `data-testid` first, `filter({ hasText })` scoping, step comments, no `waitForTimeout`, and the dialog handler is registered before the click.

---

## 6. Defense-in-Depth Map (critical rules)

| Rule | Unit | API | Component | E2E |
|---|---|---|---|---|
| Booking ref = title first letter | TC-100/101/404/406 | TC-100a/405/406a | — | TC-100e (×2 journeys) |
| Seat reduce / restore | — | TC-102/103/104/105/402 | TC-401/402c | TC-102e, TC-103e |
| totalPrice = price × qty | TC-106 | TC-106a/407/408 | TC-408c/510 | (journey shows Total) |
| Max 9 bookings FIFO | TC-111/112/113/409 | TC-111a/112a/113a/409a/422 | TC-504 (banner) | — (R2) |
| Max 6 events FIFO | TC-108/109/410 | TC-108a/110/410a | TC-505 | — (R2) |
| Cross-user isolation | — | TC-200a/201–207/222 | TC-320 (error UI) | TC-200 |
| Static immutability | — | TC-115/116/213/214 | TC-117 | — |
| Auth required | TC-209/210 | TC-208/209a | TC-427 | TC-211/212/221 |
| Refund eligibility | — | — (client only) | TC-018/119/120/121/500 | TC-018e |
| Input validation | TC-307/310/312/315/316/317/413/414 | TC-307a/310a | TC-304–309/315c/316c/319 | — (anti-pattern) |

---

## 7. Implementation Priority

| Phase | Work | TCs |
|---|---|---|
| **0. Enablers** | Env-driven `baseURL`/`API_URL`; `tests/helpers/api.js`; export `randomRef`/`generateUniqueRef`; `test:unit` script; component auth fixture (`addInitScript` + `/auth/me` mock) | — |
| **1. API P0** | Security and core rules | TC-102, 103, 108a, 111a, 115, 116, 200a, 201–208, 213–215, 310a, 312, 313 |
| **2. E2E** | Rewrite `booking-management.spec.js` and add the other 4 E2E files (§3.4) | 9 tests |
| **3. Unit** | All 6 unit files | 30 TCs |
| **4. Component P0/P1** | booking-detail, event-detail, events-list, auth-forms | ~35 TCs |
| **5. Remaining** | P2/P3, `test.fail` bug reproductions (S1–S6), discrepancy annotations (D1–D8), `@destructive` suite on local DB | rest |

Raise defects now for S1 (TC-113), S2 (TC-114) and S3 (TC-416). They affect data integrity, and S2 affects other users.
