# intercept · MITM AI Proxy Console

**intercept** is a man-in-the-middle (MITM) API proxy control plane designed to sit in front of any AI model provider. Clients call a single OpenAI-compatible endpoint using a virtual **proxy model** alias; `intercept` authenticates the request, resolves the alias, rewrites payloads on the wire, routes across upstream providers with automatic failover, and captures the entire exchange.

This repository includes the **single-file standalone edition** (`MITM.html`), which mirrors the full architecture of the Next.js + PostgreSQL implementation directly in the browser using `localStorage` and client-side routing.

---

## Key Features

* **Virtual Proxy Models (Aliases):** Decouple client applications from upstream model IDs (`gpt-4o`, `claude-sonnet-4-20250514`, etc.). Clients only ever see the alias slug (e.g., `proxy-fast`, `proxy-smart`).
* **Dynamic Routing Strategies:**
  * `priority`: Ordered failover chain based on numeric priority (`1` runs first).
  * `round_robin`: Cycles evenly across enabled upstream targets.
  * `cheapest`: Automatically sorts targets by combined input/output price per 1M tokens.
  * `fastest`: Routes to the upstream with the lowest measured average latency from `traffic_logs`.
* **On-the-Wire Transform Policy:** Apply MITM rewrites per alias without changing client code:
  * System prompt injection / prepending (`systemPrefix`)
  * Temperature pinning (`temperature`)
  * `max_tokens` capping (`maxTokensCap`)
  * Request field stripping (`stripParams`, e.g., `logit_bias`, `seed`)
* **Multi-Provider Support & Failover:** Built-in adapters for `openai`-compatible endpoints, `anthropic` (`/v1/messages`), and a `mock` local simulator. Missing credentials or upstream errors automatically fall over to the next target in the chain.
* **Traffic Capture & Redaction:** Records request/response payloads, routing attempts, applied transforms, token usage, latency, and estimated USD cost. Sensitive headers (`Authorization`, `x-api-key`, `Cookie`) are redacted before storage.
* **Zero-Backend Single-File Console:** Open `MITM.html` directly in any modern browser—no build step, server, or database required.

---

## Request Topology & Lifecycle

Every completion request passes through a 6-stage pipeline:

```text
Client App (Bearer pxy_…)
    │
    ▼
┌─────────────────────────────────────────────┐
│  1. Authenticate   (client_keys.token)      │
│  2. Resolve Alias  (proxy_models.slug)      │
│  3. Transform      (policy rewrites)        │
│  4. Route/Failover (proxy_targets chain)    │
│  5. Capture        (traffic_logs row)       │
│  6. Relabel        (response.model = alias) │
└─────────────────────────────────────────────┘
    │
    ▼
Upstream AI Provider (OpenAI · Anthropic · Local Simulator)
```

1. **Authenticate:** Validates `Authorization: Bearer pxy_...` against `client_keys` (`401`/`403` on miss or revocation).
2. **Parse:** Ensures `model` and a non-empty `messages` array are present (`400 invalid_request`).
3. **Resolve Alias:** Looks up `proxy_models.slug` (`404 model_not_found` or `403 model_disabled`).
4. **Transform:** Applies `systemPrefix`, `temperature`, `maxTokensCap`, and `stripParams`.
5. **Route & Failover:** Resolves enabled `proxy_targets` ordered by the alias's strategy and executes provider adapters sequentially until one succeeds (`502` if all fail).
6. **Relabel & Capture:** Sets `response.model` back to the virtual alias, attaches the `proxy` telemetry envelope, and writes a row to `traffic_logs` (respecting `capture_requests` and `capture_responses`).

---

## Quick Start (`MITM.html`)

1. Open `MITM.html` in your browser.
2. **Overview (`#/overview`):** View live stats, request topology, routing map, and recent traffic.
3. **Playground (`#/playground`):** Send a test prompt through any proxy model (e.g., `proxy-fast` or `proxy-smart`) using the pre-seeded demo key:

   ```text
   pxy_demo_5f3a9c1b7d2e4f60
   ```
4. **Proxy Models (`#/models`):** Create aliases, edit transform policies, reorder upstream chains, or pause targets.
5. **Upstreams (`#/upstreams`):** Register providers and upstream models. Paste an API key (stored locally in your browser via `localStorage` under `intercept-credentials-v1`) to enable live calls instead of automatic failover to the local simulator.
6. **Traffic Log (`#/traffic`):** Inspect captured exchanges, redacted headers, forwarded payloads, upstream attempts, and MITM rewrite notes.

> **Resetting State:** Click **Reset demo data** in the sidebar at any time to restore the seeded providers, proxy models, keys, and empty traffic log.

---

## Browser Storage Keys

In the single-file edition, state is persisted in `localStorage`:

