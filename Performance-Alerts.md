# Performance Alerts

Something breaks, spend creeps up, and you find out a week later from the invoice. Performance alerts compare the last complete UTC day of gateway traffic against a 7-day rolling baseline and emit a `performance.anomaly` webhook when a day is far enough off baseline to be worth a look. Findings also appear in the dashboard alert feed.

The comparison runs on durable state only (the request ledger), never in-memory metrics, so restarting the gateway mid-day changes nothing about what fires. All aggregates and evaluation happen off the request path in a background loop.

---

## What It Compares

Every day, the gateway compares the last complete UTC day (call it D) against the 7 days before it, for three scopes and four signals:

- **Scopes** — the whole gateway, each provider, and each requested model. A provider that quietly trippled its latency shows up even when total gateway numbers look fine.
- **Signals** — spend, traffic, latency, and error rate.

Baselines are computed per scope:

- **Spend and traffic:** the 7-day total divided by 7 — an average daily baseline.
- **Latency and error rate:** request-weighted means over the 7 baseline days (Σ durations / Σ requests; Σ errors / Σ requests). Averaging daily ratios instead would let a 10-request day count as much as a 10,000-request day, so the gateway never does that.

The evaluation day's own traffic count is used directly, not weighted against anything.

---

## Thresholds and Gates

Both conditions must hold for a signal to fire — the ratio against baseline and the absolute floor. The floor keeps small numbers from firing loud alerts (3x a $2/day baseline is not a $50 problem).

| Signal | Fires when (both) | Additional skip conditions |
|--------|-------------------|----------------------------|
| spend | ≥3x baseline and ≥$50 over baseline | baseline spend is 0, or fewer than 4 of the 7 baseline days had traffic |
| traffic | ≥10x baseline and ≥1000 requests over baseline | fewer than 4 of the 7 baseline days had traffic |
| latency | ≥3x baseline mean and ≥500ms over baseline | baseline mean is 0, or fewer than 100 requests on D |
| error_rate | ≥3x baseline rate and ≥2 percentage points over baseline | baseline rate is 0, or fewer than 500 requests on D |

All four signals additionally require traffic on at least 4 of the 7 baseline days. Skip reasons are logged at `debug` level (for example, `too_few_requests_for_latency`) — they never appear as alerts, because "not enough data to say" is not an anomaly.

Thresholds and baseline window are fixed constants, not configuration. The values match LiteLLM's shipped defaults.

---

## When Evaluation Runs

A background loop wakes once an hour. On each tick it checks whether the last complete UTC day is past due: the day must have ended, plus a 1-hour grace period after midnight UTC (01:00) so a late-arriving write for the just-finished day still lands in its bucket before evaluation.

- **Per day, once:** the in-memory `last_evaluated_day` short-circuits re-checks of an already-evaluated day with zero queries.
- **At startup:** the first tick runs immediately. `last_evaluated_day` is re-seeded from the webhook delivery ledger, so a restart re-evaluates the current due day at most once, and findings that already fired for that day are suppressed by the delivery-ledger dedup below.
- **On failure:** a query error aborts the cycle with no state advance; the next hour's tick retries. A day that partially emitted (some findings sent, then a failure) is finished on the retry — already-sent findings are not re-fired.
- **Dormant by config:** with `performance_alerts.enabled: false`, or with no webhook endpoints configured, the cycle returns before doing any work; re-enabling resumes evaluation on the next tick. The switch is hot-reloadable.

---

## Delivery

Findings flow through the unified webhook subsystem as `performance.anomaly` events — Standard Webhooks signing, bounded retries (4 attempts: immediate, 30 s, 2 m, 10 m), the durable delivery ledger, and the admin test-send path. With no endpoints configured, nothing is sent.

The event rides the standard budget alert envelope. The `data` payload:

| Field | Meaning |
|-------|---------|
| `signal` | `spend` \| `traffic` \| `error_rate` \| `latency` |
| `scope` | `gateway` \| `provider` \| `model_group` |
| `name` | Provider or model-group name; `gateway` for gateway scope |
| `observed_value` | The signal's value on the evaluated day |
| `baseline_value` | The signal's 7-day baseline value |
| `unit` | `usd` \| `requests` \| `ratio` \| `ms` |
| `evaluated_day` | The UTC day evaluated (ISO `YYYY-MM-DD`) |
| `threshold` | The fixed condition that fired, e.g. `">=3x baseline and >=$50 over"` |

Example payload:

```json
{
  "id": "00000000-0000-4000-8000-00000000000c",
  "type": "performance.anomaly",
  "created_at": "2025-11-23T02:00:00Z",
  "signed": false,
  "data": {
    "signal": "spend",
    "scope": "provider",
    "name": "openai",
    "observed_value": 180.0,
    "baseline_value": 40.0,
    "unit": "usd",
    "evaluated_day": "2025-11-22",
    "threshold": ">=3x baseline and >=$50 over"
  }
}
```

The payload carries aggregates and names only — no key ids, no request bodies.

Like every other alert event, `performance.anomaly` is on by default in endpoint filters (no `events` list means all events) and can be filtered per endpoint with the existing webhook event-filter configuration.

The dashboard alert feed renders performance rows with the signal and the observed-vs-baseline pair:

![Performance anomaly in the dashboard alert feed](images/dashboard-performance-anomaly.png)

---

## Configuration

One key:

```yaml
performance_alerts:
  enabled: true # default; hot-reloadable
```

Unknown keys under `performance_alerts:` are rejected at load time, so a typo fails instead of silently disabling the feature. Thresholds, the baseline window, the grace period, and the evaluation cadence are fixed constants.

The toggle also appears in the admin panel's Webhooks section:

![Performance Alerts toggle in the admin panel](images/admin-performance-alerts-toggle.png)

---

## Limits

- **Daily granularity.** A spike that starts and ends inside one day is averaged into that day's totals; intraday detection is not attempted.
- **Fixed thresholds.** The four ratio/floor pairs are constants. There is no per-provider or per-signal override.
- **Scope set.** Gateway, provider, and requested model only. Virtual keys are not a v1 scope.
- **Latency source.** Upstream-reported duration per request, summed. The gateway does not separate network wait from model time.
