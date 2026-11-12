# Decisions API

OBEY API Gateway exposes a client-facing **decisions** front door for decision-type ("System One") models: models that return typed answers — choices with calibrated probabilities, level scores, yes/no probabilities — instead of generated text. `POST /v1/decisions` (with `/v1/systemone` as an alias) speaks the System One wire contract spoken by Jev (TypeSafe), Laya (Convai Innovations), and wire-compatible vendors including Drex, Clef Flash/Omni, Decider, and Clairic.

Existing System One SDK clients switch by pointing the base URL at the gateway and using a gateway [virtual key](Virtual-Keys). Decision traffic rides the same authentication, budget, rate-limit, logging, dashboard, and error surfaces as chat traffic.

---

## Endpoint

```text
POST /v1/decisions
POST /v1/systemone   (alias — identical behavior, same handler)
```

Wire shape: `{model, state, questions}` → `{answers, usage}`.

```bash
curl http://localhost:8080/v1/decisions \
  -H "Authorization: Bearer vk_..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "auto",
    "state": {"messages": [{"role": "user", "text": "..."}]},
    "questions": {
      "frustration": {
        "type": "score",
        "instructions": "Rate user frustration",
        "criteria": {"levels": ["calm", "tense", "angry"]}
      },
      "escalate": {
        "type": "choice",
        "instructions": "Should this conversation escalate?",
        "criteria": {"options": ["yes", "no"]}
      }
    }
  }'
```

Response (HTTP 200):

```json
{
  "model": "jev-1.14.0",
  "answers": {
    "frustration": {
      "type": "score",
      "score": 1.05,
      "confidence": 0.92,
      "probabilities": {"calm": 0.1, "tense": 0.8, "angry": 0.1},
      "legend": {}
    },
    "escalate": {
      "type": "choice",
      "choice": "no",
      "probabilities": {"yes": 0.03, "no": 0.97},
      "confidence": 0.97
    }
  },
  "usage": {"input_tokens": 307, "output_tokens": 12}
}
```

Rules:

- `model` (string), `state` (any JSON value), and `questions` (map of caller-chosen ids to typed question objects) are required. A missing field, an empty `questions`, or a non-object `questions` returns `400` naming the field — no provider is contacted.
- `choice` (criteria map), `score` (ordered criteria array), and `noul` (optional criteria) questions pass through unmodified; answers return under the caller's original question ids.
- The provider's `model`, `answers`, and `usage` fields return unmodified — no answer rewriting, no probability renormalization. When `auto`/alias resolution occurred, the response `model` field reports the **resolved** concrete id (alias-drift visibility).
- Authentication, model access, budget, and rate limits ride the existing virtual-key middleware exactly as for sibling `/v1` routes.

## Provider Configuration

Decision providers are ordinary `providers:` entries — no new top-level config section. Three types:

| Type | Kind | Serves |
|------|------|--------|
| `jev` | family | Jev (TypeSafe) endpoints |
| `laya` | family | Laya (Convai Innovations) endpoints |
| `systemone` | generic | Any other wire-compatible vendor or self-hosted endpoint (Drex, Clef Flash/Omni, Decider, Clairic, Jev-compatible replicas) |

### Family provider (jev / laya)

```yaml
providers:
  - name: "jev-typesafe"
    type: "jev"
    base_url: "https://api.typesafe.ai"
    api_key_env: "JEV_API_KEY"     # Env var name, not the key itself
    timeout_seconds: 30
```

### Generic provider (systemone)

`manual_models` is **required** for `systemone` providers — explicit model ids are that type's only routing contract.

```yaml
providers:
  - name: "drex-generic"
    type: "systemone"
    base_url: "https://api.drex.example.com"
    api_key_env: "DREX_API_KEY"
    manual_models:
      - "drex-2.1"
    timeout_seconds: 30
```

Providers can also be added through the admin panel Providers UI (the type dropdown includes Jev, Laya, and System One); config hot-reload adds or removes decision providers without a restart.

## Model Resolution

**Family providers (`jev` / `laya`)** route by family token: a word-delimited, case-insensitive `jev` or `laya` token anywhere in the requested model id (e.g. `jev-1.14.0`, `typesafe/jev-1.13`, `laya-2.0.0`).

- `model: "auto"`, bare family aliases (`jev`, `laya`), and family-prefixed aliases resolve via discovery against the provider's `GET /v1/models` (TTL-cached, latest-versioned id wins). The resolved id is echoed in the response `model` field.
- Concrete family ids forward pinned, after family-membership verification.

**Generic providers (`systemone`)** have **no auto resolution**: the request `model` must exactly match a configured `manual_models` entry; matched ids forward pinned. `auto` is rejected with `400` naming the explicit-id requirement. (Alias conventions of unknown vendors are undocumented, so explicit ids are the safe contract.)

**Failover:** when multiple decision providers can serve the same family or id, candidates are ordered by existing provider priority; a failed try fails over to the next same-family/same-id candidate. Cross-family substitution never happens. Every failed try is recorded in the attempt ledger and visible in logs/dashboard like chat attempts.

When no matching decision provider exists, the gateway returns `404`-class `invalid_request_error` naming the model.

## Model Listing (`GET /v1/models`)

- `manual_models` entries of decision providers appear in `GET /v1/models` through the existing manual-models pipeline.
- Family providers without `manual_models` **may omit** their models from the list — discovery stays an internal resolution mechanism for family providers, not a listing guarantee.
- `systemone` providers always list their `manual_models` (which are required for that type).
- Decision models are **not** chat-routeable: requesting one through `/v1/chat/completions` is rejected with the standard model-not-found error — no silent chat-shaped answering of decision models.

## Error Semantics

| HTTP | Cause |
|------|-------|
| 400 | Gateway validation (missing/invalid `model`/`state`/`questions`), or `auto` on a `systemone` provider; upstream 400 passes through with the provider's message (deterministic client error — no retry, no failover) |
| 404 | `invalid_request_error` — unknown model, or no decision provider configured |
| 413 | Upstream payload-too-large; response carries guidance to reduce `state` size |
| 422 | Upstream validation failure (the System One ecosystem's documented validation status); the provider's message passes through. Gateway-originated validation uses 400 |
| 502 | Upstream 401/403 (provider credential problem — message names the provider, never the key); all candidates exhausted (aggregated error) |
| 502/503 | All same-family candidates failed after retries — the gateway's standard aggregated-error JSON listing per-attempt providers and status codes, consistent with chat failover |

Transient upstream statuses (family-defined: 429 and 529 for jev; 429, 529, and 503 for laya; 429/503/529 for generic systemone) retry within the existing bounded backoff policy honoring `Retry-After`; on budget exhaustion the request fails over to the next candidate. Timeouts fail over without a same-provider retry and surface as timeout-class attempts. The provider's configured `timeout_seconds` is a hard per-request budget.

## Privacy

`state` and `questions` carry user text and are **never logged** — not in request-log bodies (even with body logging enabled), not in telemetry. Decision log rows record trace id, path (`/v1/decisions`), requested and resolved model, provider, status, duration, and the provider-reported `usage.input_tokens`/`usage.output_tokens` only. Provider credentials are resolved from env vars or encrypted storage and never echoed.
