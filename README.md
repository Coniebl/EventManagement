# Book&Go — Event Registration with QR Check-in

A full-stack **Event Registration & QR Check-in** web application built for the Intern Activity.

Attendees browse free upcoming Cebu events without creating an account, register or join the waitlist, receive a mobile-friendly HMAC-signed QR ticket pass, and look up or cancel their registration anytime. Organizers and door staff sign in to the **Book&Go Admin Console** to manage events, inspect registrations, promote waitlists, export formatted Excel/CSV spreadsheets, review the audit log, and scan QR codes at the door with a live camera or manual/USB input.

---

## Level Reached

**Level 3 · Advanced** (All Level 1, Level 2, and all 6 Level 3 features completed)

- **Live Deployed URL (HTTPS):** https://event-management-two-rust.vercel.app/
- **Repository:** `https://github.com/Coniebl/EventManagement`

---

## Tech Stack

- **Framework:** Next.js 16 (App Router, Route Handlers, Proxy), React 19, TypeScript
- **Styling:** Tailwind CSS v4 with Light & Dark Mode toggle
- **Database:** Supabase (PostgreSQL with Row Level Security + `SECURITY DEFINER` transactional RPC functions)
- **Authentication & Security:** `bcryptjs` password hashing (10 rounds), HMAC-SHA256 signed HTTP-only session cookies, HMAC-SHA256 signed ticket codes, sliding-window API rate limiting
- **QR Code Generation & Scanning:** `qrcode` (QR generation), native `BarcodeDetector` + downscaled `jsqr` with `getUserMedia` (fast live camera scanning)
- **Spreadsheet Export:** `exceljs` (styled `.xlsx` export; plain `.csv` also available via `?format=csv`)
- **Email Sandbox:** Mailtrap SMTP via `nodemailer` (also supports Resend API and Ethereal sandbox)
- **Time Zone:** Cebu Local Time (`Asia/Manila`, UTC+8) in 12-hour AM/PM format

---

## Demo Staff Logins

Seeded via `supabase/seed.sql` (passwords stored as `bcryptjs` hashes, never plain text):

| Role | Username | Password | Permissions |
| --- | --- | --- | --- |
| **Organizer** | `organizer` | `Organizer123!` | Full admin access: create, edit, publish, close, and delete closed events; view/search/cancel attendees; promote waitlist; check in & undo check-in; export Excel/CSV; view audit log |
| **Door Staff** | `doorstaff` | `DoorStaff123!` | QR check-in scanner (camera + manual/USB), undo check-in, read-only dashboard/events/attendees/audit log, export Excel/CSV (blocked with `403 Forbidden` from creating/editing/deleting events, cancelling registrations, or promoting waitlists) |

---

## Setup & Run Commands

### 1. Clone and Install

```bash
git clone https://github.com/Coniebl/EventManagement.git
cd EventManagement
npm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env.local` and fill in your Supabase, signing secret, and Mailtrap sandbox values (never commit `.env.local`):

