# Inbox Zero Deployment to klaim-emails Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.
>
> **NOTE for this plan:** Inline execution is strongly preferred — tasks mutate live state on a remote server over SSH and include two hard stops that wait on humans. Subagents add risk here, not speed.

**Goal:** Deploy this fork of Inbox Zero (upstream head `1aab74d`) to the Hetzner server `klaim-emails` (37.27.1.23) as a tailnet-private app with a path-limited public webhook, without disturbing the klaim services already running there.

**Architecture:** Docker-compose stack in `/opt/inbox-zero` (web + postgres + redis + redis-http + cron sidecar), all host bindings on `127.0.0.1`. Tailscale `serve` exposes the app to the tailnet at `https://klaim-emails.tail4e09e.ts.net`; Tailscale `funnel` on port 8443 publishes only `/api/outlook/webhook` so Microsoft Graph push notifications work. Spec: `docs/superpowers/specs/2026-08-04-klaim-server-deployment-design.md`.

**Tech Stack:** Docker Compose, Tailscale 1.98.4 (serve/funnel), Postgres 16, Redis 7, prebuilt image `ghcr.io/elie222/inbox-zero:1aab74d`, Microsoft Graph OAuth (existing Entra app), Gemini API.

## Global Constraints

- NEVER touch `inbox-sync` (systemd unit), container `email-rlm-postgres-1`, `/opt/klaim/`, or `/var/lib/klaim/emails`.
- All new host port bindings MUST be on `127.0.0.1` (5433, 6380, 8079, 3000). Nothing binds `0.0.0.0` or the Tailscale IP.
- Image pinned to `ghcr.io/elie222/inbox-zero:1aab74d` — no `latest`, no `pull_policy: always`.
- Secrets exist ONLY in `/Users/tino/code/inbox-zero/.env` (local, git-ignored) and `/opt/inbox-zero/.env` (server, mode 600). Never in git, never echoed to terminal output.
- Server access: `ssh root@37.27.1.23` (key auth already works). App URL: `https://klaim-emails.tail4e09e.ts.net`. Webhook URL: `https://klaim-emails.tail4e09e.ts.net:8443`.
- Two hard stops: Task 3 (owner confirms Entra app changes) and Task 6 (Karim performs OAuth login). Do not proceed past them without explicit human confirmation.

---

### Task 1: Author the deploy bundle in the repo

**Files:**
- Create: `deploy/klaim/docker-compose.yml`
- Create: `deploy/klaim/env.template`

**Interfaces:**
- Produces: compose file consumed verbatim on the server as `/opt/inbox-zero/docker-compose.yml` (Task 2); `env.template` documents every key Task 2's generated `/opt/inbox-zero/.env` must contain.

- [ ] **Step 1: Create `deploy/klaim/docker-compose.yml`** with exactly:

