# Anthropic Messages Front Door

Beyond Chat Completions and the Responses API, OBEY exposes a native **Anthropic Messages** surface at `/v1/messages` — the wire format used by Claude Code and the Anthropic SDKs. Requests are translated into the gateway's internal chat format, routed through the normal failover / guardrail / caching / virtual-key pipeline, and the provider's response is synthesized back into a Messages-shaped object or SSE stream. The routes are on by default; no configuration is needed.

For the request-field compatibility matrix and a Claude Code quickstart, see the README's [Anthropic Messages API](https://github.com/fdanobey/OBEY-api-gateway#anthropic-messages-api) section.

---

## Endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/v1/messages` | Create a message (streaming + non-streaming) |
| `POST` | `/v1/messages/count_tokens` | Estimate input tokens for a request |
| `GET` | `/v1/models` | List models; returns the Anthropic `{data:[{type:"model",id,display_name,created_at}]}` shape when the request carries an `anthropic-version` header or `?beta=true` query — otherwise the OpenAI shape |
| `HEAD` | `/api/hello` | Claude Code connection-warming probe; empty `200` body, liveness-class (no auth, no policy, no logging side-effects) |

Unknown model groups on `/v1/messages` are rejected with `404 not_found_error` (`model: <name> was not found`), mirroring the chat handler.

## Authentication

When [Virtual Keys](Virtual-Keys) enforcement is enabled, Messages requests authenticate with a virtual key:

- `Authorization: Bearer vk_…` — accepted everywhere in the gateway
- `x-api-key: vk_…` — accepted **only** on `/v1/messages` and `/v1/messages/count_tokens` (the Anthropic-style credential header); Bearer wins when both are present

Rejections are Anthropic-shaped: missing/invalid key → `401 authentication_error`, expired/revoked key or model-access denial → `403 permission_error`, budget exhaustion or per-key rate limit → `429 rate_limit_error`.

Subscription OAuth (Claude Pro/Max accounts) is intentionally unsupported — Anthropic bans accounts routing subscription credentials through third-party gateways. Virtual keys are the supported credential.

## Header semantics

| Header | Behavior |
|--------|----------|
| `anthropic-version` | Required on `/v1/messages` and `/v1/messages/count_tokens`; any value is accepted (missing → `400 invalid_request_error`). On the Mantle passthrough path the value is forwarded verbatim upstream (defaulting to `2023-06-01` when absent on internal calls). Also selects the Anthropic `/v1/models` shape. |
| `anthropic-beta` | Open comma-separated list: tolerated and ignored on the translation path (no allowlist, so new Claude Code betas never break parsing). On the Mantle passthrough path the value is forwarded verbatim upstream; multiple header lines are comma-joined in arrival order. |

## Streaming (SSE)

Non-passthrough streaming responses are re-emitted as Anthropic SSE events in the documented order:

```
message_start
└─ per content block: content_block_start → content_block_delta* → content_block_stop
└─ message_delta (stop_reason + cumulative usage)
└─ message_stop
```

- `message_start` is emitted eagerly on the first delta (or ahead of `finish`/`error` on an empty stream), carrying the message scaffold with input-side usage.
- `content_block_delta` payloads: `text_delta`, `input_json_delta` (`partial_json` fragments are forwarded verbatim, never parsed mid-flight), `thinking_delta`, `signature_delta`.
- A delta never emits unless its block is open; a block closes when a delta of a different kind (or a different tool-call index) arrives, so interleaved text/tool/thinking streams are sequenced correctly.
- `ping` events are emitted as keep-alives on the configured keep-alive interval (falling back to the chunk-timeout interval, clamped to ≥ 1 s, when keep-alive is disabled).
- Post-200 failures arrive as an `event: error` frame after any open block is closed.

When the selected provider is a Bedrock Mantle Messages-family model, the upstream Anthropic SSE wire is relayed verbatim instead of being re-synthesized.

## Bedrock Mantle native passthrough

Requests dispatched to Mantle Messages-family models (`anthropic.claude*` model IDs on API-key/Mantle Bedrock providers) bypass chat translation: the original client JSON body is forwarded verbatim to the Mantle `/anthropic/v1/messages` endpoint with the client's `anthropic-version` and `anthropic-beta` headers, and the raw upstream wire (JSON or SSE) is relayed unchanged to the client. The passthrough context travels out-of-band (a task-local scoped to the dispatch), so no other provider's request body can ever carry Anthropic markers.

