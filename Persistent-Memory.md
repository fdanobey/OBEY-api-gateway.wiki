# Persistent Memory

Persistent Memory is a cross-session memory system that extracts facts, preferences, and decisions from conversations and injects them into future requests. It enables models to recall context from previous interactions without the caller managing memory explicitly.

---

## How It Works

```
┌──────────────────────────────────────────────────────────────────┐
│                    Memory Lifecycle                               │
│                                                                  │
│  ┌─────────┐    ┌───────────┐    ┌──────────┐                   │
│  │ Inject  │───▶│  Request  │───▶│ Provider │                   │
│  │memories │    │           │    │          │                   │
│  └─────────┘    └───────────┘    └──────────┘                   │
│       ▲                                │                         │
│       │                                ▼                         │
│  ┌─────────┐                     ┌──────────┐                   │
│  │  Store  │◀────────────────────│ Extract  │                   │
│  │(SQLite) │                     │ memories │                   │
│  └─────────┘                     └──────────┘                   │
│       │                                                          │
│       ▼                                                          │
│  ┌─────────┐    ┌───────────┐                                   │
│  │  Decay  │───▶│  Evict    │                                   │
│  │schedule │    │ low-score │                                   │
│  └─────────┘    └───────────┘                                   │
└──────────────────────────────────────────────────────────────────┘
```

1. **Injection:** Before each request, relevant memories are retrieved and injected
2. **Processing:** The request is sent to the provider as normal
3. **Extraction:** After the response, facts/preferences/decisions are extracted
4. **Storage:** New memories are persisted to the SQLite database
5. **Decay:** Periodically, a decay schedule reduces relevance scores
6. **Eviction:** Low-scoring entries are evicted when namespace limits are reached

---

## Admin Panel

![Persistent Memory Admin](images/admin-memory.png)

The Persistent Memory tab provides:
- **General settings** — enable/disable, database path, injection strategy, token limits
- **Decay and limits** — schedule frequency, max entries per namespace
- **Sensitive content** — allow/block PII-like content
- **Automatic Extraction** — provider/model for extracting memories from conversations
- **Consolidation** — on-demand pass trigger, max concurrent batches (1–8), background job status
- **Vector Search (Qdrant)** — optional semantic retrieval alongside BM25 lexical search
- **Memory Store — Live Stats** — entry count, namespaces, avg relevance, storage size
- **Memory Browser** — list entries by namespace, clear namespaces
- **Create Memory Entry** — manually add facts, preferences, or corrections
- **Detected Projects** — auto-discovered project namespace scopes

---

## Configuration

```yaml
memory:
  enabled: true
  database_path: ./memory.db
  injection_strategy: system_prompt_prefix   # or synthetic_message
  max_injection_tokens: 500
  auto_extract_enabled: false
  auto_extract_provider: openai
  auto_extract_model: gpt-4.1-mini
  auto_extract_min_turns: 4
  decay_schedule_hours: 24
  consolidation_enabled: false
  consolidation_provider: openai       # optional; falls back to auto_extract_provider
  consolidation_model: gpt-4.1-mini # optional; falls back to auto_extract_model
  consolidation_max_concurrent_batches: 2
  max_memories_per_namespace: 1000
  allow_sensitive_storage: false
  show_feedback: true
  default_prompts: []
  custom_sensitive_patterns: []
  qdrant:
    qdrant_url: https://qdrant.example.com:6333
    qdrant_collection: obey_memories
    similarity_threshold: 0.7
    embedding_provider: openai
    embedding_model: text-embedding-3-small
    fts_weight: 0.4
    vector_weight: 0.6
```

### Fields

| Field | Default | Description |
|-------|---------|-------------|
| `enabled` | `false` | Enable persistent memory globally |
| `database_path` | `./memory.db` | SQLite file for memory persistence |
| `injection_strategy` | `system_prompt_prefix` | How memories are placed: `system_prompt_prefix` or `synthetic_message` |
| `max_injection_tokens` | `500` | Token budget for injected memories (0–10000) |
| `auto_extract_enabled` | `false` | Automatically extract memories from conversations |
| `auto_extract_provider` | — | Provider to use for extraction (must be configured) |
| `auto_extract_model` | — | Model to use for extraction |
| `auto_extract_min_turns` | `4` | Minimum conversation turns before triggering extraction (1–100) |
| `decay_schedule_hours` | `24` | How often relevance decay runs (1–8760) |
| `consolidation_enabled` | `false` | Run memory consolidation after each decay pass (see below) |
| `consolidation_provider` | — | Provider for consolidation decisions; empty falls back to `auto_extract_provider` |
| `consolidation_model` | — | Model for consolidation decisions; empty falls back to `auto_extract_model` |
| `consolidation_max_concurrent_batches` | `2` | Batches processed in parallel during one pass (1–8); out-of-range values are rejected on load and hot-reload before activation |
| `max_memories_per_namespace` | `1000` | Maximum entries per namespace before eviction (1–100000) |
| `allow_sensitive_storage` | `false` | When disabled, PII-like content is rejected |
| `show_feedback` | `true` | Include memory metadata in response headers |
| `default_prompts` | `[]` | System prompts that identify the default assistant context |
| `custom_sensitive_patterns` | `[]` | Additional regex patterns for sensitive content detection |

