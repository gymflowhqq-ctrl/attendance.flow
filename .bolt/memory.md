# Project memory

## Product intent & audience

- AcademyFlow: school/academy management app (Classes, Students/Admissions, Sections, Fees, Attendance with verification workflow, archiving). Continued from existing repo `abdulhadii6238-cpu/acadmy..flowwe` (`main`) — not a fresh build.
- Architecture: Vite React frontend + Cloudflare Worker API + D1 database (migrations in repo), token-based auth with Administrator role checks.
- Attendance is used by attendance staff across all classes/sections, including future Grade 9/10.

## Brand personality & voice

- No brand/voice context expressed by the user.

## Visual design & UX direction

- Preserve existing UI overall; follows existing patterns (tabbed page layout, dropdown selectors, submit dialogs with lock/verification hand-off).
- Logout UI pattern (established): prominent red-tinted bordered **Logout** button top-right in the desktop header next to profile (name/role); matching button in the mobile top bar; sidebar sign-out link also retained. Chosen specifically so the control is visible at every screen size — avoid faint ghost-text controls for critical actions.

## Decisions, constraints & rationale

- Do not create new projects, redesign, or rewrite existing features; preserve frontend, Worker, API, auth, and DB integration code. Minimal, credit-conscious changes only.
- Do not modify/delete existing database or production data; no auto-deploys — deploy only on explicit request. No fake/demo classes, students, or data.
- Git blocked in workspace; repo imported via archive download.
- Blank-screen fix (resolved): run Cloudflare Vite plugin only for production builds; dev serves normally with `/api` proxied to the deployed Worker (same-origin `/api` → live backend for Bolt Preview).
- Class/Section "Not Found" fix (resolved): root cause was outdated deployed Worker missing creation routes. Live Worker: `academyflow-api.attendance-flow.workers.dev`. Deploy blocked on missing Cloudflare auth — user must supply a `CLOUDFLARE_API_TOKEN` secret (optionally `CLOUDFLARE_ACCOUNT_ID`); interactive `wrangler login` not feasible in sandbox. On auth: deploy from worker dir keeping Worker name and D1 binding, then verify `POST /api/classes` and `POST /api/class-sections` no longer 404.
- Live DB migrations (incl. `archived` columns) already applied.
- Attendance fix (resolved in code): selectors rewired to live class directory (not enrolled-student-derived); dynamic class + filtered section dropdowns, auto-select first available, roster = active students of exact class+section sorted by roll, refreshed after each admission. Mark All Present, toggles, Quick Entry, Submit with lock, verification workflow operate on selection; History tab lists real sections.
- Auth/logout (latest): reused existing sign-out routine (clears session token + stored user profile, redirects to Login). Worker token versioning prevents reuse of a logged-out token. Logout button added/upgraded in header and mobile top bar per UX pattern above. Typecheck + production build pass. Known preview quirk: dropped-connection error during login in preview proxy — one retry works; not a logout issue.
- Global user instructions exist in `.bolt/prompt` (not duplicated here).

## Open questions & assumptions

- Awaiting Cloudflare API token to deploy updated Worker + verify creation routes.
- User has not yet confirmed the Attendance fix works against live data (multi-class/section selection, new admittees).
- User has not yet confirmed the logout → login flow with real staff credentials in live/preview.
- Full feature set/data model not deeply inspected.