| Key | Description |
| :--- | :--- |
| `intercept-console-v1` | Providers, upstream models, proxy models, targets, client keys, and the latest 250 traffic logs. |
| `intercept-credentials-v1` | Optional upstream provider API keys mapped by environment variable name (e.g., `OPENAI_API_KEY`). |

*Note: Anthropic live browser calls include the `anthropic-dangerous-direct-browser-access: true` header for direct testing from the standalone file.*

---

## Relational Data Schema

The console mirrors a 4-layer relational schema (`#/schema`):

| Layer | Table | Purpose |
| :--- | :--- | :--- |
| **1 · Upstream** | `providers` | Endpoint definitions (`slug`, `kind`, `base_url`, `api_key_env`). Never stores raw secrets in the schema. |
| **1 · Upstream** | `upstream_models` | Real model IDs, context windows, and `$/1M` input/output pricing for cost accounting. |
| **2 · Proxy** | `proxy_models` | Virtual aliases exposed on `/v1`, owning `strategy`, `transforms` (JSONB), and capture flags. |
| **2 · Proxy** | `proxy_targets` | Ordered/weighted join table mapping each `proxy_model` to its failover chain of `upstream_models`. |
| **3 · Access** | `client_keys` | Bearer tokens (`pxy_live_...`, `pxy_demo_...`) accepted by the proxy data plane. |
| **4 · Capture** | `traffic_logs` | Immutable evidence of every request/response, upstream attempts, latency, tokens, and cost. |

---

## HTTP API Surface (Full Server Spec)

### Data Plane (`/v1`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/v1/chat/completions` | OpenAI-compatible completion routed through a proxy model alias. |
| `GET` | `/v1/models` | Lists enabled proxy model aliases only (upstream IDs never leak). |

### Management Plane (`/api`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET / POST / PATCH / DELETE` | `/api/proxy-models` | Manage virtual aliases, strategies, transforms, and capture policies. |
| `POST / PATCH / DELETE` | `/api/proxy-targets` | Add, reprioritise, pause, or remove hops in a routing chain. |
| `GET / POST / PATCH / DELETE` | `/api/providers` | Manage upstream providers (credential env var names only). |
| `POST / PATCH / DELETE` | `/api/upstream-models` | Manage real model inventory and price tables. |
| `GET / POST / PATCH / DELETE` | `/api/keys` | Mint, revoke, and list client keys. |
| `GET / DELETE` | `/api/traffic` | Read captured exchanges or clear the log. |
| `GET` | `/api/traffic/[id]` | Retrieve a single captured exchange in full. |
| `POST` | `/api/playground` | Execute a test request through the pipeline using a stored key. |
| `GET` | `/api/health` | Liveness and database probe. |

---

## Example Usage

### Calling a Proxy Model via `curl`

```bash
curl http://localhost:3000/v1/chat/completions \
  -H "Authorization: Bearer pxy_demo_5f3a9c1b7d2e4f60" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "proxy-smart",
    "messages": [{ "role": "user", "content": "Summarise the incident" }]
  }'
```

### Example Response Envelope

```json
{
  "id": "chatcmpl_...",
  "object": "chat.completion",
  "model": "proxy-smart",
  "choices": [
    {
      "index": 0,
      "message": { "role": "assistant", "content": "..." },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 18,
    "completion_tokens": 42,
    "total_tokens": 60
  },
  "proxy": {
    "upstream_model": "sim-llama-3.1-8b",
    "provider": "local-sim",
    "strategy": "priority",
    "attempts": [
      {
        "provider": "anthropic",
        "upstreamModel": "claude-sonnet-4-20250514",
        "status": "failed",
        "error": "credential_missing: $ANTHROPIC_API_KEY is not set for provider anthropic"
      },
      {
        "provider": "local-sim",
        "upstreamModel": "sim-llama-3.1-8b",
        "status": "simulated",
        "latencyMs": 1
      }
    ],
    "applied_transforms": ["max_tokens capped at 900"],
    "simulated": true,
    "latency_ms": 6,
    "cost_usd": 0,
    "log_id": "..."
  }
}
```

---

## Design Principles

1. **Alias ≠ Model:** Clients target `proxy_models.slug`. Swapping upstream providers is a configuration change in `proxy_targets`, not a client deploy.
2. **Secrets Stay Out of the Schema:** Providers only store environment variable names; credentials are resolved at request time.
3. **Policy as Data:** System prompt injection, parameter pinning, and field stripping live in `proxy_models.transforms`.
4. **Everything is Evidence:** Failed requests (401/403/404/502) still write a `traffic_logs` row with full attempt history.
5. **Per-Alias Capture:** Sensitive lanes can disable `capture_requests` or `capture_responses` while preserving token and cost accounting.