```bash
cp .env.example .env.local
```

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project-ref.supabase.co
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_your_key_here
SESSION_SECRET=replace-with-long-random-session-secret
QR_HMAC_SECRET=replace-with-long-random-qr-hmac-secret
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Mailtrap Sandbox SMTP (Level 3 Email Confirmation)
EMAIL_FROM=Book&Go Cebu <noreply@bookandgo.local>
SMTP_HOST=sandbox.smtp.mailtrap.io
SMTP_PORT=587
SMTP_USER=your_mailtrap_user
SMTP_PASS=your_mailtrap_pass
```

### 3. Run Locally

```bash
npm run dev
```

Other available scripts:

```bash
npm run lint     # ESLint check
npm run build    # Production build
npm run start    # Start production server
```

Open [http://localhost:3000](http://localhost:3000):
- **Attendee Portal (No sign-in required):** `/` (Events), `/events/[id]` (Event details & Registration), `/ticket` (Find My Ticket & Self-Cancel)
- **Staff Admin Portal (Sign-in required):** `/staff/login` → `/staff` (Dashboard), `/staff/events`, `/staff/attendees`, `/staff/checkin`, `/staff/audit`

---

## How to Load Seed Data

1. Open your **Supabase Dashboard → SQL Editor**.
2. Run [`supabase/schema.sql`](./supabase/schema.sql) first to create all tables, indexes, Row Level Security policies, and transactional RPC functions.
3. Run [`supabase/seed.sql`](./supabase/seed.sql) second to seed:
   - Both demo staff accounts (`organizer` and `doorstaff`)
   - **Cebu Dev Meetup 2026** (`Ayala Center Cebu, Function Room 2`, capacity `30`, today in Cebu time, 6 pre-registered attendees)
   - **Cebu Cloud & AI Workshop 2026** (`IT Park, Skyrise 4B, Cebu City`, capacity `3`, **FULL** with 3 confirmed + 1 waitlisted, today in Cebu time)
   - **Next.js & Supabase Clinic** (upcoming event, capacity `25`)
   - **Cebu Tech Kickoff 2026** (past event, auto-closed)
   - **Cebu Design Systems Night (Draft)** (draft event, hidden from attendees)

To wipe test data while keeping staff logins intact:

```sql
truncate table public.registrations, public.events, public.audit_logs restart identity cascade;
```

---

## Data Model

| Table | Key Columns |
| --- | --- |
| `events` | `id`, `title`, `description`, `venue`, `starts_at`, `ends_at`, `capacity`, `status` (`draft`/`published`/`closed`), `created_at`, `updated_at` |
| `registrations` | `id`, `event_id`, `full_name`, `email`, `mobile`, `ticket_code` (unique), `status` (`confirmed`/`checked_in`/`waitlisted`/`cancelled`), `registered_at`, `checked_in_at`, `checked_in_by`, `undone_at`, `undone_by`, `cancelled_at` |
| `staff_users` | `id`, `name`, `username` (unique), `password_hash`, `role` (`organizer`/`door_staff`), `created_at` |
| `audit_logs` | `id`, `staff_user_id`, `staff_name`, `action`, `target_id`, `details` (`jsonb`), `created_at` |

### Rules, Race-Condition Locking & QR Security
- **One active email per event:** Enforced by partial unique index `registrations_one_active_email_per_event` on `(event_id, lower(email)) WHERE status <> 'cancelled'`, allowing re-registration after cancellation.
- **Last-spot race condition (`rpc_register_attendee`):** Locks the target event row with `SELECT ... FROM events WHERE id = p_event_id FOR UPDATE` inside a PostgreSQL transaction so concurrent requests for the final seat serialize cleanly — only one gets `confirmed` and the other goes to `waitlisted`.
- **Concurrent check-in race condition (`rpc_checkin_ticket`):** Locks the registration row with `SELECT ... FROM registrations ... FOR UPDATE` so two simultaneous scans never both succeed; the second immediately returns yellow **"Already checked in"** with the first check-in time.
- **HMAC-signed QR codes & rate limiting:** Ticket codes use `crypto.randomBytes` + `HMAC-SHA256` (`PREFIX-8RANDOM-4HMAC`). Sequential or tampered codes fail signature verification before querying the database. Sliding-window rate limiting protects lookup, cancel, login, and check-in endpoints.

---

## Completed Features

### Level 1 · Core
- Upcoming events list with Cebu local time (12-hour AM/PM), venue, live spots left (`X of Y spots left`), and automatic hiding of ended events.
- Event details page with description, disabled `Register` button when full, and registration form with separate First Name / Last Name, email, and 11-digit Philippine mobile (`09XXXXXXXXX`) validation + inline field errors.
- Duplicate active email blocking and atomic server-side capacity checks.
- Mobile-first / desktop side-by-side QR ticket pass, save-code reminder before exiting, automatic clearing of ticket state on navigation away, and secure ticket lookup (`ticket code + email/mobile`) showing `"Ticket not found"` with zero details on mismatch.
- Staff sign-in with `bcryptjs` hashed passwords and server-side route protection (`proxy.ts` + `requireStaffPage` + API route guards).
- Door check-in screen with color + icon + text results (Green **Checked in**, Yellow **Already checked in + time**, Red **Invalid ticket**).
- Attendee list with `registered / capacity` and `checked in / registered` totals, search by name/code/email, status filter, status sorting, and 10-row pagination.

### Level 2 · Intermediate
- Event management (Create, Edit, Draft, Published, Closed, plus Organizer-only Delete for Closed events) with custom themed calendar & 12-hour time pickers, validation (`ends_at > starts_at`, `capacity >= 1`, cannot lower capacity below active registrations), auto-closing of past events, and auto-reopening when extended.
- Full-event waitlist with live position (`#N on the waitlist`), `"On waitlist — not confirmed"` scan status, and Organizer **Promote #1**.
- Attendee self-cancellation from `/ticket` and Organizer cancellation (with confirmation modal); blocked if already checked in; frees 1 spot and scans as `"Cancelled"`.
- Staff Dashboard with per-event capacity, confirmed, checked in, waitlisted, cancelled, no-shows (shown after event starts), inline status filter, and 10-row pagination.
- Live door check-in counter and Undo check-in (records who undid it and when).
- Styled Excel (`.xlsx`) attendee export (`<EventName>-attendees.xlsx` with uppercase bold title, event date/venue/export details, ocean-blue headers, equal column widths) plus plain `.csv` export (`?format=csv`).

