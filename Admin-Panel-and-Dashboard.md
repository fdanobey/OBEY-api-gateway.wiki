# Admin Panel & Dashboard

OBEY API Gateway ships with two embedded web UIs — an Admin Panel for configuration management and a real-time Dashboard for monitoring.

---

## Admin Panel

The Admin Panel provides a visual interface for managing all gateway configuration without editing YAML files.

**URL:** `http://localhost:8080/admin` (configurable via `admin.path`)

![Admin Panel](images/admin-panel.png)

### Tabs

| Tab | Purpose |
|-----|---------|
| **Server Settings** | Host, port, timeouts, TLS, admin auth, dashboard, Prometheus, Codex backend URL |
| **Providers** | Add/edit/remove providers, configure API keys, timeouts, connection pools |
| **Model Groups** | Define model groups, priority ordering, per-model cost and tier |
| **Routing Settings** | Retry policy, Cache-Aware Routing, Reasoning Compatibility, CORS |
| **Smart Routing** | Complexity-aware tier selection, classifiers, cascade, budgets, ONNX assets, simulation |
| **Circuit Breaker** | Failure thresholds, backoff sequences, success thresholds |
| **Logging** | Log levels, retention, body logging, excluded fields |
| **Caching** | Exact cache and semantic cache settings |
| **Compression** | Token compression levels, engines, pipelines, perplexity/ONNX assets |
| **Context** | Context window management, truncation strategy |
| **Streaming** | SSE reliability configuration, keep-alive, truncation retry |
| **Loop Detection** | Session tracking, confidence thresholds, signal weights, enforcement |
| **Virtual Keys** | Key creation, management, budgets, rate limits, admission priority, usage tracking |
| **Webhooks** | Budget-alert endpoints (URL/secret/event filters), test send, delivery ledger, private-host allowlist |
| **Guardrails** | Quick Setup wizard, custom rules, Advanced pipeline configuration |
| **Structured Output** | JSON Schema validation settings, retries, passthrough providers |
| **Persistent Memory** | Memory store config, browser, extraction, vector search, live stats |
| **Model Deprecations** | Deprecation status table, scan-now trigger, per-model overrides, warn window |
| **Tracing** | OpenTelemetry OTLP/HTTP export settings |
| **Cost Reports** | Ledger-backed cost aggregation by day/provider/model/virtual key with CSV/JSON export |
| **Prompts** | Versioned prompt templates, labels, diffs, change notes |

### Configuration Actions

| Button | Action |
|--------|--------|
| **Save** | Validate and apply changes (hot-reload) |
| **Reset** | Revert form to current saved state |
| **Reload Config** | Re-read config.yaml from disk |
| **Export YAML** | Download current config as YAML file |
| **Import YAML** | Upload and apply a YAML config file |

### Authentication

```yaml
admin:
  enabled: true
  path: "/admin"
  auth:
    enabled: true
    username_env: "ADMIN_USERNAME"    # Env var name
    password_env: "ADMIN_PASSWORD"    # Env var name
```

When auth is enabled, all admin endpoints require HTTP Basic Auth. Credentials are resolved from environment variables at runtime.

**No-login local access:** when the gateway binds to a loopback address and admin auth is not explicitly enabled (fresh tray builds default `config.yaml` to `127.0.0.1`), `/admin` and `/dashboard` resolve to loopback-open mode — reachable only from the local machine, with no login prompt. Non-loopback binds (e.g. `0.0.0.0`) require auth: enable it via `ADMIN_USERNAME`/`ADMIN_PASSWORD` env vars, or acknowledge the exposure explicitly with `admin.auth.allow_unauthenticated_non_loopback: true`. (Exception: legacy configs with no admin auth section at all stay open with startup warnings.) The tray shows a one-time-per-start toast when an existing `0.0.0.0` config leaves the admin panel locked.

---

## Dashboard

The Dashboard provides real-time metrics, provider health, and log viewing via WebSocket updates.

**URL:** `http://localhost:8080/dashboard` (configurable via `dashboard.path`)

![Dashboard Overview](images/dashboard-overview.png)

### Tabs

| Tab | Purpose |
|-----|---------|
| **Metrics Overview** | Total requests, avg response time, request rate, active requests, cost, cache hit rate, real-time charts, in-flight requests, recent budget alerts |
| **Provider Health** | Per-provider circuit breaker status, latency, error rates |
| **Cost Breakdown** | Spending by provider and model |
| **Compression** | Token compression events/timelines, tool compression statistics (reduction ratio, pruning, feedback levels, progressive disclosure) |
| **Recent Errors** | Latest error logs with details |
| **Memory** | Persistent memory events timeline (injections, extractions, evictions), event type distribution, namespace activity |
| **Smart Routing** | Classifier status, Jev/Laya endpoints, confidence gates, cascade, budgets, A/B results |
| **Log Viewer** | Searchable, filterable request log table with body viewing |

### Real-Time Metrics

