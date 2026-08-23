# PRD — Tuition Teacher & Parent Daily-Update App

**Status**: Approved for build
**Repo**: chaudharynishant003/start_practice-

---

## 1. Problem Statement

Working parents come home exhausted and have no fast way to know, on a daily basis: what their child covered in tuition/school today, what homework is pending, what needs revision, and when the next test is. Today this information is scattered across the child's notebooks — parents burn their remaining energy hunting through books instead of actually helping the child study.

**Solution**: Tuition teachers log each day's work per student, per subject — directly from their phone, in seconds, mostly by snapping a photo of the notebook/whiteboard rather than typing. Parents open a link and instantly see today's update, pending homework, what needs revision, and upcoming tests, with the teacher's photos attached.

**The single hardest constraint on this product**: the teacher-side daily logging flow must be fast enough that a teacher with 5–10 students actually does it every day without feeling it's a burden. If logging work is slow or fiddly, the whole product fails regardless of how good the parent dashboard looks. Every teacher-facing design decision is judged against this.

---

## 2. Goals

1. A teacher can log a full day's work across all their students in well under a minute per student.
2. A parent can, without creating any account, open one link and understand in under 10 seconds: what happened today, what's due, what needs revision.
3. The product works for a single independent tuition teacher *and* for a multi-teacher tuition center from day one (multi-tenant), because it is intended to eventually be sold to other tuition centers/teachers (SaaS), not just used internally.
4. Fully usable in Hindi or English, switchable by the user.

## 3. Non-Goals (explicitly out of MVP scope)

- Native mobile app (mobile-friendly responsive web only)
- Parent login/accounts (token-link access only)
- Separate student login (student is a data profile only — see §5)
- Push notifications / WhatsApp / SMS delivery of updates (link-sharing is manual for now)
- Attendance tracking, fees/billing
- Homework "done/not done" tracking or two-way parent↔teacher messaging
- Payments/subscriptions billing flow (product is being built product-first; monetization comes later)
- Cloud deployment/hosting setup — build to run fully locally (Docker Postgres) first; hosting decision deferred
- Offline queueing / poor-network resilience beyond basic upload retry (noted as a future hardening item given the target users are often on patchy mobile data)

---

## 4. Personas & Roles

| Persona | Has login? | What they do |
|---|---|---|
| **Org Owner** | Yes (Teacher account, `role = OWNER`) | The tuition center owner / the teacher who signs up first. Everything a Teacher can do, plus sees all teachers' students in the org and manages org settings. |
| **Teacher** | Yes (Teacher account, `role = TEACHER`) | Manages their own students, logs daily work, generates parent share links. Cannot see other teachers' students in the org (strict per-teacher isolation — only the Owner sees across teachers). |
| **Parent** | No — unique token link | Opens a read-only, per-child dashboard via a link the teacher shares (e.g. over WhatsApp). No account, no password. |
| **Student** | No login | A profile/data-owner only — their subjects, entries, and photos live under their profile, managed entirely by their teacher and viewed entirely by their parent. |

**Signup model**: public, self-serve. Any tuition center can sign up and create its own Organization — this is a SaaS product intended for other tuition centers eventually, so signup must not be invite-only.

---

## 5. Data Model

```
Organization (tuition center)
  ├─ Teacher[]              role: OWNER | TEACHER
  └─ Student[]

Teacher
  ├─ belongs to Organization
  ├─ owns Student[] (the students they personally teach)
  └─ authors Entry[]

Student
  ├─ belongs to Organization + owning Teacher
  ├─ has Subject[]           configured once per student (see §6.3)
  ├─ has Entry[]              the daily work log
  └─ has ParentAccessToken[]  one or more share links (e.g. separate "Mom"/"Dad" links)

Subject
  ├─ belongs to Student
  ├─ name (e.g. "Math", "Science", "Hindi", "English", custom)
  ├─ color / sortOrder (for tab display)
  └─ has Entry[]

Entry                        — one "unit of today's work" for one subject
  ├─ belongs to Student, Subject, authored by Teacher
  ├─ type: CLASSWORK | HOMEWORK | TEST | REVISION
  ├─ entryDate, dueDate (dueDate shown/used for HOMEWORK & TEST)
  ├─ caption (short optional text — the flow is photo-first, typing is optional)
  └─ has EntryPhoto[]         one or more photos per entry

EntryPhoto
  ├─ belongs to Entry
  └─ url (stored locally under /storage for now — see §9)

ParentAccessToken
  ├─ belongs to Student
  ├─ token (long random string, e.g. nanoid 21+ chars)
  ├─ label (optional, e.g. "Mom")
  ├─ isActive / revokedAt      regenerating revokes the old token, issues a new one, keeps history
  └─ lastAccessedAt
```

Every teacher-side query is scoped by `orgId`; `TEACHER`-role queries are additionally scoped by `teacherId` (they only see their own students), `OWNER`-role queries are scoped by `orgId` only (see all students in the org).

---

## 6. Functional Requirements by Module

