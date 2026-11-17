# Budgets & Alerts

OBEY API Gateway enforces provider budgets and virtual-key budgets, and can notify you before and when they hit their limits. This page documents the complete enforcement behavior — thresholds, what happens at 100% in each scope, windows and resets — plus the budget-alert webhook system that delivers the events.

---

## Thresholds & Semantics

Every budget has two threshold lines, evaluated after spend is durably accrued:

- **Warn** (default 80% of the limit) — fires a `budget.warning` event the first time spend crosses it in a window
- **Exhausted** (fixed 100% of the limit) — fires a `budget.exhausted` event when spend meets or crosses the limit; this is the enforcement line the gateway already applies

```text
0% ──────────────── 80% (warn, default) ──────────────── 100% (exhausted, fixed)
                      budget.warning                        budget.exhausted + enforcement
```

Rules:

- Exhaustion is inclusive: `spent >= limit` counts (a spend that lands exactly on the limit exhausts the budget).
- Each threshold fires **once per budget window**; crossing 80% repeatedly in the same window produces one warning, not one per request.
- A single accrual that jumps from below the warn line straight to the limit fires both events: `budget.warning` then `budget.exhausted`.
- A budget with no limit configured emits nothing — no limit, no percentage.
- Threshold evaluation runs off the request path (inside the spawned tasks that already persist spend), never adding latency to requests.

### Per-Provider Override

Providers can override the warn line per budget (the exhausted line is fixed at 100 by definition):

```yaml
providers:
- name: "openai"
budget:
limit_usd: 50.0
reset_policy: manual
alert_threshold_percent: 90 # 1-100; default 80
```

`alert_threshold_percent` accepts 1-100; omit it (or leave the admin-panel field blank) for the default 80.

### Virtual Keys

Virtual keys use the **fixed 80/100 defaults** — there is no per-key threshold override. The per-key `budget_limit_usd` itself is the tuning knob: set the limit where you want the warning to land, since the warning always fires at 80% of it.

---

## 100% Enforcement Per Scope

What actually happens when a budget exhausts depends on the scope:

| Scope | At 100% of limit | Caller-visible effect |
|-------|------------------|-----------------------|
| **Provider budget** | The provider is **budget-skipped**: routing excludes it from subsequent requests (error class `budget_skip`) until the window resets or an admin resets spend | Requests still succeed via other providers/model groups; the dashboard shows the exhausted badge |
| **Virtual-key budget** | The gateway returns **`429` to the caller** (`USD budget exhausted` / `Token budget exhausted`) on subsequent requests through that key | The caller is blocked until the window resets or an admin resets spend |

Provider budget-skip is a routing decision — the request is re-routed, not failed, when alternatives exist. Virtual-key exhaustion is a hard rejection at the gateway — the request never reaches a provider.

---

## Windows & Resets

### Lazy Rollover

Provider `reset_policy` and virtual-key `budget_window` control when spend resets to zero:

| Policy | Resets at | Applies to |
|--------|-----------|------------|
| `daily` | Next UTC midnight | Providers & virtual keys |
| `weekly` | Next UTC Monday midnight | Providers & virtual keys |
| `monthly` | Next UTC 1st of month, 00:00 UTC | Providers & virtual keys |
| `manual` | Never automatically; admin reset only | Providers (default) |
| lifetime (omit) | Never automatically; admin reset only | Virtual keys |

Rollover is **lazy**: it happens on the next dispatch/usage after expiry, with no background timers. A restart does not miss a rollover — the next request after restart performs it.

### Admin Resets

Administrators can zero spend at any time:

```bash
# Provider budget reset (zero spend + clear budget_skip; returns previous spend)
curl -X POST http://localhost:8080/admin/providers/openai/budget/reset

# Virtual-key spend/token counters reset (usage history preserved)
curl -X POST http://localhost:8080/admin/keys/{id}/reset
```

Both are also available in the admin panel.

### Re-Arm & Reset Events

A window rollover or admin reset does two things:

1. Spend resets to zero and enforcement clears (provider un-skipped, key unblocked).
2. Threshold events **re-arm**: warn and exhausted can fire again in the new window.

When the subsystem is active, resets also emit a `budget.reset` event:

