# Project memory

## Product intent & audience

- AcademyFlow: school/academy management app (Classes, Students/Admissions, Sections, Fees, Attendance with verification workflow, archiving). Continued from existing repo `abdulhadii6238-cpu/acadmy..flowwe` (`main`) — not a fresh build.
- Architecture: Vite React frontend + Cloudflare Worker API + D1 database (migrations in repo), token-based auth with Administrator role checks.
- Attendance is used by attendance staff across all classes/sections, including future Grade 9/10.

## Brand personality & voice

- No brand/voice context expressed by the user.

## Visual design & UX direction

- Preserve existing UI as-is; no design direction expressed. Interactions follow existing patterns (tabbed page layout, dropdown selectors, submit dialogs with lock/verification hand-off).

## Decisions, constraints & rationale

- Do not create new projects, redesign, or rewrite existing features; preserve frontend, Worker, API, auth, and DB integration code. Minimal, credit-conscious changes only.
- Do not modify/delete existing database or production data; no auto-deploys — deploy only on explicit request. No fake/demo classes, students, or data.
- Git blocked in workspace; repo imported via archive download.
- Blank-screen fix (resolved): run Cloudflare Vite plugin only for production builds; dev serves normally with `/api` proxied to the deployed Worker (same-origin `/api` → live backend for Bolt Preview).
- Class/Section "Not Found" fix (resolved): code was correct; root cause was outdated deployed Worker missing creation routes. Live Worker: `academyflow-api.attendance-flow.workers.dev`. Deploy blocked on missing Cloudflare auth — user must supply a `CLOUDFLARE_API_TOKEN` secret (optionally `CLOUDFLARE_ACCOUNT_ID`); interactive `wrangler login` not feasible in sandbox. On auth: deploy from worker dir keeping Worker name and D1 binding, then verify `POST /api/classes` and `POST /api/class-sections` no longer 404.
- Live DB migrations (incl. `archived` columns) already applied.
- **Attendance fix (latest):** Attendance page had derived class/section dropdowns from enrolled students only, with hardcoded `Grade 6`/`A` defaults — empty dropdowns, invisible new classes, missing new admittees. Rewired selectors to the live class directory (same D1 data as Classes page): dynamic class + filtered section selectors, auto-select first available, "Select a class" prompt when empty, roster = active students of exact class+section sorted by roll, refreshed after each admission. Mark All Present, individual toggles, Quick Entry, Submit with lock, and verification workflow all operate on the selection; History tab section filter now lists real sections. No other pages/records touched.
- Health: typecheck and production build pass; login API verified (401 on fake credentials).
- Global user instructions exist in `.bolt/prompt` (not duplicated here).

## Open questions & assumptions

- Awaiting Cloudflare API token to deploy updated Worker + verify creation routes.
- Login page rendering in Preview not yet user-confirmed; real staff credentials needed for live login test.
- User has not yet confirmed the Attendance fix works against live data (esp. multi-class/section selection and new admittees appearing).
- Full feature set/data model not deeply inspected.