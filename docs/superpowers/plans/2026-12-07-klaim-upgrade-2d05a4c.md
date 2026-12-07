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
- db, redis and serverless-redis-http blocks are byte-identical, so
  `docker compose up -d web cron` does not recreate them.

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
  database, restore the dump, start `d9fed12` on it (commands below).
- Everything was then removed: containers, network, volumes, directory, env copy.

## Upgrade procedure

Three scripts, each run whole with `ssh root@37.27.1.23 'bash -s' < script`
(or pasted into a root shell on the server). Every one starts with
`set -euo pipefail`, so it stops at the first failed command instead of
carrying on.

**1. Stage the new compose file** under its own name, from this repo:

```bash
scp deploy/klaim/docker-compose.yml root@37.27.1.23:/opt/inbox-zero/docker-compose.yml.2d05a4c
```

**2. Upgrade.** It refuses to run twice (the backups and the dump must not
exist yet, and the live file must still pin `d9fed12`), keeps the old files,
pulls only web, stops web and cron, takes the rollback dump to a temporary
name and publishes it only once `pg_dump` succeeded and the archive is
non-empty and passes `gunzip -t`, then switches the compose file and starts the
new version. The db, redis and serverless-redis-http container IDs are
compared before and after.

```bash
set -euo pipefail
cd /opt/inbox-zero
OLD_IMAGE=ghcr.io/elie222/inbox-zero:d9fed12
NEW_IMAGE=ghcr.io/elie222/inbox-zero:2d05a4c
DUMP=backups/inboxzero-pre-upgrade-2026-12-07.sql.gz

grep -q "image: $OLD_IMAGE" docker-compose.yml
grep -q "image: $NEW_IMAGE" docker-compose.yml.2d05a4c
test ! -e docker-compose.yml.d9fed12
test ! -e .env.d9fed12
test ! -e "$DUMP"

KEEP_IDS=$(docker inspect -f '{{.Name}} {{.Id}}' inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1)

cp -p docker-compose.yml docker-compose.yml.d9fed12
install -m 600 .env .env.d9fed12

# Validate the new file against the real .env and pull only its web image.
# A bare pull would also move postgres:16, redis:7 and the two latest tags.
docker compose -f docker-compose.yml.2d05a4c config -q
docker compose -f docker-compose.yml.2d05a4c pull web
docker image inspect "$NEW_IMAGE" >/dev/null

# Downtime starts here. Until the swap below, the live file is still the
# d9fed12 one: if anything fails, `docker compose up -d web cron` restarts the
# old version on an unchanged database.
docker compose stop web cron
umask 077
docker exec inbox-zero-db-1 pg_dump -U postgres inboxzero | gzip > "$DUMP.tmp"
test -s "$DUMP.tmp"
gunzip -t "$DUMP.tmp"
mv "$DUMP.tmp" "$DUMP"
ls -l "$DUMP"

install -m 644 docker-compose.yml.2d05a4c docker-compose.yml
docker compose config -q
docker compose up -d web cron

test "$KEEP_IDS" = "$(docker inspect -f '{{.Name}} {{.Id}}' inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1)"
echo "UPGRADE STARTED: db, redis and serverless-redis-http not recreated"
```

If the script stops before `docker compose stop`, nothing changed but the two
backup files: once the live file is confirmed to still pin `d9fed12`, remove
`docker-compose.yml.d9fed12` and `.env.d9fed12` and run it again. If it stops
after that but before the swap, `docker compose up -d web cron` brings the old
version back on an unchanged database. Once `up` ran, use the rollback below.

The `d9fed12` image stays on the server for rollback. The pre-upgrade dump
matches the nightly job's `*.sql.gz` prune, so it is deleted after 14 days;
copy it elsewhere if it must be kept longer.

**3. Verify** (read-only apart from one pass of the cron endpoints, which is
what the cron container itself does). Run it once web has had time to start,
and again after 10 minutes for the stability check. The image prints only
`/api/health`'s status before its migrations finish, so the script waits for
the migration result in the log rather than trusting a 200.

