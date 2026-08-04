# Inbox Zero Deployment on `klaim-emails` (37.27.1.23) — Design

**Date:** 2026-08-04
**Status:** Approved (pending final spec review)

## Context

Deploy this fork of Inbox Zero (currently at upstream head `1aab74dec`) to the
Hetzner server `klaim-emails` (37.27.1.23, Ubuntu, 8 GB RAM, tailnet
`tail4e09e.ts.net`). The server already runs production services that must not
be disturbed:

- `inbox-sync` (systemd + Docker): archives Karim's mailbox to
  `/var/lib/klaim/emails` via Microsoft Graph app-only credentials
  (`/opt/klaim/inbox-sync/inbox-sync.env`).
- `email-rlm-postgres-1`: pgvector Postgres 17 bound to the Tailscale IP
  `100.82.68.24:5432`.

Disk is ~85% full (23 G free) due to the EML archive; the owner will grow the
volume, so disk is noted but not a design constraint. The end user of Inbox
Zero is Karim (his Microsoft mailbox — the same mailbox `inbox-sync`
archives). Karim's laptop is already on the tailnet. Karim performs the OAuth
login himself at a designated checkpoint.

Decisions made during brainstorming:

- **Access:** Tailscale-only. No public app exposure, no domain.
- **Mail provider:** Microsoft/Outlook, using an **existing** Entra app
  registration (owner supplies client ID / secret / tenant ID).
- **LLM:** Google Gemini via API key (`DEFAULT_LLMS=google:gemini-3-flash`).
- **Email history:** the local EML archive is *not* an input. Inbox Zero has no
  EML import path and stores only message metadata in its DB; it reads mail
  live from the Graph API.

## Goals

1. Karim can use Inbox Zero at `https://klaim-emails.tail4e09e.ts.net` with
   real-time AI processing of incoming mail.
