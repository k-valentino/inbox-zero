# klaim-emails: Inbox Zero upgrade d9fed12 → 2d05a4c (2026-12-07)

Follow-up to `2026-08-04-klaim-server-deployment.md`. The server runs upstream's
published image, not a build of this fork; this note records the re-pin.

## What was upgraded

| | Before | After |
|---|---|---|
| web image | `ghcr.io/elie222/inbox-zero:d9fed12` (upstream main, 2026-08-04) | `ghcr.io/elie222/inbox-zero:2d05a4c` (upstream main head, 2026-12-06) |
| Prisma migrations applied | 231 | 334 (103 new) |
| db / redis / serverless-redis-http | unchanged | unchanged, not recreated |

**Why this sha.** Upstream publishes no stable web release newer than the old
pin: its newest version tag, `v2.30.0` (2026-05-18), predates `d9fed12`, and
version-tagged images on ghcr stop at `v2.25.8`. Since then it publishes one
image per main commit, tagged by short sha. `2d05a4c` was main's head and its
image's `org.opencontainers.image.revision` label confirms the commit. It is
pinned by sha, never `latest`.

**Shas tried:** only `2d05a4c`, which passed the rehearsal on the first try,
so no older sha was needed. The `#3150` note on the old pin (the `1aab74d`
image 500ing on every request) no longer applies: the new image answers 200.

## What changed in the deploy bundle, and why

`deploy/klaim/docker-compose.yml`:

- **web image** re-pinned to `2d05a4c`.
- **`UPSTASH_REDIS_URL` → `REDIS_HTTP_URL`** in web's `environment:`. Upstream
  renamed `UPSTASH_REDIS_*` to `REDIS_HTTP_*`. `env.ts` still falls back to
  the legacy names, so the token stays in `.env` as `UPSTASH_REDIS_TOKEN` (it
  is also what `serverless-redis-http`'s `SRH_TOKEN` interpolates). The image
  sets neither name itself, so the fallback is used.
- **cron**, following upstream's compose at `2d05a4c`:
  - waits until `http://web:3000/` answers before the first pass. Without it,
    the first pass fires while web is still starting (about 2 minutes of
    placeholder replacement, then migrations) and logs failures, and
    `watch/all` would not retry for 6 hours. The live cron log after this
    morning's reboot showed exactly that.
  - new loop `/api/cron/bulk-inbox-action-recovery` every 10 min (resumes or
    fails stalled chat bulk inbox actions).
  - new daily loop (first run 5 min after start): `/api/cron/reasoning-retention`,
    `/api/cron/mobile-push-retention`, `/api/cron/email-send-operation-retention`,
    `/api/cron/draft-cleanup`. Upstream's compose now runs these itself.
  - **not added:** `/api/resend/inbox-health/all` and `/api/resend/summary/all`.
    Both only send through Resend, which this deployment does not configure, so
    they would be no-ops (same reasoning as leaving out meeting-recorder).
  - unchanged: every endpoint the old cron called still exists at `2d05a4c`.
- db, redis and serverless-redis-http blocks are byte-identical: their config
  hashes match the running containers' labels. The upgrade still runs
  `up -d --no-deps web cron`; see "Why `--no-deps`" below.

`deploy/klaim/env.template`: a comment on why `UPSTASH_REDIS_TOKEN` keeps its
legacy name. **No new env vars** were needed: the only newly-required ones in
`env.ts` belong to features this deploy does not use (SCIM, unsubscribe
worker, decision model), and Postgres 16 / Redis 7 are still what upstream
uses.

**Upstream behaviour changes that come with the new image** (no config needed,
noted so nobody is surprised):

- The built-in email app (inbox, reading, compose) is on by default
  (`NEXT_PUBLIC_MAIL_APP_ENABLED` defaults to `true`).
- Attachments / Smart Filing is shown unless `NEXT_PUBLIC_SMART_FILING_ENABLED=false`.
- Voice in chat and compose shows when a voice provider key exists. It would use
  `OPENAI_API_KEY`, which is staged without credits, so voice may fail until
  that key has credits or `NEXT_PUBLIC_VOICE_ENABLED=false` is set.
- Calendar, OneDrive and meeting briefs stay enabled exactly as before.

## Rehearsal (2026-12-07, before the upgrade)

A throwaway stack in `/opt/inbox-zero-rehearsal`, compose project
`inbox-zero-rehearsal` (its own `name:`, network and volumes, no cron, web on
`127.0.0.1:13000` only), with a fresh `pg_dump` of the live database and a
600-mode copy of the live `.env`. Calendar and OneDrive tokens were nulled in
the copy so the throwaway app held no usable Microsoft credentials; the
mailbox tokens were already empty.

- 103 migrations applied in about 3 s, "All migrations have been successfully
  applied"; the copy's `_prisma_migrations` matched the 334 migration folders
  at `2d05a4c` exactly, none failed or rolled back.
- web stayed up, `RestartCount` 0, no error lines; `/api/health`, `/login` and
  `/` 200; deep health (`x-health-api-key`) ran its DB query; the Outlook
  webhook answered a validation POST with the token as `text/plain`.
- every cron endpoint answered 401 to a wrong bearer, proving each route
  exists. The real `CRON_SECRET` was never sent to the rehearsal.
- The rollback path was also rehearsed on the copy: drop and recreate the
  database, restore the dump (231/231 migrations), start `d9fed12` on it:
  "No pending migrations to apply", `/api/health` and `/login` 200.
- Everything was then removed: containers, network, volumes, directory, env copy.

## Upgrade procedure

Four scripts. The server ones run whole with
`ssh root@37.27.1.23 'bash -s' < script` (variables go before `bash -s`).
Each starts with `set -euo pipefail`, so it stops at the first failed
command. Because the script itself arrives on stdin, nothing in them may
read stdin except the restore pipe: database queries use `docker exec`
without `-i`, never `docker compose exec`.

**Why `--no-deps`.** The server's compose plugin was upgraded from 5.1.3 (which
created these containers) to 5.8.1 on 2026-12-07. Its dry run of
`docker compose up -d web cron` reports that db and redis would be recreated,
even with the unchanged d9fed12 file and with config hashes that match the
containers' labels exactly. `--no-deps` keeps db, redis and
serverless-redis-http out of the operation; the dry run then lists only web
and cron.

