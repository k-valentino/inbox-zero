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

## Upgrade procedure (as run)

```bash
ssh root@37.27.1.23
cd /opt/inbox-zero
# keep the old files
cp -p docker-compose.yml docker-compose.yml.d9fed12
install -m 600 .env .env.d9fed12
# from this repo: scp deploy/klaim/docker-compose.yml root@37.27.1.23:/opt/inbox-zero/docker-compose.yml
docker compose config -q
docker compose pull web            # only web: a bare pull would move postgres/redis/latest tags
docker compose stop web cron
umask 077
docker exec inbox-zero-db-1 pg_dump -U postgres inboxzero | gzip > backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
gunzip -t backups/inboxzero-pre-upgrade-2026-12-07.sql.gz && test -s backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
docker compose up -d web cron
```

The `d9fed12` image stays on the server for rollback. The pre-upgrade dump
matches the nightly job's `*.sql.gz` prune, so it is deleted after 14 days;
copy it elsewhere if it must be kept longer.

## Rollback

Only if the new version fails and the fix is not in the deploy bundle. The
migrations ran when web started, so the database must go back to the
pre-upgrade dump before the old image starts. **Do not** use the teardown at
the end of the 2026-08-04 plan; it deletes the deployment.

```bash
ssh root@37.27.1.23
cd /opt/inbox-zero
docker compose stop web cron
cp -p docker-compose.yml.d9fed12 docker-compose.yml
install -m 600 .env.d9fed12 .env
docker compose config -q
gunzip -t backups/inboxzero-pre-upgrade-2026-12-07.sql.gz
docker compose exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 \
  -c 'DROP DATABASE inboxzero WITH (FORCE)' -c 'CREATE DATABASE inboxzero'
gunzip -c backups/inboxzero-pre-upgrade-2026-12-07.sql.gz \
  | docker compose exec -T db psql -U postgres -d inboxzero -v ON_ERROR_STOP=1 -q -o /dev/null
docker compose exec -T db psql -U postgres -d inboxzero -At \
  -c 'select count(*) from _prisma_migrations'     # expect 231
docker compose up -d web cron
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/api/health   # 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:3000/login        # 200
```

The db, redis and serverless-redis-http containers keep running throughout;
only web and cron are recreated. Messages that arrived between the upgrade and
a rollback are not lost from the mailbox (Inbox Zero reads mail live from
Graph), but any rules or settings changed in the new version are.