## Error shape

Every failure leaving the Messages surface uses the Anthropic error envelope `{"type":"error","error":{"type":"…","message":"…"}}`, with key material redacted from messages:

| HTTP | `error.type` | Typical cause |
|------|--------------|---------------|
| 400 | `invalid_request_error` | Malformed JSON, missing `anthropic-version`, translator rejections (hosted tools, `document` blocks, `context_management`) |
| 401 | `authentication_error` | Missing/invalid virtual key; upstream 401 |
| 403 | `permission_error` | Expired/revoked key, model-access denial, guardrail policy violation; upstream 403 |
| 404 | `not_found_error` | Unknown model group; upstream 404 |
| 413 | `request_too_large` | Context capacity exceeded; upstream 413 |
| 429 | `rate_limit_error` | Budget exhaustion, per-key rate limit; upstream 429 |
| 500 | `api_error` | Upstream 5xx (non-overload), all-providers-failed |
| 529 | `overloaded_error` | TTFB/total/chunk timeout, open circuit breaker, guardrail unavailable; upstream 502/503/504/529 |

Timeout-class failures (TTFB, total, chunk timeouts), open circuit breakers, and upstream 502/503/504/529 map to `overloaded_error`; upstream 4xx map onto the matching client-error type; everything else maps to `api_error`.

## count_tokens

`POST /v1/messages/count_tokens` translates the request exactly like `/v1/messages` and counts the resulting chat body with the gateway's tokenizer for the group's primary model. The response is `{"input_tokens": <estimate>}`. Unsupported capabilities (hosted tools, `document` blocks, `context_management`) are rejected with the same `400 invalid_request_error` messages as the main endpoint.

## Logging

Messages-front-door requests are logged with two extra columns, visible in the dashboard:

- `client_protocol` — `anthropic` for `/v1/messages` requests (`NULL` = chat)
- `claude_session_id` — taken from `x-claude-code-session-id`, then `x-claude-code-agent-id`, then `metadata.user_id` as a last resort

The log row `path` is `/v1/messages`, distinguishing front-door traffic from `/v1/chat/completions`.

## Compatibility matrix

| Capability | Status | Notes |
|------------|--------|-------|
| `text` content blocks | Supported | Plain string and typed-block content |
| `image` content blocks | Supported | Base64 sources become `data:` URLs; URL sources pass through |
| `tool_use` / `tool_result` blocks | Supported | Multi-turn tool history maps to chat `tool_calls` / `tool` messages |
| `thinking` + replayed `thinking` / `redacted_thinking` | Supported | `thinking` config feeds [Reasoning Compatibility](Reasoning-Compatibility); replayed blocks preserved verbatim, stripped on model change |
| `system` (string or text-block array) | Supported | Becomes a single leading system message |
| `stop_sequences` | Supported | Maps to chat `stop`; a hit maps back to `stop_reason: "stop_sequence"` |
| `tool_choice` (incl. `disable_parallel_tool_use`) | Supported | `auto`/`any`/`none`/`tool` map to chat equivalents |
| Hosted tools (`web_search`, `computer`, `code_execution`, `text_editor`, `bash`, `mcp_connector`) | Rejected 400 | `tool type '<name>' is not supported` — error names the tool; date-suffixed variants and unknown tool types are rejected the same way |
| `document` content blocks | Rejected 400 | `content block type 'document' is not supported` |
| `context_management` | Rejected 400 | `context_management is not supported` |
| `pause_turn` stop reason | Never synthesized | Synthesized stop reasons are `end_turn`, `max_tokens`, `stop_sequence`, `tool_use`, and `refusal` |
| Subscription OAuth (Claude Pro/Max accounts) | Intentionally unsupported | Anthropic bans accounts routing subscription credentials through third-party gateways |

## Related

- [Virtual Keys](Virtual-Keys) — the supported credential for the front door
- [Reasoning Compatibility](Reasoning-Compatibility) — thinking translation and replay
- [Streaming](Streaming) — SSE reliability the synthesized streams build on
- [Assistants & Responses API](Assistants-and-Responses-API) — the other protocol front doors
- [Providers](Providers) — Bedrock Mantle provider configuration
