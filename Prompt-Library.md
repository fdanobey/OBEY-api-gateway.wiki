# Prompt Library

OBEY ships a self-hosted, versioned **prompt library**: named chat prompt templates with immutable versions, required change notes, movable environment labels, and `{{variable}}` templating — managed through the admin panel's Prompts tab (or the `/admin/prompt-library` REST surface) and consumed through the existing `/v1/chat/completions` endpoint with a single additive body field. Prompt traffic gets virtual-key enforcement, budgets, failover, request logs, and cost reporting like any chat request, because resolution happens before routing.

The library is dormant by default (schema init only) until the first prompt is created. Storage is a local SQLite file (`prompt_library.database_path`, default `./prompts.db`); no external services are involved.

The admin panel's **Prompts** tab manages prompts, versions, labels, and diffs:

![Prompt Library Admin](images/admin-prompts.png)

---

## Calling a prompt

Send `prompt` instead of (or alongside) `messages` from any OpenAI SDK (non-standard body fields pass through the SDKs' `extra_body` mechanism):

```json
POST /v1/chat/completions
{
  "model": "gpt-4o",
  "prompt": {
    "id": "support-greeting@production",
    "variables": { "customer_name": "Ada" }
  },
  "messages": [ { "role": "user", "content": "Please also check my last invoice." } ]
}
```

Reference forms:

| `prompt.id` form | Resolves to |
|------------------|-------------|
| `name` | newest version carrying the `production` label (label omitted = `production`) |
| `name@label` | the version currently carrying that label (`production` / `staging` / `development`) |
| uuid | same as bare name, by prompt id |
| any of the above + explicit `"version": N` | that exact version (pinned) — **only valid with a bare name/id reference** |

Rules:

- **Merge order**: rendered template messages come first; any client `messages` are appended after. All other fields (`model`, `temperature`, …) pass through untouched, and the `prompt` field is stripped before the provider sees the request.
- **Variables**: `{{variable}}` placeholders render with the provided values; missing variables render as empty string (matching the gateway's header-substitution semantics).
- **Errors** (all without contacting any provider):
  - malformed `prompt` field, `variables` not an object, or `version` combined with a label-bearing id → `400 invalid_request_error` naming the field (the label+version combination is rejected as ambiguous)
  - unknown prompt/name/label → `404`-class `invalid_request_error` naming the prompt and label — never a silent fallback to another version
  - library unavailable → `503 api_error`
- **Attribution**: the request-log row records `prompt_id`, `prompt_version`, and `prompt_label`; the admin Logs view offers prompt/version filters. Template content and variable values are never written to request logs (body logging is suppressed for prompt-resolved requests).
- Enforcement (model restrictions, budgets, rate limits) applies to the **merged** request exactly as for any chat request.
- The `prompt` field is only supported on `/v1/chat/completions`; the Responses and Messages front doors reject it with a 400.

## Versioning model

- **Create** a prompt (lowercase-kebab name, 1–100 chars; template 1–100,000 bytes) → version 1 carries the `production` label automatically. `latest` is virtual — always the newest version, never stored, never promotable.
- **Every save is a new immutable version** with a required change note (1–500 chars). Existing versions stay retrievable and callable forever. Editing the prompt's name is done in the same save (name changes are atomic with the version insert).
- **Promote** by moving a reserved label (`production` / `staging` / `development`) to any version — a single atomic transaction with an auditable promotion row (from-version, to-version, label, actor, timestamp). Rollback is just a label move back.
- **Diff** any two versions server-side (per-line added/removed/unchanged) via the UI or REST.
- Fixed storage caps (store constants, not config): 1,000 prompts, 100 versions per prompt.

## Admin REST surface

All routes nest under `/admin/prompt-library` behind the existing admin auth layer:

| Method | Path | Purpose |
|--------|------|---------|
| `GET`/`POST` | `/prompts` | list (OpenAI-style envelope, bounded limits) / create |
| `GET`/`DELETE` | `/prompts/{id}` | get / delete (removes prompt + versions) |
| `GET`/`POST` | `/prompts/{id}/versions` | version list (newest-first) / new version `{content, change_note, name?}` |
| `POST` | `/prompts/{id}/diff` | `{from_version, to_version}` → per-line diff |
| `POST` | `/prompts/{id}/promote` | `{label, to_version, actor?}` label move |
| `GET` | `/prompts/{id}/promotions` | promotion audit rows (newest-first) |
| `GET` | `/prompts/{id}/labels` | reserved labels + virtual `latest` |
| `GET`/`PUT` | `/config` | get/set `database_path` (PUT validates, persists, hot-reloads) |

With the library dormant (no prompts ever created) the surface still responds (empty list) so health checks and UI discovery work.

## Configuration

```yaml
prompt_library:
  database_path: ./prompts.db   # default
```

- Validated on load and hot-reload; unknown keys rejected.
- Changing `database_path` hot-reopens the store at the new path without restart and without dropping data in either file.
- Storage caps are fixed constants (1,000 prompts / 100 versions), matching the assistants-store pattern — not operator config.

## Admin UI

The **Prompts** panel covers the full flow: list with search, create/edit with live `{{variable}}` detection preview, version history with change notes, side-by-side diff, per-version label promotion, promotion history, delete with confirmation, and the `database_path` control. The Logging tab gains a prompt_id/prompt_version filter over the attribution columns.