- A **lazy window rollover** emits `budget.reset` only if the prior window was exhausted (the provider had been budget-skipped).
- An **admin reset** always emits `budget.reset`.
- The payload distinguishes the source: `reset_source: "window_rollover"` vs `"admin"` (see event catalog below).

---

## Event Catalog

Deliveries are `POST` with a JSON body shaped `{"id","type","created_at","signed","data":{...}}`. Field names and shapes are byte-stable; `data` fields are omitted when they don't apply to the event type. `"signed"` is `true` when the receiving endpoint has a secret, `false` for unsigned delivery (examples below show the unsigned form).

### `budget.warning`

Spend crossed the warn threshold (default 80%, or the provider's `alert_threshold_percent`) for the first time this window:

```json
{"id":"00000000-0000-4000-8000-000000000001","type":"budget.warning","created_at":"2025-01-01T00:00:00Z","signed":false,"data":{"scope":"provider","name":"openai","limit_usd":10.0,"spent_usd":8.0,"percent":80,"window":"daily","window_start":1735689600}}
```

| `data` field | Meaning |
|--------------|---------|
| `scope` | `"provider"` or `"virtual_key"` |
| `name` | Provider name or virtual-key name |
| `key_id` | Virtual-key id (provider events omit it); never the `vk_` value |
| `limit_usd` / `spent_usd` | Configured USD limit and current-window spend at evaluation time |
| `percent` | Warn threshold crossed (warnings only) |
| `window` | `"daily"`, `"weekly"`, `"monthly"`, `"manual"`, or `"lifetime"` |

### `budget.exhausted`

Spend met or crossed the limit for the first time this window (`percent` is warn-only and absent):

```json
{"id":"00000000-0000-4000-8000-000000000002","type":"budget.exhausted","created_at":"2025-01-01T00:00:00Z","signed":false,"data":{"scope":"virtual_key","name":"ci-runner","key_id":"key_123","limit_usd":5.0,"spent_usd":5.0,"window":"lifetime"}}
```

### `budget.reset`

The budget re-armed — a lazy window rolled over (prior window exhausted) or an admin zeroed spend. Carries the **new** window anchor and the reset source; no spend/percent fields:

```json
{"id":"00000000-0000-4000-8000-000000000003","type":"budget.reset","created_at":"2025-01-02T00:00:00Z","signed":false,"data":{"scope":"provider","name":"openai","window":"daily","window_start":1735776000,"reset_source":"window_rollover"}}
```

| `data` field | Meaning |
|--------------|---------|
| `window_start` | UTC epoch seconds of the NEW window anchor |
| `reset_source` | `"window_rollover"` or `"admin"` (reset events only) |

### `webhook.test`

Sent by the admin panel's test-send control. Same envelope shape with a synthetic body; single attempt, no retries:

```json
{"id":"00000000-0000-4000-8000-000000000004","type":"webhook.test","created_at":"2025-01-01T00:00:00Z","signed":false,"data":{"scope":"test","url":"https://hooks.example.com/budget-alerts"}}
```

`webhook.test` is not a configurable event-filter value — it exists only for test sends.

---

## Verifying Signed Deliveries (Standard Webhooks)

Endpoints with a secret are signed with the [Standard Webhooks](https://standardwebhooks.com) scheme, so off-the-shelf receiver libraries verify deliveries without custom code.

### Headers

| Header | Meaning |
|--------|---------|
| `webhook-id` | The event's `id` (UUID v4, fresh per event) |
| `webhook-timestamp` | UTC epoch seconds, fresh per attempt |
| `webhook-signature` | `v1,` + base64(HMAC-SHA256) |

### Signature Construction

The HMAC is computed over `"{id}.{timestamp}.{body}"` — the `webhook-id` header value, a literal `.`, the `webhook-timestamp` header value, another `.`, then the raw request body bytes. Per the official [Standard Webhooks spec](https://github.com/standard-webhooks/standard-webhooks), the header value is prefixed `v1,` (comma), and the HMAC **key** is the configured secret **base64-decoded** after stripping an optional `whsec_` prefix:

```text
key       = base64_decode(strip_prefix("whsec_", secret))
signature = "v1," + base64(HMAC-SHA256(key, id + "." + timestamp + "." + body))
```

### Verification Recipe

Given a captured delivery (headers + raw body — e.g., logged by your receiver), verify it with a constant-time comparison in Python (`hmac.compare_digest`):

```bash
# headers.txt contains the three webhook-* headers; body.json is the raw request body
python3 - "$WEBHOOK_SECRET" <<'EOF'
import base64, hashlib, hmac, re, sys

secret = sys.argv[1]
key = base64.b64decode(secret.removeprefix("whsec_"))  # spec: decode after prefix strip

headers = open("headers.txt", encoding="utf-8").read()
def header(name):
    m = re.search(rf"(?im)^{name}:\s*(\S+)", headers)
    if not m:
        sys.exit(f"missing header: {name}")
    return m.group(1)

signing_input = b".".join([
    header("webhook-id").encode(),
    header("webhook-timestamp").encode(),
    open("body.json", "rb").read(),
])
expected = "v1," + base64.b64encode(hmac.new(key, signing_input, hashlib.sha256).digest()).decode()
received = header("webhook-signature")

# Constant-time comparison — never `==` in a real receiver.
print("valid" if hmac.compare_digest(expected, received) else "invalid")
EOF
```

Also enforce a **timestamp tolerance** (e.g., reject deliveries whose `webhook-timestamp` is more than 5 minutes from now): the gateway refreshes the timestamp per attempt, so a small window stops replay of captured deliveries.

**Libraries:** official `standard-webhooks` receiver libraries exist for Go, Node/TypeScript, Python, Java, Rust, PHP, Ruby, C#, and more — see [github.com/standard-webhooks/libraries](https://github.com/standard-webhooks/libraries) and [standardwebhooks.com](https://standardwebhooks.com).

**Note:** the payload body is the source of truth — there are no custom `X-Obey-*` headers duplicating event data.

---

## Configuration

Webhook endpoints are managed in the admin panel's **Webhooks** tab (URL, secret, event filters, test send, delivery ledger):

![Webhooks Admin](images/admin-webhooks.png)

### YAML

```yaml
webhooks:
endpoints:
- url: "https://hooks.example.com/budget-alerts" # https-only (see allowlist)
secret: "whsec_<placeholder>" # Standard Webhooks HMAC key; omit for unsigned
events: ["budget.warning", "budget.exhausted", "budget.reset"] # omit = all
allowed_private_hosts: [] # exact-match hostnames; e.g. ["receiver.lan"]
```

| Option | Description |
|--------|-------------|
| `endpoints` | List of receivers. Each entry: `url` (the endpoint's identity), `secret` (omit or leave empty for unsigned delivery), `events` (omit to receive all event types) |
| `allowed_private_hosts` | Exact-match hostnames where plain `http` and private/LAN addresses are permitted for webhook URLs |

**Dormancy:** there is no `enabled` flag. An absent `webhooks` section or an empty `endpoints` list means the subsystem is fully dormant — no threshold evaluation, no ledger writes, no webhook database activity. One endpoint enables alerts for every existing budget.

**URL validation:** webhook URLs must be `https`. Plain `http` and private/LAN addresses are rejected unless the host **exactly** matches an entry in `allowed_private_hosts` (substring/suffix matches do not count). This is the escape hatch for LAN receivers (e.g., a self-hosted bridge on `http://192.168.1.20:9090/` — add its hostname to the allowlist).

Example with a LAN receiver:

```yaml
webhooks:
endpoints:
- url: "https://hooks.example.com/budget-alerts"
secret: "whsec_<placeholder>"
- url: "http://receiver.lan:8080/hook" # plain http allowed: host is allowlisted
allowed_private_hosts:
- "receiver.lan" # exact hostname match
```

Redirects are never followed: a webhook receiver must answer the POST directly with a 200-299 status. A 3xx response counts as a failed attempt and enters the normal retry schedule.

### Admin Panel — Webhooks Tab

The admin panel's **Webhooks** tab provides full parity with the YAML:

- **Endpoints** table (URL, events, status, actions) with add/edit/delete forms — URL (https-only unless allowlisted), secret (password field; blank = unsigned), per-event checkboxes (`budget.warning` / `budget.exhausted` / `budget.reset`, or "All")
- **Test send** per endpoint — delivers a single `webhook.test` event through the same signing pipeline and reports the observed HTTP status or error
- **Failing indicator** — an endpoint shows a failing state when its last 3 delivery attempts are all `failed`/`parked`
- **Private Host Allowlist** editor (exact hostnames, same semantics as YAML)
- **Recent Deliveries** — newest 50 delivery attempts per endpoint (or all endpoints), filterable, from the delivery ledger

The **Providers** tab exposes the per-provider **Alert Threshold (%)** field alongside budget limit and reset policy (blank = default 80, valid 1-100).

### Secrets Handling

- Secrets are **masked** in admin GET responses (`[configured]` sentinel — the value is never echoed). This covers the Webhooks tab GET and the full-config GET (`/admin/config`), which also treats a returned `[configured]` sentinel as "preserve the stored secret" on save.
- Saving with the mask returned unchanged **preserves** the stored secret for that endpoint; enter a new value to replace it, or blank to switch to unsigned.
- Secrets never appear in webhook payloads, ledger rows, or logs. Virtual keys are identified by id and name only — never the `vk_` value.
- Config export (`/admin/config/export`) carries **no webhook secrets**: endpoint URLs are kept, secrets are stripped to null — re-importing an exported file yields unsigned endpoints until you re-enter each secret.

### Unsigned Mode

An endpoint with no secret (empty/omitted in YAML, blank in the admin form) receives **unsigned** deliveries: no `webhook-id`/`webhook-timestamp`/`webhook-signature` headers, and the payload's `"signed": false`. Use it for receivers you control on a trusted network; use a secret everywhere else.

---

## Delivery Semantics

- **Retries:** a failed delivery attempt (non-2xx, timeout, connection error) retries at most **4 attempts total** — immediately, then after 30 s, 2 m, and 10 m. After that the delivery is **parked** in the failed state in the ledger (visible in the admin panel).
- **Ledger:** every event and every per-attempt outcome is recorded durably in `webhooks.db` (sibling of `logs.db`), queryable via `GET /admin/webhooks/deliveries?endpoint=<url>` and visible in the admin panel. Retention is bounded to the newest 500 events.
- **Event filtering:** an endpoint with an `events` list only receives the listed types. If the subsystem is active but no endpoint subscribes to an emitted type, the event is still ledger-recorded with outcome `skipped_no_endpoints`.
- **Hot reload:** webhook config changes apply to subsequent deliveries without a restart (config reload or admin save). In-flight retry chains run to completion (bounded, ≤ 13 minutes).
- **Test send:** single attempt, no retries, echoes the observed status code or error class back to the operator.

---

## Troubleshooting

| Symptom | Cause / Fix |
|---------|-------------|
| Deliveries marked `parked` after a restart | Restart does not resume in-flight retry chains — they are parked visibly at startup so the failure stays observable. The events are in the ledger; re-trigger via test send or wait for the next event. |
| Endpoint shows a **failing** indicator | The endpoint's last 3 delivery attempts are all `failed`/`parked`. Check the receiver is up and accepting 2xx. |
| Duplicate `budget.warning` after a mid-window restart | Expected bounded behavior: fired-state is in-memory and re-derived at startup from durable spend; a restart mid-window may cost at most one duplicate warning per budget (the next accrual after restart can re-fire it). `budget.exhausted` is always re-derived and never duplicates. |
| `http://` LAN receiver rejected at save | Add the receiver's **exact hostname** to `allowed_private_hosts` (YAML or the admin panel's Private Host Allowlist). Substring/suffix entries don't match. |
| Unsigned deliveries when you expected signed | The endpoint has no secret configured. Set one (YAML `secret:` or the admin form) to switch to signed delivery. |
| Signature verification fails | The `webhook-signature` HMAC covers `"{id}.{timestamp}.{body}"` with the raw body bytes — ensure your verifier reads the exact request body (no re-serialization) and the same secret. Timestamps refresh per attempt. |

---

## Future Work

A **Prometheus metrics bridge** for budget alert events is deliberately not shipped — events are surfaced via the delivery ledger, admin panel, and dashboard. A metrics bridge can be added later without redesign.

---

## Next Steps

- [Configuration](Configuration) — full config reference
- [Virtual Keys](Virtual-Keys) — key management details
- [Admin Panel & Dashboard](Admin-Panel-and-Dashboard) — Webhooks tab and alerts panel