2. Zero impact on `inbox-sync`, the klaim Postgres, and the EML archive.
3. Minimal public surface: only the Graph webhook endpoint, path-limited.
4. Fully removable (documented rollback restores the server to today's state).

## Non-goals

- Importing/reusing the EML archive.
- Google/Gmail login, billing/premium flows, public domain + reverse proxy.
- Automatic image upgrades (pinned tag; upgrades are a deliberate manual step).

## Architecture

One compose stack in `/opt/inbox-zero/` (deploy-specific `docker-compose.yml`
adapted from the repo's, plus `.env`, mode 600). Isolated Docker network. All
services `restart: always`; Docker handles reboots — no new systemd units.

| Service | Image | Host binding |
|---|---|---|
| web | `ghcr.io/elie222/inbox-zero:1aab74d` (pinned; ghcr uses 7-char sha tags) | `127.0.0.1:3000` |
| db | `postgres:16` | `127.0.0.1:5433` |
| redis | `redis:7` | `127.0.0.1:6380` |
| serverless-redis-http | `hiett/serverless-redis-http:latest` | `127.0.0.1:8079` |
| cron | `alpine` curl loop (from repo compose) | none |

- Pinned tag + no `pull_policy: always`: the deployment never self-updates.
- `QUEUE_BACKEND=internal` → no worker container, no `REDIS_URL` needed.
- Our Postgres on host port **5433** (localhost-only) so it can never be
  confused with the klaim pgvector DB on 5432 (Tailscale IP).
- New named Docker volumes only. `/var/lib/klaim/emails` is never referenced.
- Web container runs Prisma migrations at startup (built into the image
  entrypoint) — no manual migration step.
- The repo compose mounts one volume for both db and redis data; the deploy
  compose uses **separate volumes** (`pg-data`, `redis-data`).

## Tailscale exposure

- **App (tailnet-only):** `tailscale serve --bg https:443
  http://127.0.0.1:3000` → `https://klaim-emails.tail4e09e.ts.net` with an
  automatic ts.net cert. Reachable only by tailnet members.
- **Webhook (public, path-limited):** Funnel on port **8443** serving only the
  path `/api/outlook/webhook` → `http://127.0.0.1:3000/api/outlook/webhook`.
  Public URL: `https://klaim-emails.tail4e09e.ts.net:8443/api/outlook/webhook`.
  Other paths on 8443 are 404'd by Tailscale itself. The app additionally
  rejects webhook posts whose `clientState` doesn't match
  `MICROSOFT_WEBHOOK_CLIENT_STATE`.
- Funnel may require enabling in the tailnet admin console (one-time approval
  during implementation).

## Environment

Owner-supplied (at implementation time):

- `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT_ID`
  (existing Entra app).
- `LLM_API_KEY` (Gemini) with `DEFAULT_LLMS=google:gemini-3-flash`.

Generated on the server with `openssl rand`:

`AUTH_SECRET`, `EMAIL_ENCRYPT_SECRET`, `EMAIL_ENCRYPT_SALT`,
`INTERNAL_API_KEY`, `API_KEY_SALT`, `CRON_SECRET`,
`MICROSOFT_WEBHOOK_CLIENT_STATE`, `UPSTASH_REDIS_TOKEN`, Postgres password.

Fixed values:

- `NEXT_PUBLIC_BASE_URL=https://klaim-emails.tail4e09e.ts.net`
- `WEBHOOK_URL=https://klaim-emails.tail4e09e.ts.net:8443`
- `NEXT_PUBLIC_BYPASS_PREMIUM_CHECKS=true`
- `QUEUE_BACKEND=internal`
- `DATABASE_URL`/`DIRECT_URL` → compose-internal `db:5432`
- `UPSTASH_REDIS_URL=http://serverless-redis-http:80`

Only Microsoft OAuth credentials are set, so the login page automatically
shows Microsoft only (provider list is derived from configured credentials).

## Entra app changes (owner, in Azure portal)

1. Add Web redirect URI:
   `https://klaim-emails.tail4e09e.ts.net/api/auth/callback/microsoft`
2. Ensure delegated Graph permissions: `openid`, `profile`, `email`,
   `User.Read`, `offline_access`, `Mail.ReadWrite`, `Mail.Send`,
   `MailboxSettings.ReadWrite`. Add `Calendars.Read` + `Calendars.ReadWrite`
   only if calendar/meeting-brief features are wanted.

## Rollout order (with the Karim checkpoint)

1. Prepare server: `/opt/inbox-zero/` with compose file + `.env` (secrets
   generated, owner-supplied values filled in).
2. Configure `tailscale serve` (app) and `tailscale funnel` (webhook path);
   verify funnel from outside the tailnet.
3. `docker compose up -d`; confirm containers healthy, migrations applied,
   app answers over the tailnet.
4. **STOP — Karim checkpoint.** Owner sends Karim the login URL and short
   instructions (open `https://klaim-emails.tail4e09e.ts.net` from his
   tailnet-connected laptop, sign in with Microsoft, approve the consent
   screen). Work pauses until he has done this.
5. Post-login verification (below), then hand over.

## Verification

1. All containers healthy; app loads over `https://` from a tailnet device.
2. Webhook URL reachable from the public internet (4xx from the app, not a
   connection error — proves Graph's validation can reach it).
3. Karim's OAuth round-trip completes; mailbox connected; server logs show
   the Graph subscription created.
4. Test email to Karim's mailbox is processed within seconds (full push
   pipeline works).
5. `inbox-sync` still running and archiving afterward (`systemctl status
   inbox-sync`; fresh files in `/var/lib/klaim/emails`).

## Error handling / operational notes

- Graph subscriptions expire after 3 days; the cron sidecar renews via
  `/api/watch/all` every 6 h. It is part of the stack and must stay up; a
  lapsed watch is re-established on the next cron pass.
- If the webhook endpoint is unreachable at subscription time, subscription
  creation fails and is retried by the same cron path (no manual repair).
- When Inbox Zero acts on the mailbox (archive/label), `inbox-sync` sees
  those changes on its next sync — expected, since both operate on the real
  mailbox.
- Recommended (post-deploy): nightly `pg_dump` of the inbox-zero DB to a
  local folder — rules/settings are the only state not recoverable from
  Microsoft.

## Rollback

```sh
cd /opt/inbox-zero && docker compose down -v
rm -rf /opt/inbox-zero
tailscale serve reset && tailscale funnel reset
docker image rm ghcr.io/elie222/inbox-zero:1aab74d postgres:16 redis:7 hiett/serverless-redis-http:latest
```

Restores the server to its pre-deployment state; klaim services unaffected
throughout.
