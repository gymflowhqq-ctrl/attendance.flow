# Project memory

## Product intent & audience

- AcademyFlow: school/academy management app (Classes, Students, Sections, Fees, Attendance, archiving). Imported from GitHub repo `abdulhadii6238-cpu/acadmy..flowwe`, `main` branch — user is continuing an existing app, not building fresh.
- Architecture: Vite React frontend + Cloudflare Worker API + D1 database (migrations in repo) with token-based auth and Administrator role checks.

## Brand personality & voice

- No brand/voice context observed yet.

## Visual design & UX direction

- Preserve existing UI as-is; no design direction expressed by the user.

## Decisions, constraints & rationale

- Do not create new projects, redesign, or rewrite existing features; preserve all frontend, Worker, API, auth, and database integration code.
- Do not modify/delete existing database or production data. Do not deploy to Cloudflare automatically — deploys only on explicit user request.
- Keep changes minimal (credit-conscious workflow).
- Git blocked in workspace; imports via repo archive download.
- Blank-screen fix (resolved): Cloudflare Vite plugin made dev mode serve via workerd, unreachable through Bolt Preview proxy. Fix: run plugin only for production builds; dev serves normally with `/api` proxied to the deployed Worker.
- Dev routes same-origin `/api` to the existing deployed Worker — Bolt Preview talks to the live backend.
- **Class/Section "Not Found" fix (resolved):** project code was already correct — frontend paths (`POST /api/classes`, `POST /api/class-sections`), payloads, auth, admin checks, and D1 `DB` binding all matched. Root cause: the deployed Worker is an outdated build missing those creation routes (unauthenticated 404 before auth check = missing route, while later-added fee/archive routes return 401). No code changes needed.
- **Deployment blocked on missing Cloudflare auth (latest state):** user explicitly requested redeploy of the existing Worker. `wrangler whoami` reports not authenticated; no API token in workspace env, no saved Cloudflare credentials. Stopped per user instruction — nothing deployed or modified. Told user the fix: provide a `CLOUDFLARE_API_TOKEN` secret (edit Workers + D1 permissions on the owning account, optionally `CLOUDFLARE_ACCOUNT_ID`); interactive `wrangler login` isn't feasible in sandbox.
- Live Worker URL: `academyflow-api.attendance-flow.workers.dev`. Deploy plan on auth: run existing deploy command from worker directory, keep existing Worker name and D1 binding, then verify `POST /api/classes` and `POST /api/class-sections` no longer return unauthenticated 404.
- Live DB migrations (including `archived` columns) already applied; no new DB or migration changes.
- Health: typecheck and production build pass; login API verified (401 on fake credentials). Real staff credentials needed for actual login.
- Global user instructions exist in `.bolt/prompt` (not duplicated here).

## Open questions & assumptions

- Waiting on user to supply a Cloudflare API token; once present, run deploy + route verification.
- Login page rendering in Preview after blank-screen fix not yet confirmed by user.
- Exact full feature set and data model not yet deeply inspected.