**1. Stage the new compose file** under its own name, from this repo:

```bash
scp deploy/klaim/docker-compose.yml root@37.27.1.23:/opt/inbox-zero/docker-compose.yml.2d05a4c
```

**2. Upgrade.** It runs only from the un-upgraded state: the live file pins
`d9fed12`, the database holds exactly the 231 migrations `d9fed12` knows
(231/231 finished), and no rollback restore is half done. Backups that already
exist must be identical to the live files and are kept. It records the db,
redis and serverless-redis-http container IDs in
`/opt/inbox-zero/upgrade-2026-12-07/` (the verify script checks against them
after an upgrade or a rollback). The dump goes to a temporary name and
replaces the fixed name only once `pg_dump` succeeded and the archive is
non-empty and passes `gunzip -t`; given the guards, it can only ever replace an
earlier pre-upgrade dump of the same schema. A `dump-published` file records
that it did.

```bash
set -euo pipefail
cd /opt/inbox-zero
OLD_IMAGE=ghcr.io/elie222/inbox-zero:d9fed12
NEW_IMAGE=ghcr.io/elie222/inbox-zero:2d05a4c
DUMP=backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
STATE=upgrade-2026-12-07
MIGRATION_STATE='select count(*) filter (where finished_at is not null and rolled_back_at is null) || chr(47) || count(*) from _prisma_migrations'

grep -q "image: $OLD_IMAGE" docker-compose.yml
grep -q "image: $NEW_IMAGE" docker-compose.yml.2d05a4c
test ! -e "$STATE/rollback-restore-in-progress"
test "$(docker exec inbox-zero-db-1 psql -U postgres -d inboxzero -At -c "$MIGRATION_STATE")" = 231/231
for f in docker-compose.yml .env; do
  if [ -e "$f.d9fed12" ]; then cmp -s "$f" "$f.d9fed12"; fi
done

KEEP_IDS=$(docker inspect -f '{{.Name}} {{.Id}}' inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1)
mkdir -p -m 700 "$STATE"
if [ -e "$STATE/dependency-ids" ]; then
  test "$(cat "$STATE/dependency-ids")" = "$KEEP_IDS"
else
  printf '%s\n' "$KEEP_IDS" > "$STATE/dependency-ids"
fi

[ -e docker-compose.yml.d9fed12 ] || cp -p docker-compose.yml docker-compose.yml.d9fed12
[ -e .env.d9fed12 ] || install -m 600 .env .env.d9fed12

# Validate the new file against the real .env and pull only its web image.
# A bare pull would also move postgres:16, redis:7 and the two latest tags.
docker compose -f docker-compose.yml.2d05a4c config -q
docker compose -f docker-compose.yml.2d05a4c pull web
docker image inspect "$NEW_IMAGE" >/dev/null

# Downtime starts here.
docker compose stop web cron
umask 077
docker exec inbox-zero-db-1 pg_dump -U postgres inboxzero | gzip > "$DUMP.tmp"
test -s "$DUMP.tmp"
gunzip -t "$DUMP.tmp"
mv "$DUMP.tmp" "$DUMP"
date -u +%FT%TZ > "$STATE/dump-published"
ls -l "$DUMP"

install -m 644 docker-compose.yml.2d05a4c docker-compose.yml
docker compose config -q
docker compose up -d --no-deps web cron

test "$KEEP_IDS" = "$(docker inspect -f '{{.Name}} {{.Id}}' inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1)"
echo "UPGRADE STARTED: db, redis and serverless-redis-http not recreated"
```