```yaml
name: inbox-zero
services:
  db:
    image: postgres:16
    restart: always
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_DB=inboxzero
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5
    volumes:
      - pg-data:/var/lib/postgresql/data/
    ports:
      - "127.0.0.1:5433:5432"
    networks:
      - inbox-zero-network

  redis:
    image: redis:7
    restart: always
    volumes:
      - redis-data:/data
    ports:
      - "127.0.0.1:6380:6379"
    networks:
      - inbox-zero-network

  serverless-redis-http:
    image: hiett/serverless-redis-http:latest
    restart: always
    environment:
      SRH_MODE: env
      SRH_TOKEN: ${UPSTASH_REDIS_TOKEN}
      SRH_CONNECTION_STRING: "redis://redis:6379"
    ports:
      - "127.0.0.1:8079:80"
    networks:
      - inbox-zero-network

  web:
    image: ghcr.io/elie222/inbox-zero:1aab74d
    restart: always
    env_file:
      - path: .env
        required: false
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    environment:
      DATABASE_URL: postgresql://postgres:${POSTGRES_PASSWORD}@db:5432/inboxzero?schema=public
      DIRECT_URL: postgresql://postgres:${POSTGRES_PASSWORD}@db:5432/inboxzero?schema=public
      UPSTASH_REDIS_URL: http://serverless-redis-http:80
      INTERNAL_API_URL: http://web:3000
    ports:
      - "127.0.0.1:3000:3000"
    networks:
      - inbox-zero-network

  cron:
    image: alpine:latest
    restart: always
    env_file:
      - path: .env
        required: false
    depends_on:
      - web
    networks:
      - inbox-zero-network
    command: >
      sh -c "
        apk add --no-cache curl && {
        (
          while true; do
            echo \"[cron] Processing scheduled actions...\"
            curl -s -X GET 'http://web:3000/api/cron/scheduled-actions' -H \"Authorization: Bearer $${CRON_SECRET}\" || echo \"[cron] Warning: scheduled-actions request failed\"
            sleep 900
          done
        ) &
        (
          while true; do
            echo \"[cron] Processing automation jobs...\"
            curl -s -X GET 'http://web:3000/api/cron/automation-jobs' -H \"Authorization: Bearer $${CRON_SECRET}\" || echo \"[cron] Warning: automation-jobs request failed\"
            sleep 900
          done
        ) &
        (
          while true; do
            echo \"[cron] Processing follow-up reminders...\"
            curl -s -X GET 'http://web:3000/api/follow-up-reminders' -H \"Authorization: Bearer $${CRON_SECRET}\" || echo \"[cron] Warning: follow-up-reminders request failed\"
            sleep 3600
          done
        ) &
        (
          while true; do
            echo \"[cron] Processing digest emails...\"
            curl -s -X GET 'http://web:3000/api/resend/digest/all' -H \"Authorization: Bearer $${CRON_SECRET}\" || echo \"[cron] Warning: digest request failed\"
            sleep 1800
          done
        ) &
        (
          while true; do
            echo \"[cron] Renewing email watches...\"
            curl -s -X GET 'http://web:3000/api/watch/all' -H \"Authorization: Bearer $${CRON_SECRET}\" || echo \"[cron] Warning: watch request failed\"
            sleep 21600
          done
        ) &
        wait
        }
      "

volumes:
  pg-data:
  redis-data:

networks:
  inbox-zero-network:
```

(Deliberate differences from the repo's root `docker-compose.yml`: pinned tag instead of `latest`+`pull_policy: always`; separate `pg-data`/`redis-data` volumes instead of one shared volume; no `worker` service because `QUEUE_BACKEND=internal`; no meeting-brief/meeting-recorder cron loops because those features aren't used; Postgres on host port 5433.)

- [ ] **Step 2: Create `deploy/klaim/env.template`** with exactly:

```sh
# Template for /opt/inbox-zero/.env on klaim-emails (37.27.1.23).
# Task 2 of the deployment plan generates the real file from this.
# <generated> = openssl rand -hex 32 unless noted. Never commit real values.

# --- URLs ---
NEXT_PUBLIC_BASE_URL=https://klaim-emails.tail4e09e.ts.net
WEBHOOK_URL=https://klaim-emails.tail4e09e.ts.net:8443

# --- generated secrets ---
POSTGRES_PASSWORD=<generated: openssl rand -hex 24>
AUTH_SECRET=<generated>
EMAIL_ENCRYPT_SECRET=<generated>
EMAIL_ENCRYPT_SALT=<generated: openssl rand -hex 16>
INTERNAL_API_KEY=<generated>
API_KEY_SALT=<generated>
CRON_SECRET=<generated>
MICROSOFT_WEBHOOK_CLIENT_STATE=<generated>
UPSTASH_REDIS_TOKEN=<generated>

# --- owner-supplied (from local inbox-zero/.env) ---
MICROSOFT_CLIENT_ID=<from local .env>
MICROSOFT_CLIENT_SECRET=<from local .env>
MICROSOFT_TENANT_ID=<from local .env; empty means "common">
LLM_API_KEY=<from local .env GEMINI_API_KEY>

# --- fixed config ---
DEFAULT_LLMS=google:gemini-3.1-pro-preview
ECONOMY_LLMS=google:gemini-3.5-flash-lite
QUEUE_BACKEND=internal
NEXT_PUBLIC_BYPASS_PREMIUM_CHECKS=true
NEXT_PUBLIC_EMAIL_SEND_ENABLED=true
```

