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

## 5. Auto Best ProxyIP (clean-IP health check)
Every clean/proxy IP in Settings → "Clean IPs" is now health-checked automatically on the same cron schedule as the quota reset (step 4) — real TCP connect test, 3s timeout, no new binding needed.
- Results are cached and used to **auto-sort** generated configs: fastest, currently-reachable IPs come first; unreachable ones sink to the bottom (nothing is ever deleted — if a check fails to run, your original list order is used, so this fails safe).
- You can see raw results anytime by calling `/<apiRoute>/api/stats` with your key — new `cleanIpHealth` field: `{ "1.2.3.4": { "ok": true, "ms": 42, "ts": ... } }`.
- If you don't set a Cron Trigger, this feature simply never runs — no breakage, same as before.

## 6. Self-provisioning Cron Trigger (no manual dashboard step)
If you already fill in **cfAccountId + cfApiToken + cfWorkerName** in Settings (the same fields used for Auto-Update), the panel now calls Cloudflare's own API to create/confirm an hourly Cron Trigger (`0 * * * *`) on your Worker automatically, every time you save settings.
- Idempotent: checks existing schedules first, only writes if missing — safe to save settings repeatedly.
- No API token work needed beyond what Auto-Update already requires (the token needs Workers Scripts Edit permission).
- If those three fields are empty, nothing happens automatically — you'd still add the Cron Trigger manually as described in step 4, OR fill in those fields to get it for free.
- Durable Object (`CONN_DO`, step 3) still can't be self-provisioned — Cloudflare's API doesn't support creating DO bindings/migrations remotely, only the dashboard or wrangler can do that one.
