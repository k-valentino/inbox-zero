# klaim-emails: every AI role on DeepSeek `deepseek-flash` (2026-12-07/08)

Follow-up to `2026-12-07-klaim-upgrade-2d05a4c.md`, same image
(`ghcr.io/elie222/inbox-zero:2d05a4c`). Probed 2026-12-07, applied
2026-12-08. A configuration change only: three lines in
`/opt/inbox-zero/.env`, then web recreated alone.

## What changed

| Role | Before | After |
|---|---|---|
| `DEFAULT_LLMS` | `google:gemini-3.6-flash` | `openai-compatible:deepseek-flash` |
| `ECONOMY_LLMS` | `google:gemini-3.5-flash-lite` | `openai-compatible:deepseek-flash` |
| `CHAT_LLMS` | `openai-compatible:deepseek-v4-pro` | `openai-compatible:deepseek-flash` |
| `NANO_LLMS` | unset → economy | unset → economy → `deepseek-flash` |
| `DRAFT_LLMS` | unset → default | unset → default → `deepseek-flash` |

Unchanged: `LLM_API_KEY` (the DeepSeek key), `OPENAI_COMPATIBLE_BASE_URL=https://api.deepseek.com/v1`,
`GOOGLE_API_KEY` (kept, now unused by any role, so going back is a one-line
change per role). `LOCAL_LLM_THINKING` stays unset. No fallback chain: a
DeepSeek outage or an empty balance stops AI processing until fixed.

How roles resolve at `2d05a4c` (`apps/web/utils/llms/model.ts`): each
`*_LLMS` is a comma list, first usable entry is primary and the rest are
fallbacks; an unset role falls back by type (nano → economy → default; economy,
chat and draft → default). Only a key stored on the user row (`aiApiKey`)
overrides the env: that user then gets their own provider and model. The live
database has one user, with no stored key, provider or model.

## Why it is safe now

In August DeepSeek was ruled out as the default because it had no
`json_schema` response format. DeepSeek's docs still list only `text` and
`json_object`, so this was re-tested with the app's own request shapes:
probes ran in a one-off container of the `2d05a4c` image (its own
`ai@7.0.165`, `@ai-sdk/openai-compatible@3.0.87`, `zod@4.6.6`), with the
provider built as `model.ts` builds it (`supportsStructuredOutputs: true`, so
`response_format: json_schema, strict: true`). The key stayed on the server.
Not covered: the app's own wrappers around the SDK (prompt hardening, the
coalesce middleware, retries and repair), which only make the calls more
forgiving.