### Qdrant Fields

| Field | Default | Description |
|-------|---------|-------------|
| `qdrant.qdrant_url` | — | Qdrant HTTP/gRPC endpoint URL |
| `qdrant.qdrant_collection` | `obey_memories` | Collection name for memory vectors |
| `qdrant.similarity_threshold` | `0.7` | Minimum cosine similarity for retrieval (0.0–1.0) |
| `qdrant.embedding_provider` | — | Provider name for embedding generation |
| `qdrant.embedding_model` | — | Model name for embedding generation |
| `qdrant.fts_weight` | `0.4` | Weight for BM25 lexical scoring in hybrid retrieval |
| `qdrant.vector_weight` | `0.6` | Weight for vector similarity in hybrid retrieval |
| `qdrant.vector_dimension` | `null` | Override auto-detected vector dimension (1–65536); `null` = auto-detect |

---

## Injection Strategies

### System Prompt Prefix

Memories are prepended to the system message:

```
[Recalled context from previous conversations]
- User prefers TypeScript over JavaScript
- Project uses Next.js 15 with App Router
- Database is PostgreSQL on Supabase

[Original system prompt follows...]
You are a helpful coding assistant...
```

### Synthetic Message

A separate `system` message containing memories is inserted before the conversation:

```json
{
  "role": "system",
  "content": "[Memory context]\n- User prefers TypeScript..."
}
```

---

## Namespaces

Memories are scoped by namespace, which is derived from:
- **Virtual Key ID** — isolates memories per caller
- **Context type** — detected from the conversation (project, agent, user)

Namespace format: `{vk_scope}::{context_kind}::{context_id}`

Example: `user_abc123::project::my-web-app`

---

## Memory Types

| Type | Description |
|------|-------------|
| **Fact** | Objective information ("uses PostgreSQL 16") |
| **Preference** | User preferences ("prefers functional style") |
| **Decision** | Decisions made ("chose Tailwind over styled-components") |
| **Correction** | Corrections to model behavior ("don't suggest jQuery") |

---

## Retrieval and Scoring

When injecting memories, the system retrieves and ranks them:

1. **Lexical (BM25):** Full-text search against the current message
2. **Vector (Qdrant):** Semantic similarity when Qdrant is configured
3. **Hybrid scoring:** `fts_weight * bm25_score + vector_weight * cosine_similarity`
4. **Token budget:** Top-scoring memories are included up to `max_injection_tokens`

---

## Relevance Decay

Memories that are not accessed decay over time:
- Every `decay_schedule_hours`, unused memory scores are reduced
- High-frequency accessed memories retain their scores
- When entries exceed `max_memories_per_namespace`, lowest-scoring entries are evicted

---

## Memory Consolidation

Conversations naturally produce near-duplicate memories ("user prefers TypeScript", "user likes TS"). Consolidation is a background maintenance pass that asks an LLM to clean them up:

- **Runs automatically after each decay pass** when `consolidation_enabled: true`. The provider/model pair falls back to the auto-extraction pair when `consolidation_provider` / `consolidation_model` are empty; validation fails only when the resolved pair is incomplete or the provider is not configured.
- Groups near-duplicate entries per namespace, then applies one LLM decision per batch: **merge** (fold sources into one new entry superseding them all), **supersede** (mark one entry as replaced by another), or **keep**.
- Merges are transactional: superseded sources remain queryable for history but no longer inject, and vectors are updated alongside.
- Batches within one pass run with bounded parallelism: at most `consolidation_max_concurrent_batches` (default 2, range 1–8) provider calls are in flight at once. A failing batch is recorded in the pass-level error summary and does not abort its siblings; the pass continues.
- Passes are serialized — a background pass and a manual trigger share one gate so concurrent passes can never double-merge the same sources.

`consolidation_max_concurrent_batches` is validated on config load and on hot-reload; a value outside 1–8 is rejected before activation, so the running gateway never picks up an invalid bound. A hot-reloaded value applies to the next pass without a restart. The Admin Panel's Persistent Memory tab exposes the same control (Max Concurrent Batches, 1–8) alongside the pass trigger.

