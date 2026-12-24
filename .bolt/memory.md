# Project memory

## Product intent & audience

- AcademyFlow: school/academy management app (Classes, Students/Admissions, Sections, Fees, Attendance with verification workflow, Parent Calls, Reports, Analytics, Settings, archiving). Continued from existing repo `abdulhadii6238-cpu/acadmy..flowwe` (`main`) — not a fresh build.
- Architecture: Vite React frontend + Cloudflare Worker API + D1 database (migrations in repo), token-based auth with three roles: Administrator, Attendance Tracker, Call Centre Operator.
- Attendance is used by attendance staff across all classes/sections, including future Grade 9/10.

## Brand personality & voice

- No brand/voice context expressed by the user.

## Visual design & UX direction

- Preserve existing UI overall; follows existing patterns (tabbed page layout, dropdown selectors, submit dialogs with lock/verification hand-off).
- Logout UI pattern (established): prominent red-tinted bordered **Logout** button top-right in the desktop header next to profile (name/role); matching button in the mobile top bar; sidebar sign-out link also retained. Avoid faint ghost-text controls for critical actions.
- Fee actions: "Mark Paid" on Attendance page; "Verify Payment" flow on Monthly Fees page; paid rows show verifier name + date immediately after save.

## Decisions, constraints & rationale

- Do not create new projects, redesign, or rewrite existing features; preserve frontend, Worker, API, auth, and DB integration. Minimal, credit-conscious changes only. No auto-deploys — deploy only on explicit request. No fake/demo data. Do not modify/delete existing DB or production data. No destructive migrations or DB resets.
- Git blocked in workspace; repo imported via archive download.
- Blank-screen fix (resolved): run Cloudflare Vite plugin only for production builds; dev proxies `/api` to the deployed Worker for Bolt Preview.
- Live Worker: `academyflow-api.attendance-flow.workers.dev`. Deploy blocked on missing Cloudflare auth — user must supply a `CLOUDFLARE_API_TOKEN` secret (optionally `CLOUDFLARE_ACCOUNT_ID`); interactive `wrangler login` not feasible. On deploy: keep Worker name and D1 binding.
- Live DB migrations (incl. `archived` columns) already applied.
- Attendance (resolved): dynamic class + filtered section dropdowns from live data, auto-select first available, roster = active students of exact class+section sorted by roll, refreshed after each admission. Mark All Present, toggles, Quick Entry, transactional submit with DB-level locking; verification has no time gate; only verified-absent creates parent-call jobs (DB trigger cancels pending job if verification is undone).
- Auth/security (verified by QA audit): PBKDF2-hashed passwords only, hashes never returned by APIs, token versioning invalidates logged-out/reset sessions, server-side role re-check on every request, parameterized SQL, generic error responses, CORS locked to configured origin, append-only audit log, no hardcoded data in UI.
- Fees (verified): duplicate-payment guard present in Worker (409 on already-paid fee); Mark as Paid admin-only in UI and API; payment date/verifier recorded; fee generation idempotent; editing blocked on paid records.
- Full end-to-end QA audit (completed): frontend typecheck, Worker typecheck, production build, and 12 live API route probes all passed; no critical bugs found; no code changes made in that pass.
- Global user instructions exist in `.bolt/prompt` (not duplicated here).

## Open questions & assumptions

- Known permissions mismatch (non-critical): Worker allows Attendance Trackers to create/edit students, but UI shows admission/edit buttons to Administrators only. Awaiting user decision on aligning UI vs API.
- Awaiting Cloudflare API token to deploy updated Worker (fee-permission change + creation routes may not be live yet). Until deployed, Attendance Tracker "Mark Paid" may error in production.
- Once deployed: user should test with a real Attendance Tracker account (not Admin) — mark fee paid from Attendance page, confirm status on Monthly Fees.
- User has not yet confirmed the Attendance multi-class/section fix or logout→login flow against live data.