If it stops before `docker compose stop`, nothing changed except the backup
copies, which are identical to the live files: fix the cause and run it again
as is. If it stops at any point after that, run the **Rollback** script below:
it brings `d9fed12` back and restores the dump only if the new migrations ran.

The `d9fed12` image stays on the server for rollback. The pre-upgrade dump
matches the nightly job's `*.sql.gz` prune, so it is deleted after 14 days;
copy it elsewhere if it must be kept longer.

**3. Verify on the server.** Read-only, apart from one authenticated pass of
the cron endpoints, which is what the cron container does anyway, and a small
snapshot file in `upgrade-2026-12-07/`. `PIN` is `2d05a4c` after the upgrade
or `d9fed12` after a rollback. Run it once web has started: that first run
records the five containers' IDs, start times and restart counts. Run it again
with `STABLE=1` at least 10 minutes later: that run requires the very same
containers, with the same start times and no restarts, and web and cron up for
10 minutes. Every check is an assertion: the script ends with `VERIFY OK` only
if all pass. The pre-upgrade dump is checked whenever one was published, so the
script also works after a rollback from a failed first `pg_dump`.

```bash
set -euo pipefail
cd /opt/inbox-zero
PIN=${PIN:-2d05a4c}
STABLE=${STABLE:-0}
case "$PIN" in
  2d05a4c) MIGRATIONS=334
    ENDPOINTS="cron/scheduled-actions cron/automation-jobs cron/bulk-inbox-action-recovery follow-up-reminders resend/digest/all meeting-briefs watch/all cron/reasoning-retention cron/mobile-push-retention cron/email-send-operation-retention cron/draft-cleanup" ;;
  d9fed12) MIGRATIONS=231
    ENDPOINTS="cron/scheduled-actions cron/automation-jobs follow-up-reminders resend/digest/all meeting-briefs watch/all" ;;
  *) echo "unknown PIN $PIN"; exit 1 ;;
esac
DUMP=backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
STATE=upgrade-2026-12-07
NOW=$(date +%s)
test -s "$STATE/dependency-ids"

test "$(docker inspect -f '{{.Config.Image}}' inbox-zero-web-1)" = "ghcr.io/elie222/inbox-zero:$PIN"
WEB_START=$(docker inspect -f '{{.State.StartedAt}}' inbox-zero-web-1)
for i in $(seq 1 120); do
  LOG=$(docker logs --since "$WEB_START" inbox-zero-web-1 2>&1)
  if grep -qE 'Migration failed|Migration timeout|Continuing startup' <<<"$LOG"; then
    echo "MIGRATIONS FAILED"; exit 1
  fi
  if grep -q 'Database migrations completed successfully' <<<"$LOG"; then break; fi
  sleep 5
done
grep -q 'Database migrations completed successfully' <<<"$LOG"
echo "web log error lines since start: $(grep -cE '"level":"error"|Error:' <<<"$LOG" || true)"
test "$(docker exec inbox-zero-db-1 psql -U postgres -d inboxzero -At -c \
  'select count(*) filter (where finished_at is not null and rolled_back_at is null) || chr(47) || count(*) from _prisma_migrations')" = "$MIGRATIONS/$MIGRATIONS"
for p in /api/health /login; do
  test "$(curl -s -o /dev/null -w '%{http_code}' --max-time 30 "http://127.0.0.1:3000$p")" = 200
done

# All five running and never restarted; db healthy; db, redis and
# serverless-redis-http are the very containers recorded before the upgrade.
SNAP=$(docker inspect -f '{{.Name}} {{.Id}} {{.State.StartedAt}} {{.State.Status}} {{.RestartCount}}' \
  inbox-zero-web-1 inbox-zero-cron-1 inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1)
echo "$SNAP"
while read -r NAME ID STARTED STATUS RESTARTS; do
  test "$STATUS" = running
  test "$RESTARTS" = 0
done <<<"$SNAP"
test "$(docker inspect -f '{{.Name}} {{.Id}}' inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1)" = "$(cat "$STATE/dependency-ids")"
test "$(docker inspect -f '{{.State.Health.Status}}' inbox-zero-db-1)" = healthy
if [ "$STABLE" = 1 ]; then
  test "$SNAP" = "$(cat "$STATE/verify-$PIN")"
  for c in inbox-zero-web-1 inbox-zero-cron-1; do
    test $(( NOW - $(date -d "$(docker inspect -f '{{.State.StartedAt}}' "$c")" +%s) )) -ge 600
  done
else
  printf '%s\n' "$SNAP" > "$STATE/verify-$PIN"
fi

# Every endpoint the cron container calls, with the real secret expanded
# inside the container (never printed): curl must succeed, HTTP 200, a JSON
# body, and no failed/errors count, per-account error or success:false.
docker exec -e ENDPOINTS="$ENDPOINTS" inbox-zero-cron-1 sh -c '
  bad=0
  for p in $ENDPOINTS; do
    if out=$(curl -sS -w "\n%{http_code}" --max-time 120 -H "Authorization: Bearer $CRON_SECRET" "http://web:3000/api/$p" 2>/dev/null); then
      code=$(printf "%s" "$out" | tail -n 1)
      body=$(printf "%s" "$out" | sed "\$d")
      if [ "$code" != 200 ]; then r=FAIL-HTTP; bad=1
      else
        case "$body" in
          "{"*|"["*)
            if printf "%s" "$body" | grep -qE "\"(failed|errors)\":[1-9]|\"status\":\"error\"|\"success\":false"; then
              r=FAILURES-IN-RESULT; bad=1
            else r=ok; fi ;;
          *) r=NOT-JSON; bad=1 ;;
        esac
      fi
    else code=-; r=FAIL-CURL; bad=1; fi
    echo "/api/$p $code $r"
  done
  exit $bad'

# Tailscale serve/funnel exactly as deployed: app tailnet-only on 443, Funnel
# only on 8443 and only for the webhook path.
SERVE=$(tailscale serve status)
echo "$SERVE"
grep -qx 'https://klaim-emails.tail4e09e.ts.net (tailnet only)' <<<"$SERVE"
grep -qx '|-- / proxy http://127.0.0.1:3000' <<<"$SERVE"
grep -qx 'https://klaim-emails.tail4e09e.ts.net:8443 (Funnel on)' <<<"$SERVE"
grep -qx '|-- /api/outlook/webhook proxy http://127.0.0.1:3000/api/outlook/webhook' <<<"$SERVE"
test "$(grep -c '(Funnel on)' <<<"$SERVE")" = 1
test "$(grep -c ' proxy ' <<<"$SERVE")" = 2

# Neighbours untouched.
test "$(systemctl is-active inbox-sync)" = active
test "$(docker inspect -f '{{.State.Health.Status}}' email-rlm-postgres-1)" = healthy
mountpoint -q /var/lib/klaim/emails

# Nightly backup job in place and producing dumps; rollback dump intact.
grep -q 'docker exec inbox-zero-db-1 pg_dump -U postgres inboxzero' /etc/cron.d/inbox-zero-backup
LATEST=$(ls -t backups/inboxzero-20??-??-??.sql.gz)
LATEST=${LATEST%%$'\n'*}
test $(( NOW - $(stat -c %Y "$LATEST") )) -lt 93600
gunzip -t "$LATEST"
if [ "$PIN" = 2d05a4c ] || [ -e "$STATE/dump-published" ]; then
  test -s "$DUMP"
  gunzip -t "$DUMP"
fi
echo "VERIFY OK ($PIN, STABLE=$STABLE)"
```