### Triggering a Pass On Demand

`POST /admin/memory/consolidate` starts the pass as a **background job** and returns immediately — the endpoint no longer runs the pass inline, so a large store can no longer run into request timeouts. A manual trigger runs even while `consolidation_enabled` is false, as long as the provider/model pair resolves:

```bash
curl -X POST http://localhost:8080/admin/memory/consolidate
# HTTP 202 Accepted
# → {"job_id": "0b6c2f3e-1d4a-4c6f-9e2d-8a7b5c3f1e0d",
#    "status_url": "/admin/memory/consolidation/status"}
```

Errors at trigger time:

- `503` `consolidation_unavailable` — the provider/model pair does not resolve through the fallback chain (`consolidation_provider` → `auto_extract_provider`)
- `409` `consolidation_in_progress` — a pass (manual job or post-decay background pass) is already running

### Job Status

`GET /admin/memory/consolidation/status` reports the most recent job. Before any pass has ever run it answers `{"job": null}`; afterwards:

```json
{
  "job_id": "0b6c2f3e-1d4a-4c6f-9e2d-8a7b5c3f1e0d",
  "state": "running",
  "started_at": "2026-11-13T10:04:11Z",
  "namespaces_total": 12,
  "namespaces_done": 4,
  "batches_total": 31,
  "batches_done": 9
}
```

Once the pass reaches a terminal state:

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

Fields:

| Field | Description |
|-------|-------------|
| `job_id` | UUID of the most recent job (a new trigger replaces the previous record) |
| `state` | `running`, `completed`, or `failed` |
| `started_at` / `finished_at` | Pass boundaries; `finished_at` appears only in terminal states |
| `namespaces_total` / `namespaces_done` | Namespace progress counters |
| `batches_total` / `batches_done` | Batch progress counters |
| `counts` | Result counts once finished: `merged`, `superseded`, `kept`, `skipped_batches`, `provider_errors` |
| `error_summary` | Content-free error classes with counts, e.g. `[{"class": "provider_error", "count": 2}]`; present only when something failed |

A pass is `failed` when the pass itself hit an infrastructure error or when every batch failed; if at least one batch succeeded, the state is `completed` and any per-batch failures appear in `error_summary`. The status payload carries counters and error classes only — never memory content, provider payloads, or credentials. The same last-pass summary is available through `/admin/memory/stats` under `consolidation`, and the Admin Panel's memory panel displays the live job status.

---

## Per-Request Memory Mode

Clients can override memory behavior per request with the `X-Obey-Memory-Mode` header (values match case-insensitively; absent or unrecognized values fall back to configured behavior):

| Value | Behavior |
|-------|----------|
| `off` | Skip memory entirely for this request — no injection, no extraction |
| `read-only` | Inject memories but skip extraction |
| *(absent)* | Use the configured global / provider / model-group behavior |

---

## Vector Search (Qdrant)

Optional Qdrant integration provides semantic retrieval:

```yaml
memory:
  qdrant:
    qdrant_url: http://localhost:6333
    qdrant_collection: obey_memories
    similarity_threshold: 0.7
    embedding_provider: openai
    embedding_model: text-embedding-3-small
    fts_weight: 0.4
    vector_weight: 0.6
    vector_dimension: null            # Optional: override auto-detected dimension (1–65536)
```

When configured, memories are embedded and stored in Qdrant for semantic similarity search. The hybrid scorer combines BM25 lexical matches with vector similarity.

### Vector Dimension Override

By default, the gateway auto-detects the embedding vector dimension from either a built-in lookup table or by probing the embedding provider on first store. Set `vector_dimension` explicitly when:

- Your Qdrant collection was created with a non-standard dimension
- You use a custom or fine-tuned embedding model not in the lookup table
- You want to skip the probe-on-first-store latency

### Recreate Collection

The Admin Panel's Persistent Memory tab includes a **Recreate Collection** button that drops and recreates the Qdrant collection. Use this when:

- Changing `embedding_model` to a model with a different vector dimension
- Migrating from one Qdrant instance to another
- Recovering from index corruption

> **Warning:** Recreating the collection permanently deletes all vector-indexed memories. SQLite entries are preserved, and memories will be re-indexed on next access if the vector tier is healthy.

---

## Per-Provider and Per-Model-Group Overrides

```yaml
providers:
  - name: openai
    memory:
      enabled: true
      max_injection_tokens: 750

model_groups:
  - name: coding-group
    memory:
      enabled: true
      injection_strategy: synthetic_message
      max_injection_tokens: 1000
      show_feedback: false
    models:
      - provider: openai
        model: gpt-4.1
```

