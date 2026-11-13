# Multi-Core Utilization

OBEY API Gateway keeps CPU-heavy request-path work off the Tokio worker threads and removes redundant work from the hot path. These improvements shipped as zero-config changes: every item below is active with an unchanged `config.yaml`, and observable behavior (responses, compressed output, token counts) is identical — only where and how the work executes changed.

Two areas are covered here:

1. **Request-path efficiency** (no configuration) — token counting, truncation, CPU offload, and async model discovery
2. **Memory consolidation concurrency** — one new `memory:` config key and a background-job API for consolidation passes

---

## Request-Path Improvements

### Single-Pass Per-Message Token Counting

Token counting for context-window management previously re-encoded the whole request once per message: O(messages × request size) BPE work per request. `TokenCounter::count_per_message` now walks the message list once, encodes the shared request skeleton (model name, top-level tools, tool choice, flattened extension fields) exactly once, and derives each message's count from that base plus the message's own framing, role, content, and extension fields.

Results are identical to the legacy recount per message (guarded by property tests), so truncation decisions do not change — large multi-message requests just stop paying quadratic encoding cost.

### Encode-Once Prompt Truncation

Prompt truncation reuses the single encoding pass instead of re-encoding the prompt to decide what to cut. Combined with the per-message counting above, a request is BPE-encoded once for all window-management work on the path.

### Size-Gated CPU Offload (256 KiB)

Payloads at or above an estimated 256 KiB (`CPU_OFFLOAD_MIN_BYTES`, deliberately not configurable) run their CPU-heavy stages on the blocking pool instead of a Tokio worker; smaller payloads keep the previous inline paths untouched. Output is byte-identical on both sides of the gate — only the executing thread differs. The offload covers:

| Stage | Below 256 KiB | At or above 256 KiB |
|-------|---------------|---------------------|
| Compression engine work (regex/BPE passes, JSON clones) | inline `tokio::spawn` | `spawn_blocking` + `Handle::block_on` on the blocking pool |
| Token counting (`count_request`) | inline | `spawn_blocking` |
| ONNX inference — perplexity engine and ML classifier `session.run` | inline | `spawn_blocking` |
| Buffered SSE reassembly (upstream stream reassembled to one body) | inline | `spawn_blocking` |

The point of the gate: regex passes, BPE encoding, and ONNX sessions on multi-hundred-KiB payloads previously occupied async workers, and enough concurrent large requests could starve all request I/O. With the offload, workers keep polling sockets while the blocking pool absorbs the CPU work.

### Async Model Discovery

System One / smart-routing model discovery no longer bridges the async HTTP client to a synchronous cache with `block_in_place` + `block_on` on the request path. Resolution is async end to end: the pinned-model check and TTL cache still short-circuit without any network fetch, and an actual discovery fetch happens without occupying a worker thread in a blocking bridge. Discovery TTL behavior and resolved-model selection are unchanged.

---

## Memory Consolidation Concurrency

### `consolidation_max_concurrent_batches`

One new key under `memory:` controls how many consolidation batches are processed in parallel within a single pass:

```yaml
memory:
  consolidation_max_concurrent_batches: 2
```

| Property | Value |
|----------|-------|
| Default | `2` |
| Valid range | 1–8 |
| Validation | On config load and on hot-reload; out-of-range values are rejected before activation |
| Hot-reload | A changed value applies to the next pass without a restart |
| Admin Panel | Persistent Memory tab → Max Concurrent Batches (1–8) |

Batches still serialize through the shared pass gate as before — the concurrency is within one pass. Per-batch failures are recorded in the pass-level error summary and never abort sibling batches.

### Background Consolidation Job

`POST /admin/memory/consolidate` returns `202 Accepted` with a job id immediately and runs the pass in the background. Previously the pass ran inline on the request and large stores could hit request timeouts (~860 s).

```bash
curl -X POST http://localhost:8080/admin/memory/consolidate
# HTTP 202 Accepted
# → {"job_id": "0b6c2f3e-1d4a-4c6f-9e2d-8a7b5c3f1e0d",
#    "status_url": "/admin/memory/consolidation/status"}
```

`GET /admin/memory/consolidation/status` reports the most recent job (`{"job": null}` before the first pass):

```json
{
  "job_id": "0b6c2f3e-1d4a-4c6f-9e2d-8a7b5c3f1e0d",
  "state": "completed",
  "started_at": "2026-11-13T10:04:11Z",
  "finished_at": "2026-11-13T10:06:38Z",
  "namespaces_total": 12,
  "namespaces_done": 12,
  "batches_total": 31,
  "batches_done": 31,
  "counts": {"merged": 3, "superseded": 5, "kept": 23, "skipped_batches": 0, "provider_errors": 0}
}
```

- `state` is `running`, `completed`, or `failed`; `finished_at` appears only in terminal states
- `error_summary` (e.g. `[{"class": "provider_error", "count": 2}]`) appears only when something failed, as stable snake_case error classes with counts — never memory content, provider payloads, or credentials
- A second trigger while a pass is running answers `409 consolidation_in_progress`; an unresolvable provider/model pair answers `503 consolidation_unavailable`

Full details, field reference, and the complete error semantics: [Persistent Memory](Persistent-Memory).

---

## Operational Notes

- Nothing to enable: the request-path changes activate with the existing binary; the consolidation key has a working default (`2`).
- Rollback of the consolidation concurrency is a config change (`consolidation_max_concurrent_batches: 1` restores sequential batch processing); the request-path changes have no toggle by design.
- The consolidation job status is in-memory: after a gateway restart the status endpoint answers `{"job": null}` until the next pass. The memory store itself is unaffected — consolidation resumes from the intact pre-pass state.