**4. Verify the Funnel from outside the server** (any machine), with the
2026-08-04 plan's Task 5 Steps 4 and 5 as assertions. It sends a validation
request only, never a fake notification.

```bash
set -euo pipefail
H=klaim-emails.tail4e09e.ts.net
PUB_IP=$(dig +short "$H" @8.8.8.8 | tail -1)
test -n "$PUB_IP"
OUT=$(curl -s -X POST -w '\n%{http_code} %{content_type}' --max-time 20 --resolve "$H:8443:$PUB_IP" \
  "https://$H:8443/api/outlook/webhook?validationToken=reachability-test")
test "${OUT%$'\n'*}" = reachability-test
case "${OUT##*$'\n'}" in "200 text/plain"*) ;; *) echo "unexpected: ${OUT##*$'\n'}"; exit 1 ;; esac
test "$(curl -s -o /dev/null -w '%{http_code}' --max-time 20 --resolve "$H:8443:$PUB_IP" "https://$H:8443/login")" = 404
echo FUNNEL OK
```

## Rollback

Only if the new version fails and the fix is not in the deploy bundle, or if
the upgrade script stopped after stopping web and cron. **Do not** use the
teardown at the end of the 2026-08-04 plan; it deletes the deployment.

The script puts the old compose file and `.env` back, then reads the
database's migration state with a query that must succeed (if it fails, the
script stops before touching anything). It restores the pre-upgrade dump only
when that state is not 231/231, or when an earlier restore did not finish (a
marker written before the drop), and only after the dump passes its checks.
The database can only be past 231/231 after the compose swap, and the swap
only runs in the attempt that just published the dump, so the dump restored
is always the one taken right before that switch. Whether or not it restored,
it requires 231/231 before starting anything. It then starts web alone, waits
until web's own log says its migrations completed and `/login` answers, and
only then starts cron, because the `d9fed12` cron has no wait-for-web and
would otherwise miss its first `watch/all` pass for 6 hours. Afterwards run
the verify script with `PIN=d9fed12`, then again with `PIN=d9fed12 STABLE=1`
10 minutes later.