### 6.1 Authentication & Onboarding
- **Sign up** (`/signup`): tuition center name + owner's name/email/password → creates `Organization` + first `Teacher` (`role=OWNER`) in one step. Public, no invite required.
- **Log in / Log out** (`/login`): email + password, session via httpOnly cookie.
- **Invite a co-teacher** (Owner only): Owner adds a teacher by email/name; teacher gets a set-password link. (Needed because "multiple teachers per center" is core scope — without this, a center can never actually have more than one teacher account.)
- Password reset flow (basic: email a reset link).

### 6.2 Organization/Owner Settings
- Org profile (center name, contact info).
- Teacher list management (Owner sees all teachers in the org, can deactivate one).
- Org-wide view of all students across all teachers (Owner only).

### 6.3 Student Roster Management
- **Add Student**: name, grade/class, parent name, parent phone (for sharing the link) → on creation, teacher configures the student's **Subjects** (pick from common presets — Math, Science, English, Hindi, Social Studies — and/or add custom subjects). This subject list is what drives the fast daily-entry tabs, so it's set up once, up front.
- **Edit Student**: update details, add/remove/reorder subjects at any time.
- **Share Link**: each student has one or more parent access links; teacher can copy the link, view a QR code (handy for handing a phone to a parent at pickup), or regenerate (revokes old link).
- **Archive/Delete Student**: soft-delete (keep history, hide from active roster).

### 6.4 Daily Work Capture — "Add Today's Work" (the core, must-be-fast flow)

This is the flow the whole product's success depends on. Target: a teacher can log one subject for one student in ~3 taps and under 15–20 seconds.

**Step 1 — Entry point.** A prominent, always-visible primary action ("+ Add Today's Work") on the Teacher dashboard and in a persistent bottom nav bar on mobile.

**Step 2 — Pick student(s).** Grid of student cards (photo/initial avatar + name), tappable, searchable if the roster is long. Supports **multi-select** — a teacher who teaches the same lesson to several students at once (common in group tuition) can select multiple students and log the same subject/entry to all of them in one pass, instead of repeating the whole flow per student.

**Step 3 — Pick subject.** Horizontal tab strip of that student's pre-configured subjects (from §6.3), e.g. `Math | Science | English | +`. Tabs already logged today show a checkmark badge so the teacher can see at a glance what's left.

**Step 4 — Capture.** Tapping a subject tab opens the device camera immediately (`<input type="file" capture="environment">` for MVP — reliable across Android/iOS browsers without building a custom camera UI). Teacher photographs the notebook/whiteboard/homework diary page. Multiple photos can be added to the same entry (e.g., 2 pages) before saving.

**Step 5 — Quick tag & save.** After capture: a lightweight bottom sheet with:
  - Entry type chips: **Class Work** (default) / **Homework** / **Test** / **Revision**
  - Due date picker (auto-shown only when Homework or Test is selected)
  - Optional one-line caption (typing is never required — photo is the primary content)
  - **Save** — entry is created instantly, appears immediately on the parent dashboard.

**Step 6 — Repeat or finish.** After saving, teacher lands back on the subject tab strip (now showing the checkmark for that subject) to continue with the next subject, or back to the student picker for the next student. A running counter ("3 of 5 students done today") gives a sense of progress.

### 6.5 Entry Management
- Per-student **Timeline** (`/students/[id]`): reverse-chronological, grouped by date, shows subject, type, caption, photo thumbnails.
- Edit an entry (fix subject/type/caption, add/remove a photo) or delete it.
- Filter timeline by subject or entry type.

### 6.6 Parent Dashboard (`/p/[token]`, public, read-only, no login)
- Header: student name + tuition center/teacher name, language toggle.
- **Today's Update** — everything logged today, grouped by subject, photos visible/tappable to zoom fullscreen.
- **Pending Homework** — HOMEWORK entries, nearest due date first.
- **Upcoming Tests** — TEST entries, nearest due date first, visually distinct/urgent styling.
- **Needs Revision** — REVISION entries, most recent first.
- Full date-grouped history below (paginated/"load more").
- No edit controls, no way to navigate to other students or any teacher-side data.

### 6.7 Localization
- Hindi + English, toggle available on both teacher and parent UI (`next-intl`). Default English. Teacher's choice persists on their session; parent's choice persists in that browser only (no account to store it against).

---

## 7. Screen Inventory

| # | Screen | Persona | Purpose |
|---|---|---|---|
| 1 | `/signup` | Owner | Create org + first teacher account |
| 2 | `/login` | Teacher/Owner | Sign in |
| 3 | `/dashboard` | Teacher/Owner | Overview, "Add Today's Work" CTA, today's progress |
| 4 | `/students` | Teacher/Owner | Roster list, add student, share-link actions |
| 5 | `/students/new` | Teacher/Owner | Add student + configure subjects |
| 6 | `/students/[id]` | Teacher/Owner | Student profile, subject config, entry timeline, share link/QR |
| 7 | `/entries/add` (student picker → subject tabs → camera → tag/save) | Teacher | The core fast-logging flow (§6.4) |
| 8 | `/org/settings` | Owner | Org profile, teacher list, invite teacher |
| 9 | `/p/[token]` | Parent | Read-only child dashboard (§6.6) |
| 10 | `/forgot-password`, `/reset-password` | Teacher/Owner | Password reset |