### Level 3 · Advanced
- Fast live camera QR scanner (native `BarcodeDetector` + downscaled center-cropped `jsQR` fallback) with 2-second result pause and automatic reset + manual/USB code fallback.
- PostgreSQL `FOR UPDATE` row-level locking for last-spot registration and concurrent check-in.
- HMAC-SHA256 signed QR ticket codes + endpoint rate limiting.
- Registration and waitlist-promotion emails with embedded QR code image and online ticket link via Mailtrap Sandbox SMTP.
- Organizer vs. Door Staff role-based access control (`403 Forbidden` enforced on server) + Audit Log with Cebu date calendar filter and 10-row pagination.
- HTTPS deployment on Vercel + Light & Dark mode toggle.

---

## Known Limitations

1. **In-memory rate limiting:** `lib/rate-limit.ts` tracks request counts per server instance; on multi-instance serverless platforms, a production system would use a shared store such as Redis/Upstash.
2. **Sandbox email delivery:** Outgoing emails are routed to a Mailtrap Sandbox inbox (per Level 3 #15) rather than real Gmail/Outlook addresses, since production delivery requires verifying a custom domain (SPF/DKIM/DMARC).
3. **SQL-seeded staff accounts:** Demo staff accounts (`organizer` and `doorstaff`) are managed via SQL (`supabase/seed.sql`); there is no separate UI screen for creating or deleting staff users.
4. **Camera scanning requires HTTPS and camera permission:** Mobile browsers block camera access on plain `http://` LAN IPs (works over HTTPS on Vercel; manual/USB code entry always works as a fallback).
5. **Action-based / manual refresh across devices:** Door counters refresh immediately after each scan on the active device and via **Refresh** on the dashboard rather than pushing live WebSocket updates across multiple browsers simultaneously.
6. **Free, single-day events only:** Payments and recurring/multi-day schedules are out of scope per the activity rules.

---

## Acceptance Checklist

### Level 1 · Core

| # | Check | Result |
| --- | --- | --- |
| 1 | Register for Cebu Dev Meetup 2026 on a phone-sized screen and see a ticket with a QR code. | Pass |
| 2 | Scan the QR with any phone QR app: it shows the same ticket code. | Pass |
| 3 | Refresh the browser, then find the ticket again with ticket code + email. | Pass |
| 4 | A wrong ticket code or wrong email shows "Ticket not found" and no details. | Pass |
| 5 | Register the same email twice for one event: the second attempt is blocked. | Pass |
| 6 | Submit the form with a bad email and a 10-digit mobile number: both show errors. | Pass |
| 7 | Open the seeded full event: it shows "Full" and the Register button is disabled. | Pass |
| 8 | Open a staff page while signed out: you are sent to the sign-in page. | Pass |
| 9 | Check in a valid ticket: green "Checked in" with the name. | Pass |
| 10 | Check in the same ticket again: yellow "Already checked in" with the first time. | Pass |
| 11 | Enter a made-up code, and a real code from a different event: both show "Invalid ticket". | Pass |
| 12 | The attendee list shows correct registered and checked-in totals. | Pass |

### Level 2 · Intermediate

| # | Check | Result |
| --- | --- | --- |
| 1 | Create a Draft event: attendees cannot see it. Publish it: it appears. | Pass |
| 2 | Try to save an event whose end time is before its start time: blocked. | Pass |
| 3 | Try to lower capacity below the number registered: blocked with a message. | Pass |
| 4 | Fill an event, then join the waitlist and see your position. | Pass |
| 5 | Scan a waitlisted ticket: "On waitlist — not confirmed". | Pass |
| 6 | Cancel one confirmed registration: spots left goes up by 1; scanning it shows "Cancelled". | Pass |
| 7 | Promote the first waitlisted person: they now check in successfully. | Pass |
| 8 | Try to cancel a checked-in registration: blocked. | Pass |
| 9 | Undo a check-in: the ticket can be checked in again, and the undo is recorded. | Pass |
| 10 | Dashboard counts match the attendee list. Export opens correctly in Excel. | Pass |

### Level 3 · Advanced

| # | Check | Result |
| --- | --- | --- |
| 1 | Scan a ticket from another phone's screen with the camera: correct result, then ready for the next scan. | Pass |
| 2 | Two browsers register for the last spot at the same moment: only one gets it. | Pass |
| 3 | Two devices check in the same ticket at the same moment: only one says "Checked in". | Pass |
| 4 | Guess a sequential or edited ticket code: never valid. | Pass |
| 5 | Registration and waitlist-promotion emails arrive in the sandbox inbox with the QR or ticket link. | Pass |
| 6 | Door staff cannot create or edit events; Organizer can. | Pass |
| 7 | The deployed link works on a phone over HTTPS, including the camera. | Pass |
