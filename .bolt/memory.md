# Project memory

## Product intent & audience

- AcademyFlow: school/academy management app (Classes, Students/Admissions, Sections, Fees, Attendance with verification workflow, archiving). Continued from existing repo `abdulhadii6238-cpu/acadmy..flowwe` (`main`) — not a fresh build.
- Architecture: Vite React frontend + Cloudflare Worker API + D1 database (migrations in repo), token-based auth with Administrator role checks.
- Attendance is used by attendance staff across all classes/sections, including future Grade 9/10.

## Brand personality & voice

- No brand/voice context expressed by the user.

## Visual design & UX direction

- Preserve existing UI overall; follows existing patterns (tabbed page layout, dropdown selectors, submit dialogs with lock/verification hand-off).
- Logout UI pattern (established): prominent red-tinted bordered **Logout** button top-right in the desktop header next to profile (name/role); matching button in the mobile top bar; sidebar sign-out link also retained. Avoid faint ghost-text controls for critical actions.
- Fee actions: "Mark Paid" on Attendance page; "Verify Payment" flow on Monthly Fees page; paid rows show verifier name + date immediately after save.

## Decisions, constraints & rationale

- Do not create new projects, redesign, or rewrite existing features; preserve frontend, Worker, API, auth, and DB integration. Minimal, credit-conscious changes only. No auto-deploys — deploy only on explicit request. No fake/demo data. Do not modify/delete existing DB or production data.
- Git blocked in workspace; repo imported via archive download.
- Blank-screen fix (resolved): run Cloudflare Vite plugin only for production builds; dev proxies `/api` to the deployed Worker for Bolt Preview.
- Class/Section "Not Found" fix (resolved): outdated deployed Worker lacked creation routes. Live Worker: `academyflow-api.attendance-flow.workers.dev`. Deploy blocked on missing Cloudflare auth — user must supply a `CLOUDFLARE_API_TOKEN` secret (optionally `CLOUDFLARE_ACCOUNT_ID`); interactive `wrangler login` not feasible. On deploy: keep Worker name and D1 binding, verify `POST /api/classes` and `POST /api/class-sections` no longer 404.
- Live DB migrations (incl. `archived` columns) already applied.
- Attendance fix (resolved in code): selectors use live class directory; dynamic class + filtered section dropdowns, auto-select first available, roster = active students of exact class+section sorted by roll, refreshed after each admission. Mark All Present, toggles, Quick Entry, Submit with lock, verification workflow; History tab lists real sections.
- Auth/logout (resolved): existing sign-out routine (clears token + stored profile, redirects to Login); Worker token versioning invalidates logged-out tokens. Known preview quirk: dropped-connection error on login — one retry works.
- Fee payment by Attendance Tracker (resolved in code, pending deploy): fee "mark as paid" endpoint now accepts Attendance Tracker in addition to Administrator; rejects duplicate payment on already-paid fee. Payment date/time + verifying staff member recorded on fee record and in audit log. Frontend: "Mark Paid" button on Attendance page and "Verify Payment" on Monthly Fees show for Attendance Tracker; Call Centre Operators remain read-only. Fee generation/editing stays Administrator-only; no other role permissions touched. Typecheck + production build pass.
- Global user instructions exist in `.bolt/prompt` (not duplicated here).

## Open questions & assumptions

- Awaiting Cloudflare API token to deploy updated Worker (fee-permission change + creation routes). Until deployed, Attendance Tracker "Mark Paid" will error in live use.
- Once deployed: user should test with a real Attendance Tracker account (not Admin) — mark fee paid from Attendance page, confirm status on Monthly Fees.
- User has not yet confirmed the Attendance multi-class/section fix or logout→login flow against live data.
- Full feature set/data model not deeply inspected.