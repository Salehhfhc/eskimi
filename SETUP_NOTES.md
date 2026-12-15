# What changed in this update

## 1. Smart Fragment
Dashboard → settings → new "Smart Fragment" toggle + ISP preset (Hamrah-e-Aval / Irancell / Rightel / Custom).
Adds `&fragment=length,interval` to generated links. No new bindings needed.

## 2. Login brute-force protection
- Panel login now rate-limits to 5 failed attempts per IP per 15 minutes.
- masterKey comparison is now constant-time (timing-attack resistant).
- Requires your existing `IOT_DB` (D1) binding — already optional in your project; if it's not bound, rate-limiting is silently skipped (same as before).

## 3. Real cross-edge device limit (connLimit)
`connLimit` existed before but only limited connections within a single Cloudflare edge instance (in-memory Map), not globally.
To make it a real global limit across all of Cloudflare's edge locations, add a Durable Object binding:

1. Cloudflare dashboard → your Worker → Settings → Bindings → Add → Durable Object
2. Variable name: `CONN_DO`
3. Class name: `ConnTracker` (already exported from worker.js in this update)
4. Save — Cloudflare auto-creates the migration on first deploy.

If you skip this step, connLimit still works exactly like before (best-effort, per-edge) — nothing breaks.

## 4. Auto quota reset
New optional "Reset every N days" field when creating/editing a user. Requires a Cron Trigger to actually fire:

1. Cloudflare dashboard → your Worker → Settings → Triggers → Cron Triggers → Add
2. Suggested schedule: `0 * * * *` (hourly) — the code only resets users whose period has actually elapsed, so hourly is safe and cheap.

Auto-update (if you already use it) keeps working through the same scheduled() handler.