The dashboard connects via WebSocket for live updates (configurable interval):

```yaml
dashboard:
  enabled: true
  path: "/dashboard"
  metrics_update_interval_seconds: 1
```

### Metrics Cards

| Metric | Description |
|--------|-------------|
| **Total Requests** | Cumulative request count since startup |
| **Avg Response Time** | Rolling average latency |
| **Request Rate** | Requests per minute |
| **Active Requests** | Currently in-flight requests |
| **Cumulative Cost** | Total USD spend across all providers |
| **Cache Hit Rate** | `N/A` until first eligible request, then percentage |

### Provider Health

![Provider Health](images/dashboard-provider-health.png)

Shows per-provider:
- Circuit breaker state (Closed/Open/Half-Open)
- Average latency
- Error rate
- Request count

### Cost Breakdown

![Cost Breakdown](images/dashboard-costs.png)

Live cost totals by provider with a trend chart, fed by the metrics WebSocket snapshot.

### Compression

![Compression](images/dashboard-compression.png)

Live token/tool compression savings (latest 500 events), savings timeline, level distribution, and top model/provider dimensions.

### Recent Errors

![Recent Errors](images/dashboard-errors.png)

Final failures and per-attempt rows (failover/retry) with stable error-class labels, status codes, and trace ids.

### Memory

![Memory](images/dashboard-memory.png)

Persistent-memory counters (injections, extractions, evictions), event timeline, event type distribution, and per-namespace activity.

### Smart Routing

![Smart Routing](images/dashboard-smart-routing.png)

Classifier status (heuristic/ML/Jev/Laya), confidence gates, cascade, budgets, and A/B test results.

### Recent Budget Alerts

Within **Metrics Overview**, a panel lists the newest 20 budget alert events (warning / exhausted / reset) from the webhook alert subsystem — event type, scope, and fired-at time, newest first. The feed rides the regular metrics WebSocket snapshot, and events are visible here even when webhook delivery is failing (they come from the delivery ledger).

### In-Flight Requests & Stall Reasons

The dashboard's active-requests view lists currently in-flight requests with a phase badge (pending / primary / retry / failover) and, when a request is momentarily busy on gateway-side work that produces no client output, a **stall-reason pill** explaining the invisible delay:

| Reason | Meaning |
|--------|---------|
| `guardrail scan` / `guardrail review` | Pre-call or post-call guardrail processing |
| `memory recall` | Memory retrieval/injection before dispatch |
| `buffering` | Buffered dispatch — streaming upstream and reassembling SSE before the first client byte |
| `codex search` | Codex web-search round (search + resubmission) |
| `tool disclosure` | Synthetic tool call resolved locally, model resubmitted |
| `reasoning nudge` | Same-provider continuation after a reasoning-only turn |
| `retry backoff` | Backoff sleep before the next same-provider attempt |
| `rate-limit wait` | Waiting for a local provider rate-limit admission token |
| `cache lookup` | Semantic-cache (embedding) lookup before the first provider attempt |
| `smart routing` | Smart-routing planning: classification, internal cache, budget, tiers |

This makes pre-dispatch delays explainable — e.g. a request showing `smart routing` or `cache lookup` is doing visible-nothing-but-real work, not hanging.

### Log Viewer

![Log Viewer](images/dashboard-logs.png)

Features:
- Filter by date range, provider, model, status code, trace ID
- Configurable result limit
- Request/response body viewing (when body logging enabled)

---

## Admin API Endpoints

All admin functionality is also available programmatically:

### Configuration

```bash
# Get current config
curl http://localhost:8080/admin/config

# Update config (validate + write + apply)
curl -X PUT http://localhost:8080/admin/config \
  -H 'Content-Type: application/json' \
  -d '{ ... }'

# Validate without applying
curl -X POST http://localhost:8080/admin/config/validate \
  -H 'Content-Type: application/json' \
  -d '{ ... }'

# Hot-reload from disk
curl -X POST http://localhost:8080/admin/config/reload

# Export YAML
curl http://localhost:8080/admin/config/export

# Import YAML
curl -X POST http://localhost:8080/admin/config/import \
  -H 'Content-Type: application/yaml' \
  --data-binary @config.yaml
```

### Virtual Keys

```bash
curl http://localhost:8080/admin/keys              # List
curl -X POST http://localhost:8080/admin/keys      # Create
curl http://localhost:8080/admin/keys/{id}         # Get
curl -X PATCH http://localhost:8080/admin/keys/{id} # Update
curl -X POST http://localhost:8080/admin/keys/{id}/revoke  # Revoke
curl -X DELETE http://localhost:8080/admin/keys/{id}        # Delete
```

### OAuth

```bash
curl -X POST http://localhost:8080/admin/oauth/openai/login   # Start login
curl http://localhost:8080/admin/oauth/openai/status           # Check status
curl -X POST http://localhost:8080/admin/oauth/openai/logout   # Logout
```

### Webhooks