Precedence: model-group override > provider override > global config.

---

## Automatic Extraction Architecture

When `auto_extract_enabled: true`, the gateway uses the **GatewayExtractionAdapter** — a production adapter that calls the configured extraction provider's chat-completions endpoint to extract structured memories from conversations.

### How It Works

1. After a response with ≥ `auto_extract_min_turns` conversation turns, extraction is scheduled asynchronously
2. The adapter resolves the named provider from the live gateway configuration
3. A system prompt instructs the model to extract facts, preferences, decisions, and context as structured JSON
4. Extracted candidates are validated, classified, and persisted to the memory store
5. New entries are automatically indexed in Qdrant (if configured) with background retry on failure

### Hot-Reload Support

The extraction adapter holds a reference to the live `Config` (behind a read-write lock), so:

- **Toggling `auto_extract_enabled`** via hot-reload takes effect immediately — no restart required
- **Changing `auto_extract_provider` or `auto_extract_model`** switches the extraction target on the next extraction cycle
- **Adding or removing the extraction provider** from the providers list is reflected in real time

This means you can enable automatic extraction, adjust its model, or disable it entirely through the Admin Panel without any downtime.

### Extraction Prompt

The adapter uses a structured system prompt that instructs the model to:
- Extract concise, self-contained memory statements (5–4096 characters each)
- Classify each as `preference`, `fact`, `context`, or `decision`
- Respond as a JSON array of `{"content": "...", "memory_type": "..."}` objects
- Return an empty array `[]` when no memories are worth extracting

Temperature is fixed at `0.1` for deterministic extraction. The request timeout is 60 seconds.

---

## Admin API Endpoints

```bash
# List entries in a namespace
curl "http://localhost:8080/admin/memory/entries?namespace=user::project::myapp"

# Create a memory entry
curl -X POST http://localhost:8080/admin/memory/entries \
  -H 'Content-Type: application/json' \
  -d '{"namespace": "user::project::myapp", "memory_type": "fact", "content": "Uses React 19"}'

# Delete a specific entry
curl -X DELETE http://localhost:8080/admin/memory/entries/{id}

# Edit an entry's content
curl -X PATCH http://localhost:8080/admin/memory/entries/{id} \
-H 'Content-Type: application/json' \
-d '{"content": "Uses React 19 and Vite"}'

# Mark one entry as superseded by another active entry
curl -X POST http://localhost:8080/admin/memory/entries/{id}/supersede \
-H 'Content-Type: application/json' \
-d '{"superseded_by": "<target-entry-id>"}'

# Search memories (full-text + optional vector search)
curl "http://localhost:8080/admin/memory/search?namespace=user::project::myapp&q=typescript"

# Export memories (JSON)
curl "http://localhost:8080/admin/memory/export?namespace=user::project::myapp"

# Start one consolidation pass in the background (202 + job id; see Memory Consolidation)
curl -X POST http://localhost:8080/admin/memory/consolidate

# Status of the most recent consolidation job
curl http://localhost:8080/admin/memory/consolidation/status

# Clear all entries in a namespace
curl -X DELETE http://localhost:8080/admin/memory/namespaces/{namespace}

# Memory store statistics
curl http://localhost:8080/admin/memory/stats

# List detected project namespaces
curl http://localhost:8080/admin/memory/projects
```

---

## Dashboard

The Memory tab in the dashboard shows real-time memory system activity:

![Dashboard Memory](images/dashboard-memory.png)

Metrics include:
- **Total Events** — all memory operations
- **Injections** — memories recalled and injected into requests
- **Extractions** — new memories extracted from conversations
- **Evictions** — entries removed by decay/limits
- **Memory Events Timeline** — injection/extraction/eviction activity over time
- **Event Type Distribution** — pie chart of operation types
- **Namespace Activity** — per-namespace operation breakdown

---

## Sensitive Content Protection

When `allow_sensitive_storage: false` (default), the system rejects content matching:
- Email addresses
- Phone numbers
- Social security numbers
- Credit card numbers
- API keys and tokens
- Custom patterns from `custom_sensitive_patterns`

---

## Docker Considerations

The SQLite database at `database_path` must persist across container restarts:

```yaml
volumes:
  - ai-gateway-data:/data

# Set database_path to /data/memory.db
```

---

## Next Steps

- [Multi-Core Utilization](Multi-Core-Utilization) — consolidation concurrency and request-path CPU offload
- [Virtual Keys](Virtual-Keys) — namespace isolation via virtual keys
- [Configuration](Configuration) — full config reference
- [Admin Panel & Dashboard](Admin-Panel-and-Dashboard) — web UIs