---

## 8. Non-Functional Requirements

- **Speed of daily logging is the #1 UX metric** — every added tap/field in the Step 2–5 flow needs explicit justification.
- **Mobile-first responsive** — teachers will mostly use this on a phone between/after classes; parents almost entirely on a phone.
- **Multi-tenant data isolation** — an org must never see another org's data; a Teacher must never see another Teacher's students (except the Owner, by design).
- **Parent token security**: long random token (nanoid/UUID, 21+ chars), resolves to exactly one student, revocable/regenerable without losing history, stateless (no session created), `Referrer-Policy: no-referrer` on the parent route, no write endpoint ever accepts a token as auth.
- **Photo storage**: stored behind a small storage abstraction (`lib/storage.ts`) so local-disk storage (used now, since hosting is undecided) can later be swapped for S3/Supabase/Cloudinary without touching feature code.
- **Accessibility**: adequate tap-target sizes (camera-first flow is used one-handed, often quickly), sufficient color contrast, labelled form fields.

---

## 9. Tech Stack

- **Next.js 14+ (App Router, TypeScript)** — one codebase for UI + API routes.
- **Tailwind CSS** — fast responsive/mobile-first styling.
- **Postgres + Prisma** — relational fit for org→teacher→student→subject→entry; local dev via **Docker Compose** (no cloud DB decision yet — deployment target deferred until the user has run it locally).
- **Teacher/Owner auth**: custom session auth — bcrypt password hashing, `jose`-signed JWT in an httpOnly cookie. Public self-serve signup.
- **Parent access**: no auth — opaque token resolved server-side to a single student.
- **Photo capture**: native device camera via `<input type="file" capture>` — no custom camera UI needed for MVP.
- **File storage**: local filesystem under a git-ignored `storage/` directory for now, behind a storage abstraction for an easy later swap.
- **i18n**: `next-intl`, Hindi + English.
- **Validation**: Zod on all API routes/forms.

---

## 10. MVP Build Order

1. Scaffold (Next.js/TS/Tailwind/ESLint) + `docker-compose.yml` for local Postgres.
2. Prisma schema (§5) + migrations + seed data.
3. i18n scaffolding (`next-intl`, `en`/`hi` message files, toggle component).
4. Auth: signup (org+owner), login/logout, teacher invite, `middleware.ts` route guarding.
5. Student roster CRUD + Subject configuration.
6. **"Add Today's Work" flow** (§6.4) — the core feature, built and hardened for speed before anything else gets polish.
7. Entry timeline (view/edit/delete) on the student profile.
8. Share-link generation/regeneration + QR display.
9. Parent dashboard (`/p/[token]`).
10. Org/Owner settings screen.
11. Polish: empty/loading/error states, responsive QA, accessibility pass.

## 11. Confirmed Decisions

- **Teacher visibility**: strict per-teacher isolation. A Teacher only ever sees their own students; only the Owner sees all teachers' students across the org.
- **Default subjects preset** (shown when adding a student, teacher can still add custom ones): Math, Science, English, Hindi, Social Studies.

## 11a. Remaining Open Question

- Any cap on photos per entry, or per-org storage size, worth enforcing early to avoid runaway local disk usage during local dev? (No hard requirement yet — flag if it becomes a problem during build.)

## 12. Success Metrics (post-launch)

- % of active students with at least one entry logged on a given school day (daily logging adoption).
- Median time from tapping "Add Today's Work" to save, per subject (target: under 20s).
- % of generated parent links opened within 24 hours of an entry being added.
- Weekly-active teachers vs. registered teachers (retention proxy).

---

## 13. Verification Plan

1. `docker compose up -d` starts local Postgres; `npm run dev` boots cleanly; `npx prisma migrate dev` applies schema.
2. Sign up (creates Org + Owner) → add a second teacher via invite → confirm both can log in and only see their own students; Owner sees both.
3. Add a student, configure subjects → confirm they appear as tabs in the "Add Today's Work" flow.
4. Run the full daily-logging flow end to end: student picker → multi-select 2 students → subject tab → camera capture (use a test image) → tag as Homework with a due date → save → confirm it appears in both students' timelines and both are marked "done" for that subject today.
5. Open the parent link in an incognito window → confirm Today's Update, Pending Homework, Upcoming Tests, Needs Revision sections render correctly with the photo visible and zoomable, and no edit controls are present.
6. Toggle Hindi ↔ English on both teacher and parent views → confirm all visible text switches and persists on reload.
7. Regenerate a share link → old link stops resolving, new one works.
8. Resize to a ~375px mobile viewport for both teacher and parent flows → no horizontal scroll, camera-capture flow usable one-handed.
9. Confirm full tenant isolation: a second org's teacher can never fetch the first org's students/entries via the API.