| # | Probe (deepseek-flash unless noted) | Result |
|---|---|---|
| S1 | Rule choice, app schema (nullable enum + refine) | pass, picked the right rule |
| S2 | Multi-rule choice (array of {enum, boolean}) | pass, both matching rules |
| S3 | Invented field names the prompt never names | pass: used them, so the schema reaches the model |
| S4 | Same without the word "JSON" in the prompt | pass, not blank |
| S5 | Enum without the natural answer (banana: red/blue/green) | pass: chose from the enum, said yellow was not allowed |
| S6 | Required fields it would rather omit, nullable number | pass, all present |
| S7 | Document-filing schema (3 nullable strings, number, refine) | pass, right folder |
| S8 | Rule-action args (dynamic keys, nested objects) | pass |
| T1 | Tool with `z.literal(true)` → `{"type":"boolean","const":true}` (#3047's zod shape) | pass, valid call |
| T1b | Same tool with the literal `{"type":"boolean","enum":[true]}` | pass, valid call |
| T2 | Multi-step tool round trip, thinking on (generate and stream) | pass: step 1 reasoned, request 2 carried `reasoning_content` back, final answer |
| T3 | Chat turn 2 with earlier reasoning pruned, tools attached (as `api/chat` sends) | pass on flash and on v4-pro |
| T4 | Named `tool_choice` (meeting briefs without search tools), thinking on | accepted every time (DeepSeek's docs say 400; not reproduced); 7 of 8 runs called `finalizeBriefing`, one ended without it and without an error, where the app writes its fallback brief from the guest list |
| T5 | `toolChoice: "none"` with tools attached | pass |
| I1, I3–I5 | Image in a chat message (`image_url`): PNG, JPEG, WebP, GIF, each a different colour | pass: red, blue, green, yellow; v4-pro, chat's old model, answered "Unknown" for the PNG |
| E | `/models`, `/user/balance` | `deepseek-flash`, `deepseek-v4-pro`; 77.71 USD topped up on 2026-12-08 14:00 UTC, after all probes |

`GOOGLE_API_KEY` is only read by `model.ts` (Gemini roles) and
`web-search.ts`; the other Google code at `2d05a4c` is Google Calendar. With no
Google role, nothing calls Gemini.

PDFs, DOCX and other attachments never reach a model as files: the app
extracts their text first (`utils/drive/document-extraction.ts`). There are no
embeddings. Chat image uploads are the only non-text input.

**Reasoning level.** DeepSeek's levels are `none`, `low`, `high`, `max`;
omitted means `high` ([thinking mode guide](https://api-docs.deepseek.com/guides/thinking_mode/),
read 2026-12-07). The openai-compatible provider sends no
`reasoning_effort`, so every role runs at `high`, one below `max`. On a
tiling puzzle, two runs each: omitted 704/730 reasoning tokens, `high`
741/695, `max` 962/931. `LOCAL_LLM_THINKING=off` only adds
`chat_template_kwargs.enable_thinking: false`; DeepSeek ignores it (still 515
reasoning tokens), so it is left unset. Another level would need app code (a
`reasoningEffort` provider option for openai-compatible) or a different
provider.

**What changes for people.** Meeting briefs and the mail app's sender panel
lose web search: `utils/ai/web-search.ts` only has search for OpenAI, Google
and OpenRouter, and the economy role was Google. Both degrade cleanly (briefs
are written from mail and calendar context, the panel says search is
unavailable). No account has meeting briefs switched on today. The owner
accepted this loss before the switch was applied. Chat can now read uploaded
images.

**Limits.** DeepSeek documents a concurrency limit per account (2,500 for
`deepseek-flash`, 429 above it) and no request or token rate limits
([rate limit page](https://api-docs.deepseek.com/quick_start/rate_limit/),
read 2026-12-07); the API sent no rate-limit headers.

## Procedure

As in the upgrade note, `--no-deps` keeps db, redis, serverless-redis-http
(and here cron) out of the operation.

1. Only while `.env.pre-deepseek-2026-12-08` does not exist and `.env` still has the three old role lines from the table: `install -m 600 .env .env.pre-deepseek-2026-12-08` (a new name; `.env.d9fed12` is the upgrade's and stays as is). Never re-run this step after the edit: it would save the new settings as their own rollback.
2. Replace only the `DEFAULT_LLMS`, `ECONOMY_LLMS` and `CHAT_LLMS` lines; check that nothing else in `.env` differs from the backup and that it is still mode 600.
3. `docker compose config -q`, then `docker compose up -d --no-deps web`.
4. A new web container must answer `/api/health` within 3 minutes of the `up` (it takes about 2 to start), otherwise roll back at once.

Verify with the upgrade note's checks that apply: web on `2d05a4c`, its
migrations step completed, `/api/health` and `/login` 200; db, redis,
serverless-redis-http and cron are the very same containers with no restarts;
`tailscale serve status` unchanged; `inbox-sync`, `email-rlm-postgres-1` and
the archive mount untouched. Plus: the role variables inside the web
container, no stored `aiApiKey` in the database, and no env, model or
model-call errors in web's log, again after 10 minutes.

Cron keeps the old values in its environment until it is next recreated; it
only uses `CRON_SECRET`, so that is harmless.

**Applied 2026-12-08 13:46 UTC.** The new web container answered
`/api/health` after 141 s. All checks above passed then, and again 10 minutes
later: web on the new settings with no restarts, and the other four
containers, the Tailscale setup and the neighbours unchanged.

## Rollback

```bash
install -m 600 /opt/inbox-zero/.env.pre-deepseek-2026-12-08 /opt/inbox-zero/.env
cd /opt/inbox-zero && docker compose up -d --no-deps web
```

## Not proven

- Real mail processing: the only mailbox is disconnected (its sign-in expired
  today). Once it is reconnected, check web's log for the first processed
  mails ("Using model" with `deepseek-flash`, no model errors).
- The in-app chat end to end: it needs a sign-in. Ask it something once after
  reconnecting.