```bash
set -euo pipefail
cd /opt/inbox-zero
DUMP=backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
STATE=upgrade-2026-12-07
MARKER=$STATE/rollback-restore-in-progress
MIGRATION_STATE='select count(*) filter (where finished_at is not null and rolled_back_at is null) || chr(47) || count(*) from _prisma_migrations'
grep -q 'image: ghcr.io/elie222/inbox-zero:d9fed12' docker-compose.yml.d9fed12
test -s .env.d9fed12
docker image inspect ghcr.io/elie222/inbox-zero:d9fed12 >/dev/null

docker compose stop web cron
cp -p docker-compose.yml.d9fed12 docker-compose.yml
install -m 600 .env.d9fed12 .env
docker compose config -q

if [ -e "$MARKER" ]; then
  RESTORE=1
else
  DB_STATE=$(docker exec inbox-zero-db-1 psql -U postgres -d inboxzero -At -c "$MIGRATION_STATE")
  if [ "$DB_STATE" = 231/231 ]; then RESTORE=0; else RESTORE=1; fi
fi
if [ "$RESTORE" = 1 ]; then
  test -s "$DUMP"
  gunzip -t "$DUMP"
  touch "$MARKER"
  docker exec inbox-zero-db-1 psql -U postgres -d postgres -v ON_ERROR_STOP=1 \
    -c 'DROP DATABASE IF EXISTS inboxzero WITH (FORCE)' -c 'CREATE DATABASE inboxzero'
  gunzip -c "$DUMP" | docker exec -i inbox-zero-db-1 psql -U postgres -d inboxzero -v ON_ERROR_STOP=1 -q -o /dev/null
fi
test "$(docker exec inbox-zero-db-1 psql -U postgres -d inboxzero -At -c "$MIGRATION_STATE")" = 231/231
rm -f "$MARKER"

START=$(date -u +%Y-%m-%dT%H:%M:%SZ)
docker compose up -d --no-deps web
for i in $(seq 1 120); do
  LOG=$(docker logs --since "$START" inbox-zero-web-1 2>&1)
  if grep -qE 'Migration failed|Migration timeout|Continuing startup' <<<"$LOG"; then
    echo "OLD WEB MIGRATIONS FAILED"; exit 1
  fi
  if grep -q 'Database migrations completed successfully' <<<"$LOG" \
    && curl -fs -o /dev/null --max-time 10 http://127.0.0.1:3000/login; then break; fi
  sleep 5
done
grep -q 'Database migrations completed successfully' <<<"$LOG"
curl -fs -o /dev/null --max-time 10 http://127.0.0.1:3000/login
docker compose up -d --no-deps cron
echo "ROLLED BACK to d9fed12"
```

The db, redis and serverless-redis-http containers keep running throughout;
only web and cron are recreated. Messages that arrived between the upgrade and
a rollback are not lost from the mailbox (Inbox Zero reads mail live from
Graph), but any rules or settings changed in the new version are.