```bash
# Get webhooks config (secrets masked as [configured]) + endpoint failing state
curl http://localhost:8080/admin/webhooks

# Save the webhooks section (validate + apply; mask sentinel preserves stored secret)
curl -X PUT http://localhost:8080/admin/webhooks \
-H 'Content-Type: application/json' \
-d '{ ... }'

# Single test send (no retries; echoes observed status/error)
curl -X POST http://localhost:8080/admin/webhooks/test \
-H 'Content-Type: application/json' \
-d '{"url": "https://hooks.example.com/budget-alerts"}'

# Recent delivery attempts from the ledger (newest 50)
curl "http://localhost:8080/admin/webhooks/deliveries?endpoint=https%3A%2F%2Fhooks.example.com%2Fbudget-alerts"
```

### Dashboard Data

```bash
curl http://localhost:8080/dashboard/metrics # Current metrics snapshot (incl. recent_budget_alerts)
curl http://localhost:8080/dashboard/errors # Recent errors
curl "http://localhost:8080/dashboard/logs?limit=100&provider=openai" # Filtered logs
```

### Memory

```bash
curl "http://localhost:8080/admin/memory/entries?namespace=user::project::myapp"  # List entries
curl -X POST http://localhost:8080/admin/memory/entries \
  -H 'Content-Type: application/json' \
  -d '{"namespace":"user::project::myapp","memory_type":"fact","content":"Uses React 19"}'
curl -X DELETE http://localhost:8080/admin/memory/entries/{id}            # Delete entry
curl -X DELETE http://localhost:8080/admin/memory/namespaces/{namespace} # Clear namespace
curl http://localhost:8080/admin/memory/stats # Store statistics
curl http://localhost:8080/admin/memory/projects # Detected projects
curl -X POST http://localhost:8080/admin/memory/consolidate # Start background consolidation pass (202 + job_id)
curl http://localhost:8080/admin/memory/consolidation/status # Consolidation job status
```

### ONNX Assets

```bash
curl http://localhost:8080/admin/onnx/status                # Model/runtime readiness
curl -X POST http://localhost:8080/admin/onnx/install \
  -H 'Content-Type: application/json' \
  -d '{"model_path":"./models/perplexity_scorer.onnx"}'    # Install assets
```

### Tool Compression

```bash
# Get current tool compression statistics
curl http://localhost:8080/admin/tool-compression/stats

# Get feedback loop state per model group
curl http://localhost:8080/admin/tool-compression/feedback

# Test compression against a tools array without sending to a provider
curl -X POST http://localhost:8080/admin/tool-compression/test \
  -H 'Content-Type: application/json' \
  -d '{"tools": [...], "model_group": "gpt-4-group"}'
```

### Loop Detection

```bash
# List active sessions (paginated)
curl "http://localhost:8080/admin/loop-detection/sessions?limit=50&offset=0"

# Get full session detail
curl http://localhost:8080/admin/loop-detection/sessions/{session_id}

# Reset a session's enforcement state
curl -X POST http://localhost:8080/admin/loop-detection/sessions/{session_id}/reset

# Aggregate statistics
curl http://localhost:8080/admin/loop-detection/stats
```

### Metrics

```bash
curl -X POST http://localhost:8080/admin/metrics/reset-active  # Reset active request counter
```

### Provider Utilities

```bash
# Test connectivity to a provider (validates URL + auth)
curl -X POST http://localhost:8080/admin/test-connection \
  -H 'Content-Type: application/json' \
  -d '{"provider_name": "openai"}'

# Proxy provider's /v1/models endpoint (for model discovery in the UI)
curl http://localhost:8080/admin/providers/models?provider=openai
```

---

## Hot Reload

Configuration can be changed and applied without restarting the gateway:

1. **Via Admin Panel** — edit settings and click Save
2. **Via API** — `POST /admin/config/reload` to re-read from disk
3. **Via PUT** — `PUT /admin/config` to validate, save, and apply in one call

On reload:
- All circuit breakers are reset
- New provider settings take effect immediately
- Active requests complete with old settings

---

## Prometheus Metrics

For integration with existing monitoring infrastructure:

```yaml
prometheus:
  enabled: true
  path: "/metrics"
```

Exposes standard Prometheus text format at `http://localhost:8080/metrics`.

Key metrics include:
- `obey_api_requests_total{provider, model, status}`
- `obey_api_request_duration_seconds{provider, model}`
- `obey_api_cache_hits_total{tier}`
- `obey_api_circuit_breaker_state{provider}`
- `obey_api_guardrail_stage_executions_total{pipeline, stage, provider, action}`
- `obey_api_guardrail_stage_latency_ms{pipeline, stage, provider}`

---

## Next Steps

- [Configuration](Configuration) — full config reference
- [Budgets & Alerts](Budgets-and-Alerts) — budget enforcement and alert webhooks
- [Virtual Keys](Virtual-Keys) — key management details
- [Guardrail Pipelines](Guardrail-Pipelines) — policy enforcement