- [ ] **Step 3: Validate the compose file parses**

Run: `docker compose -f deploy/klaim/docker-compose.yml config -q`
Expected: exit 0. Warnings about unset variables (`POSTGRES_PASSWORD`, `UPSTASH_REDIS_TOKEN`, missing `.env`) are fine — they exist only on the server.

- [ ] **Step 4: Commit**

```bash
git add deploy/klaim/docker-compose.yml deploy/klaim/env.template
git commit -m "feat: add klaim server deploy bundle"
```

---

### Task 2: Provision `/opt/inbox-zero` on the server

**Files:**
- Create (server): `/opt/inbox-zero/docker-compose.yml` (copy of Task 1's file)
- Create (server): `/opt/inbox-zero/.env` (mode 600)

**Interfaces:**
- Consumes: `deploy/klaim/docker-compose.yml` from Task 1; `MICROSOFT_CLIENT_ID`, `MICROSOFT_CLIENT_SECRET`, `MICROSOFT_TENANT_ID`, `GEMINI_API_KEY` from local `/Users/tino/code/inbox-zero/.env`.
- Produces: a server directory Task 4 runs `docker compose up -d` in.

- [ ] **Step 1: Precondition — owner credentials present locally.** Run:

```bash
for k in MICROSOFT_CLIENT_ID MICROSOFT_CLIENT_SECRET GEMINI_API_KEY; do
  grep -q "^$k=." /Users/tino/code/inbox-zero/.env || echo "MISSING: $k"
done
```

Expected: no output. **If anything prints MISSING: STOP. Ask the owner to add those keys to `/Users/tino/code/inbox-zero/.env`, then re-run.** (`MICROSOFT_TENANT_ID` may be absent/empty — that means multi-tenant "common".)

- [ ] **Step 2: Create the server directory and copy the compose file**

```bash
ssh root@37.27.1.23 'mkdir -p /opt/inbox-zero && chmod 700 /opt/inbox-zero'
scp deploy/klaim/docker-compose.yml root@37.27.1.23:/opt/inbox-zero/docker-compose.yml
```

- [ ] **Step 3: Generate `/opt/inbox-zero/.env` on the server.** This sources the local `.env` and writes the remote file over SSH in one shot — secrets never hit the terminal or a temp file:

```bash
set -a; source /Users/tino/code/inbox-zero/.env; set +a
ssh root@37.27.1.23 'umask 077; cat > /opt/inbox-zero/.env' <<EOF
NEXT_PUBLIC_BASE_URL=https://klaim-emails.tail4e09e.ts.net
WEBHOOK_URL=https://klaim-emails.tail4e09e.ts.net:8443
POSTGRES_PASSWORD=$(openssl rand -hex 24)
AUTH_SECRET=$(openssl rand -hex 32)
EMAIL_ENCRYPT_SECRET=$(openssl rand -hex 32)
EMAIL_ENCRYPT_SALT=$(openssl rand -hex 16)
INTERNAL_API_KEY=$(openssl rand -hex 32)
API_KEY_SALT=$(openssl rand -hex 32)
CRON_SECRET=$(openssl rand -hex 32)
MICROSOFT_WEBHOOK_CLIENT_STATE=$(openssl rand -hex 32)
UPSTASH_REDIS_TOKEN=$(openssl rand -hex 32)
MICROSOFT_CLIENT_ID=${MICROSOFT_CLIENT_ID}
MICROSOFT_CLIENT_SECRET=${MICROSOFT_CLIENT_SECRET}
MICROSOFT_TENANT_ID=${MICROSOFT_TENANT_ID:-}
LLM_API_KEY=${GEMINI_API_KEY}
DEFAULT_LLMS=google:gemini-3.1-pro-preview
ECONOMY_LLMS=google:gemini-3.5-flash-lite
QUEUE_BACKEND=internal
NEXT_PUBLIC_BYPASS_PREMIUM_CHECKS=true
NEXT_PUBLIC_EMAIL_SEND_ENABLED=true
EOF
```

- [ ] **Step 4: Verify the remote .env is complete and private (without printing values)**

```bash
ssh root@37.27.1.23 'stat -c "%a %U" /opt/inbox-zero/.env; grep -c "^[A-Z_]*=$" /opt/inbox-zero/.env; grep -c "=" /opt/inbox-zero/.env; cd /opt/inbox-zero && docker compose config -q && echo COMPOSE_OK'
```

Expected: `600 root`; then `0` or `1` empty values (only `MICROSOFT_TENANT_ID=` may be empty); then `20` total lines; then `COMPOSE_OK`. If more than one key is empty, STOP and fix Step 3.

---

### Task 3: Entra app configuration — **HARD STOP (owner action)**

**Files:** none (Azure portal).

**Interfaces:**
- Produces: an Entra app whose redirect URI and delegated permissions let Task 6's login succeed.

- [ ] **Step 1: Send the owner these portal steps and STOP until they confirm done:**

> In https://portal.azure.com → Microsoft Entra ID → App registrations → your app:
> 1. **Authentication** → Add a platform → **Web** (if not present) → add redirect URI, exactly:
>    `https://klaim-emails.tail4e09e.ts.net/api/auth/callback/microsoft`
> 2. **API permissions** → ensure these **Delegated** Microsoft Graph permissions:
>    `openid`, `profile`, `email`, `User.Read`, `offline_access`, `Mail.ReadWrite`, `Mail.Send`, `MailboxSettings.ReadWrite`
>    (Skip Calendars.* — not used in this deployment.)
> 3. **Certificates & secrets** → confirm the client secret you gave me is current (not expired).
> 4. If the app is single-tenant, make sure `MICROSOFT_TENANT_ID` in the local `.env` is your tenant GUID; if multi-tenant/personal, leave it empty.

- [ ] **Step 2: On owner confirmation, mark this task complete.** No automated verification is possible; Task 6 is the real test.

---

### Task 4: Bring the stack up

**Files:** none new (operates on server state from Task 2).

**Interfaces:**
- Consumes: `/opt/inbox-zero/{docker-compose.yml,.env}`.
- Produces: healthy containers `inbox-zero-web-1`, `inbox-zero-db-1`, `inbox-zero-redis-1`, `inbox-zero-serverless-redis-http-1`, `inbox-zero-cron-1`; app answering on `127.0.0.1:3000`.

- [ ] **Step 1: Pull and start**

```bash
ssh root@37.27.1.23 'cd /opt/inbox-zero && docker compose pull -q && docker compose up -d'
```

Expected: exit 0. (Pull is ~1–2 GB; takes a few minutes.)

- [ ] **Step 2: Verify containers and migrations**

```bash
ssh root@37.27.1.23 'cd /opt/inbox-zero && docker compose ps --format "table {{.Name}}\t{{.Status}}" && docker compose logs web | grep -Ei "migrat|ready|error" | tail -20'
```

Expected: db `healthy`, all others `Up`/`running`; web logs show migrations applied (or "already applied") and Next.js "Ready"; **no Zod/env validation errors**. If env validation fails, the missing variable is named in the error — add it to `/opt/inbox-zero/.env` (and to `deploy/klaim/env.template` + this plan), `docker compose up -d web`, re-verify.

- [ ] **Step 3: Verify the app answers locally on the server**

```bash
ssh root@37.27.1.23 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3000/login'
```

Expected: `200` (or a `3xx`). A `500` means misconfiguration — read `docker compose logs web` before proceeding.

- [ ] **Step 4: Verify klaim services untouched**

```bash
ssh root@37.27.1.23 'systemctl is-active inbox-sync && docker ps --format "{{.Names}}" | grep email-rlm-postgres-1'
```

Expected: `active` and the container name. If not, STOP — investigate before anything else.

---

### Task 5: Tailscale serve + funnel

**Files:** none (tailscale state on server).

**Interfaces:**
- Produces: `https://klaim-emails.tail4e09e.ts.net` (tailnet-only app) and `https://klaim-emails.tail4e09e.ts.net:8443/api/outlook/webhook` (public webhook) — the URLs already baked into `/opt/inbox-zero/.env`.

- [ ] **Step 1: Configure serve (tailnet app) and funnel (public webhook path)**

```bash
ssh root@37.27.1.23 'tailscale serve --bg --https=443 http://127.0.0.1:3000 && tailscale funnel --bg --https=8443 --set-path=/api/outlook/webhook http://127.0.0.1:3000/api/outlook/webhook'
```

**If the funnel command prints an admin-console approval URL instead of succeeding: HARD STOP — send that URL to the owner (they are the tailnet admin), wait for approval, then re-run the funnel command.**

- [ ] **Step 2: Verify the config**

```bash
ssh root@37.27.1.23 'tailscale serve status'
```

Expected: `https://klaim-emails.tail4e09e.ts.net` (tailnet only) → `proxy http://127.0.0.1:3000`, and `https://klaim-emails.tail4e09e.ts.net:8443` marked **Funnel on** with path `/api/outlook/webhook` → proxy to the same backend. Confirm port 443 does NOT say Funnel.

- [ ] **Step 3: Verify tailnet access from this Mac (a tailnet device)**

```bash
curl -s -o /dev/null -w "%{http_code}\n" https://klaim-emails.tail4e09e.ts.net/login
```

Expected: `200` (first request may take ~10s while the ts.net cert is minted).

- [ ] **Step 4: Verify the webhook is reachable via the PUBLIC path** (forces routing through Tailscale's public funnel ingress instead of MagicDNS):

```bash
PUB_IP=$(dig +short klaim-emails.tail4e09e.ts.net @8.8.8.8 | tail -1); echo "public ingress: $PUB_IP"
curl -s -o /dev/null -w "%{http_code}\n" --resolve "klaim-emails.tail4e09e.ts.net:8443:$PUB_IP" "https://klaim-emails.tail4e09e.ts.net:8443/api/outlook/webhook?validationToken=reachability-test"
```

Expected: an HTTP status from the app (`200`, `400`, `401`, or `405` are all fine) — NOT a connection error/timeout. This proves Microsoft Graph can reach the endpoint. If `dig` returns nothing, funnel DNS hasn't propagated — wait ~2 minutes and retry.

- [ ] **Step 5: Verify a non-webhook path is NOT publicly exposed**

```bash
PUB_IP=$(dig +short klaim-emails.tail4e09e.ts.net @8.8.8.8 | tail -1)
curl -s -o /dev/null -w "%{http_code}\n" --resolve "klaim-emails.tail4e09e.ts.net:8443:$PUB_IP" "https://klaim-emails.tail4e09e.ts.net:8443/login"
```

Expected: `404` (from Tailscale, not the app). If the login page is served here, STOP — the funnel is exposing more than the webhook path; rerun Step 1 with the `--set-path` form exactly as written.

---

### Task 6: Karim login — **HARD STOP (human action)**

**Files:** none.

**Interfaces:**
- Consumes: working app URL (Task 5) + configured Entra app (Task 3).
- Produces: Karim's mailbox connected; Graph webhook subscription created.

- [ ] **Step 1: Send the owner this message to forward to Karim, then STOP until the owner confirms Karim is in:**

> You're getting an AI email assistant. Takes 2 minutes:
> 1. Make sure Tailscale is running on your Mac (the menu-bar icon).
> 2. Open **https://klaim-emails.tail4e09e.ts.net**
> 3. Click **Continue with Microsoft**, sign in with your work email, and click **Accept** on the permissions screen.
> 4. That's it — leave the rest to us. If the page doesn't load, tell us and we'll check Tailscale together.

- [ ] **Step 2: On confirmation, mark complete and move straight to Task 7.**

---

### Task 7: Post-login verification

**Files:** none.

**Interfaces:**
- Consumes: Karim's connected account (Task 6).

- [ ] **Step 1: Verify the Graph subscription was created**

```bash
ssh root@37.27.1.23 'cd /opt/inbox-zero && docker compose logs web --since 30m 2>&1 | grep -iE "subscription|watch" | grep -ivE "error|fail" | tail -5 && echo --- && docker compose logs web --since 30m 2>&1 | grep -iE "subscription|watch" | grep -iE "error|fail" | tail -5'
```

Expected: creation/renewal lines before the `---`, nothing after it. A subscription error naming the notification URL means Graph could not validate the funnel endpoint — re-run Task 5 Step 4 and check `tailscale funnel status`.

- [ ] **Step 2: End-to-end push test.** Ask the owner (or Karim) to send a test email to Karim's mailbox from any other account. Within ~30 seconds, run:

```bash
ssh root@37.27.1.23 'cd /opt/inbox-zero && docker compose logs web --since 2m 2>&1 | grep -i "outlook/webhook" | tail -5'
```

Expected: at least one POST to `/api/outlook/webhook` logged after the email was sent. That proves the full push pipeline (Graph → funnel → app). AI processing of that message can be confirmed in the app UI by the owner.

- [ ] **Step 3: Final klaim-services check**

```bash
ssh root@37.27.1.23 'systemctl is-active inbox-sync && ls -lt /var/lib/klaim/emails | head -3 && df -h / | tail -1'
```

Expected: `active`; newest archive entries have recent timestamps (inbox-sync still archiving); disk not at 100%.

---

### Task 8: Nightly database backup

**Files:**
- Create (server): `/etc/cron.d/inbox-zero-backup`

**Interfaces:**
- Consumes: running `db` container from Task 4.
- Produces: nightly gzipped dumps in `/opt/inbox-zero/backups/`, 14-day retention.

- [ ] **Step 1: Create the backup cron entry on the server**

```bash
ssh root@37.27.1.23 'mkdir -p /opt/inbox-zero/backups && umask 022; cat > /etc/cron.d/inbox-zero-backup' <<'EOF'
# Nightly dump of the inbox-zero DB (rules/settings are the only state not recoverable from Microsoft)
15 3 * * * root docker exec inbox-zero-db-1 pg_dump -U postgres inboxzero | gzip > /opt/inbox-zero/backups/inboxzero-$(date +\%F).sql.gz && find /opt/inbox-zero/backups -name "*.sql.gz" -mtime +14 -delete
EOF
```

- [ ] **Step 2: Run the same command once by hand and verify output**

```bash
ssh root@37.27.1.23 'docker exec inbox-zero-db-1 pg_dump -U postgres inboxzero | gzip > /opt/inbox-zero/backups/inboxzero-manual-test.sql.gz && ls -la /opt/inbox-zero/backups/'
```

Expected: a `.sql.gz` file larger than ~1 KB. (Schema-only at this stage is still several KB.)

- [ ] **Step 3: Commit plan checkboxes / any template corrections made along the way**

```bash
git add docs/superpowers/plans/2026-08-04-klaim-server-deployment.md deploy/klaim/env.template
git commit -m "docs: record klaim deployment execution notes"
```

---

## Rollback (any point)

```bash
ssh root@37.27.1.23 'cd /opt/inbox-zero && docker compose down -v; cd / && rm -rf /opt/inbox-zero /etc/cron.d/inbox-zero-backup; tailscale serve reset; tailscale funnel reset'
```

Klaim services are unaffected throughout; this restores the server to its pre-deployment state (pulled images can be removed with `docker image prune`).