```bash
set -euo pipefail
cd /opt/inbox-zero
test "$(docker inspect -f '{{.Config.Image}}' inbox-zero-web-1)" = ghcr.io/elie222/inbox-zero:2d05a4c
for i in $(seq 1 120); do
  LOG=$(docker logs inbox-zero-web-1 2>&1)
  if grep -qE 'Migration failed|Migration timeout|Continuing startup' <<<"$LOG"; then
    echo "MIGRATIONS FAILED"; exit 1
  fi
  if grep -q 'Database migrations completed successfully' <<<"$LOG"; then break; fi
  sleep 5
done
grep -q 'Database migrations completed successfully' <<<"$LOG"
echo "web log error lines: $(grep -cE '"level":"error"|Error:' <<<"$LOG" || true)"
test "$(docker exec inbox-zero-db-1 psql -U postgres -d inboxzero -At -c \
  'select count(*) filter (where finished_at is not null and rolled_back_at is null) || chr(47) || count(*) from _prisma_migrations')" = 334/334
for p in /api/health /login; do
  test "$(curl -s -o /dev/null -w '%{http_code}' --max-time 30 "http://127.0.0.1:3000$p")" = 200
done
docker compose ps --format '{{.Name}} {{.Status}}'
docker inspect -f '{{.Name}} restarts={{.RestartCount}} started={{.State.StartedAt}}' \
  inbox-zero-web-1 inbox-zero-cron-1 inbox-zero-db-1 inbox-zero-redis-1 inbox-zero-serverless-redis-http-1
test "$(docker inspect -f '{{.State.Health.Status}}' inbox-zero-db-1)" = healthy
# Every endpoint the cron container calls, with the real secret, expanded
# inside the container so it is never printed. Expect 200 everywhere.
docker exec inbox-zero-cron-1 sh -c 'for p in cron/scheduled-actions cron/automation-jobs \
  cron/bulk-inbox-action-recovery follow-up-reminders resend/digest/all meeting-briefs watch/all \
  cron/reasoning-retention cron/mobile-push-retention cron/email-send-operation-retention cron/draft-cleanup; do
  echo "/api/$p $(curl -s -o /dev/null -w "%{http_code}" --max-time 120 -H "Authorization: Bearer $CRON_SECRET" "http://web:3000/api/$p")"
  done' | tee /dev/stderr | awk '$2 != 200 { bad = 1 } END { exit bad }'
tailscale serve status
systemctl is-active inbox-sync
test "$(docker inspect -f '{{.State.Health.Status}}' email-rlm-postgres-1)" = healthy
mountpoint /var/lib/klaim/emails
test -s /etc/cron.d/inbox-zero-backup
gunzip -t backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
echo VERIFY OK
```

From a machine outside the server, the Funnel check of the 2026-08-04 plan
(Task 5 Steps 4 and 5), as a validation request only, never a fake
notification:

```bash
PUB_IP=$(dig +short klaim-emails.tail4e09e.ts.net @8.8.8.8 | tail -1)
curl -s -X POST -w ' %{http_code} %{content_type}\n' --resolve "klaim-emails.tail4e09e.ts.net:8443:$PUB_IP" \
  "https://klaim-emails.tail4e09e.ts.net:8443/api/outlook/webhook?validationToken=reachability-test"
# expect: reachability-test 200 text/plain
curl -s -o /dev/null -w '%{http_code}\n' --resolve "klaim-emails.tail4e09e.ts.net:8443:$PUB_IP" \
  "https://klaim-emails.tail4e09e.ts.net:8443/login"
# expect: 404 (Tailscale, not the app)
```

## Rollback

Only if the new version fails and the fix is not in the deploy bundle. **Do
not** use the teardown at the end of the 2026-08-04 plan; it deletes the
deployment. The script puts the old compose file and `.env` back, and restores
the pre-upgrade dump only if the new version's migrations changed the
database (more than the 231 rows `d9fed12` knows) and only after the dump
passes its checks. It then starts web, waits for it to answer, and only then
starts cron, because the `d9fed12` cron has no wait-for-web and would
otherwise miss its first `watch/all` pass for 6 hours. Run the verify script
above afterwards with `d9fed12` and `231/231` in place of `2d05a4c` and
`334/334`, and with only the six endpoints the `d9fed12` cron calls.

```bash
set -euo pipefail
cd /opt/inbox-zero
DUMP=backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
grep -q 'image: ghcr.io/elie222/inbox-zero:d9fed12' docker-compose.yml.d9fed12
test -s .env.d9fed12
docker image inspect ghcr.io/elie222/inbox-zero:d9fed12 >/dev/null

docker compose stop web cron
cp -p docker-compose.yml.d9fed12 docker-compose.yml
install -m 600 .env.d9fed12 .env
docker compose config -q

APPLIED=$(docker compose exec -T db psql -U postgres -d inboxzero -At -c 'select count(*) from _prisma_migrations')
if [ "$APPLIED" != 231 ]; then
  test -s "$DUMP"
  gunzip -t "$DUMP"
  docker compose exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 \
    -c 'DROP DATABASE inboxzero WITH (FORCE)' -c 'CREATE DATABASE inboxzero'
  gunzip -c "$DUMP" | docker compose exec -T db psql -U postgres -d inboxzero -v ON_ERROR_STOP=1 -q -o /dev/null
  test "$(docker compose exec -T db psql -U postgres -d inboxzero -At -c 'select count(*) from _prisma_migrations')" = 231
fi

docker compose up -d web
for i in $(seq 1 120); do
  curl -fs -o /dev/null --max-time 10 http://127.0.0.1:3000/login && break
  sleep 5
done
curl -fs -o /dev/null --max-time 10 http://127.0.0.1:3000/login
docker compose up -d cron
echo "ROLLED BACK to d9fed12"
```

The db, redis and serverless-redis-http containers keep running throughout;
only web and cron are recreated. Messages that arrived between the upgrade and
a rollback are not lost from the mailbox (Inbox Zero reads mail live from
Graph), but any rules or settings changed in the new version are.
