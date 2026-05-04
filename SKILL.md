---
name: backdoor
description: Use when starting a new app or retrofitting an existing one to make it fully operable by AI agents. Invoke when user says "make this AI-accessible", "add AI hooks", "set up agent-browser", "make Claude able to use this app", or when wiring up a new project for the first time. Also invoke when user asks how to make an app easier to troubleshoot with AI.
---

Base directory for this skill: /Users/phraimgreenblatt/.claude/skills/backdoor

# AI-Accessible App Setup

Make the app fully discoverable, operable, verifiable, and self-diagnosable by AI agents (Claude, agent-browser, MCP clients). Four layers, ~40 minutes per new app.

---

## The Four Layers

| Layer | What it gives AI | Time |
|---|---|---|
| **Discoverability** | Knows what the app does and where things live | 10 min |
| **Operability** | Can take actions and call APIs as tools | 10 min |
| **Verifiability** | Can confirm things worked end-to-end | 10 min |
| **Troubleshooting** | Can diagnose failures without human help | 10 min |

---

## Phase 1 — Discoverability

### 1a. `/api/sitemap` endpoint (backend)

Copy `api/app/routers/sitemap.py` from the Albert Scott platform. Update:
- `ROUTES` list — one entry per navigable page, with `path`, `testid`, `title`, `section`, `description`
- `DEFAULT_CLIENT` — default entity/org slug if routes are parameterized

Register in `main.py`:
```python
from app.routers import sitemap
app.include_router(sitemap.router)
```

### 1b. `data-testid` on all nav items AND data containers (frontend)

Every sidebar/nav link gets a stable `data-testid`. Convention: `nav-<slug>`.

```tsx
<SidebarMenuButton data-testid="nav-profit" render={<Link href="..." />}>
```

**Critical: also add to data containers, not just nav.** AI uses these to verify data loaded:
- Primary tables: `data-testid="profit-table"`, `orders-table`, `coverage-matrix`
- Charts: `data-testid="revenue-chart"`, `acos-chart`
- Summary cards: `data-testid="profit-summary-card"`
- Action buttons: `data-testid="btn-save"`, `btn-submit`, `btn-export`
- Filter/picker controls: `data-testid="date-picker"`, `client-select`
- Status badges: `data-testid="pipeline-status-badge"`

Without testids on data containers, smoke tests can only confirm the page loaded — not that data is present.

### 1c. Strict structured schemas

**Backend — Pydantic `response_model` on every endpoint:**
```python
class ProfitSummaryResponse(BaseModel):
    revenue: float
    units: int
    acos: float
    date_range: str
    rows: list[ProfitRow]

@router.get("/profit/summary", response_model=ProfitSummaryResponse)
async def get_profit_summary(...):
    ...
```

Routers without `response_model` produce untyped dicts — fastapi-mcp cannot describe return shapes to AI agents.

**Frontend — Zod schema for every API response:**
```ts
const ProfitSummarySchema = z.object({
  revenue: z.number(),
  units: z.number(),
  acos: z.number(),
  date_range: z.string(),
  rows: z.array(ProfitRowSchema),
});

const data = ProfitSummarySchema.parse(await response.json());
```

See `business-model-v2-api.ts` for the established pattern.

---

## Phase 2 — Operability

### 2a. MCP server (FastAPI backend)

Add to `pyproject.toml` dependencies:
```toml
"fastapi-mcp>=0.4.0",
```

Add to `main.py` bottom:
```python
try:
    from fastapi_mcp import FastApiMCP
    mcp = FastApiMCP(
        app,
        name="<App Name>",
        description="<One sentence: what this API does and who uses it.>",
        include_operations=["list_clients", "get_profit_summary", ...],  # allowlist AI-safe routes
    )
    mcp.mount()
    logger.info("MCP server mounted at /mcp")
except ImportError:
    logger.info("fastapi-mcp not installed; MCP server disabled")
```

Register in `~/.claude/settings.json`:
```json
{
  "mcpServers": {
    "<app-name>": {
      "type": "sse",
      "url": "https://<your-domain>/internal/mcp/sse"
    }
  }
}
```

### 2b. nginx SSE location (if behind nginx)

Add BEFORE the generic `/internal/` location (order matters):
```nginx
location /internal/mcp {
    rewrite ^/internal(/.*)$ $1 break;
    proxy_pass http://127.0.0.1:8000;
    proxy_set_header Host $host;
    proxy_read_timeout 3600s;
    proxy_buffering off;
    proxy_cache off;
    proxy_set_header Connection "";
    chunked_transfer_encoding on;
}
```

### 2c. Auth fetch interceptor (Next.js frontend)

In `providers.tsx`, install before React Query fires its first request:

```ts
function installApiKeyFetchInterceptor() {
  if (typeof window === "undefined") return;
  if ((window as any).__apiKeyFetchInstalled) return;
  const apiKey = process.env.NEXT_PUBLIC_API_KEY;
  if (!apiKey) return;
  const origFetch = window.fetch.bind(window);
  window.fetch = async (input, init) => {
    // inject Bearer token on /api/* except /api/auth/*
    const url = typeof input === "string" ? input : input instanceof URL ? input.toString() : input.url;
    if (url.startsWith("/api/") && !url.startsWith("/api/auth/")) {
      init = { ...init, headers: { ...init?.headers, Authorization: `Bearer ${apiKey}` } };
    }
    return origFetch(input, init);
  };
  (window as any).__apiKeyFetchInstalled = true;
}

export function Providers({ children }) {
  installApiKeyFetchInterceptor(); // call in render body, not just useEffect
  useEffect(() => { installApiKeyFetchInterceptor(); }, []);
  // ...
}
```

Call in render body (not just `useEffect`) to avoid auth race on first React Query fetch.

### 2d. API key env vars

- `NEXT_PUBLIC_API_KEY` — shared secret, injected by interceptor into all `/api/*` calls
- `BACKEND_URL` — server-side only, direct internal URL to backend (e.g. `http://127.0.0.1:8000`)
- Do NOT use `NEXT_PUBLIC_API_URL` as a base URL prefix — it causes client calls to bypass the Next.js proxy

Frontend API calls should always use **relative paths** (`/api/...`), never an absolute base URL. The Next.js proxy (`app/api/[...proxy]/route.ts`) handles routing to the backend.

### 2e. Tool quality — make MCP tools AI-self-describing

AI agents can only self-correct if they understand what a tool does and what values are valid. Three rules:

**Rule 1: Set `operation_id` on every route.** fastapi-mcp uses this as the tool name. Use `verb_noun` format:
```python
@router.get("/metrics", operation_id="get_client_metrics")
```
Without this, fastapi-mcp generates names like `get_metrics_metrics_get` — useless to AI.

**Rule 2: Write docstrings that state trigger + return shape:**
```python
@router.get("/profit/summary", operation_id="get_profit_summary")
async def get_profit_summary(
    client_id: Annotated[str, Query(
        description="Client slug. Valid values: 'qur_life', 'demo'",
        examples=["qur_life"]
    )],
    date_range: Annotated[Literal["7d", "30d", "90d"], Query(
        description="Lookback window. Use '30d' when user doesn't specify."
    )] = "30d",
):
    """
    Retrieve revenue, units, and ad spend for a client.
    Call this when the user asks about profit, sales performance, or ad efficiency.
    Returns: { revenue, units, acos, date_range, rows[] }
    """
```

**Rule 3: `ai_hint` in every error response:**
```python
def ai_error(status: int, message: str, hint: str, valid_values: list = None):
    return JSONResponse(status_code=status, content={
        "error": message,
        "ai_hint": hint,           # recovery instruction for AI agent
        "valid_values": valid_values,
    })

if client_id not in VALID_CLIENTS:
    return ai_error(422, "Unknown client_id",
        hint="Call list_clients to get valid slugs, then retry.",
        valid_values=VALID_CLIENTS)
```

**Tool quality checklist:**
```
□ operation_id set on every route — no auto-generated names
□ Docstring states trigger condition ("call when user asks about…") and return shape
□ Every str parameter with finite valid set uses Literal[...] or Enum, not bare str
□ Error responses include ai_hint with a recovery instruction
□ One test per tool confirming it appears in /mcp/tools and returns expected top-level keys
```

**Minimal MCP end-to-end test:**
```python
def test_mcp_tool_callable(client: TestClient):
    r = client.get("/mcp/tools")
    names = [t["name"] for t in r.json()["tools"]]
    assert "get_client_metrics" in names

    r2 = client.post("/mcp/call", json={
        "name": "get_client_metrics",
        "arguments": {"client_id": "demo", "date_range": "7d"}
    })
    assert r2.status_code == 200
    assert "revenue" in r2.json()
```

---

## Phase 3 — Verifiability

### 3a. `/api/smoke-test` endpoint (backend)

AI agents call this to confirm the app is healthy before and after changes. No auth required (read-only aggregates only). Must respond in under 500ms.

```python
@router.get("/smoke-test", operation_id="run_smoke_test")
async def smoke_test() -> SmokeTestResponse:
    """
    Run server-side health checks. Call before/after any change to confirm system state.
    Returns structured results AI can parse without reading prose.
    """
    return {
        "status": "ok",  # "ok" | "degraded" | "down"
        "checks": {
            "db_reachable": True,
            "amazon_token_valid": True,
            "profit_data_freshness_hours": 2.1,
            "orders_row_count": 4821,
            "pipeline_last_run": "2026-05-03T00:03:00Z",
        },
        "errors": []
    }
```

### 3b. Structured smoke test output

Replace keyword-grep `check_page` with structured JSON output to `smoke-results.json`:

```json
{
  "run_id": "2026-05-03T14:22:00Z",
  "overall": "FAIL",
  "results": [
    {
      "name": "profit-page",
      "url": "/profit",
      "status": "FAIL",
      "failure_mode": "data_empty",
      "checks": {
        "page_loaded": true,
        "testid_present": true,
        "testid_has_data": false,
        "api_status": 200,
        "api_schema_valid": true
      },
      "detail": "profit-table found but 0 rows",
      "duration_ms": 340
    }
  ]
}
```

`failure_mode` must be one of: `page_not_loaded` | `data_empty` | `wrong_data` | `element_missing` | `api_error`

AI reads `failure_mode` to know exactly where to look without parsing prose descriptions.

### 3c. `data-testid` + row-count assertions (replace keyword grep)

**Playwright (preferred):**
```typescript
test("profit page has data", async ({ page }) => {
  await page.goto("/profit");
  const table = page.getByTestId("profit-table");
  await expect(table).toBeVisible();
  const rows = table.locator("tbody tr");
  await expect(rows).toHaveCountGreaterThan(0);
});
```

**Shell fallback (curl + jq):**
```bash
COUNT=$(curl -s -H "Authorization: Bearer $API_KEY" "$BASE_URL/api/profit/summary" | jq '.rows | length')
[ "$COUNT" -gt 0 ] || record_fail "profit-table" "data_empty" "0 rows returned from API"
```

### 3d. `/api/verify/{operation}` — post-write confirmation

After any write operation, AI calls this to confirm it succeeded:

```
GET /api/verify/{operation}?ref={job_id}

Response:
{
  "operation": "pipeline_run",
  "ref": "job_20260503",
  "verified": true,
  "evidence": {
    "rows_written": 412,
    "latest_record": "2026-05-02",
    "duration_ms": 8200
  }
}
```

AI reads `verified` and `evidence`, retries if false, includes `evidence` in diagnosis if it stays false.

### 3e. Run smoke test

```bash
./scripts/smoke-test.sh           # runs checks, writes smoke-results.json
./scripts/smoke-test.sh --login   # seed session first (first run only)
```

---

## Phase 4 — Troubleshooting

This layer lets AI diagnose failures without human intervention. Every endpoint in this phase is read-only and requires no special auth.

### 4a. `/api/health` — fast subsystem status

Always returns HTTP 200. AI reads `status` field — never parse HTTP status codes alone.

```python
@router.get("/health", operation_id="get_health")
async def health() -> HealthResponse:
    """
    Fast health check (~50ms). Call first when diagnosing any failure.
    Returns per-subsystem status. If status is 'degraded' or 'down', call /health/detailed next.
    """
    return {
        "status": "ok",            # "ok" | "degraded" | "down"
        "version": "1.4.2",
        "uptime_seconds": 84200,
        "subsystems": {
            "database": "ok",
            "amazon_api": "ok",
            "pipeline": "degraded",
            "cache": "ok",
        }
    }
```

### 4b. `/api/health/detailed` — deep diagnostics

Slower (~500ms). Call when `/api/health` shows `degraded` or `down`.

```python
@router.get("/health/detailed", operation_id="get_health_detailed")
async def health_detailed() -> DetailedHealthResponse:
    """
    Deep health check with root cause hints. Call after /health shows degraded/down.
    Includes last_successful_at and suggested_next_steps per subsystem.
    """
    return {
        "status": "degraded",
        "subsystems": {
            "pipeline": {
                "status": "degraded",
                "last_successful_at": "2026-05-02T23:03:00Z",
                "consecutive_failures": 1,
                "last_error": "Amazon SP-API rate limit hit on order_items",
                "suggested_next_steps": [
                    "Check /api/logs?service=pipeline&level=error for full trace",
                    "Verify AMAZON_REFRESH_TOKEN is valid via /api/health/amazon-token",
                    "Pipeline auto-retries at next cron run (23:00 UTC)"
                ]
            }
        }
    }
```

### 4c. Structured error response schema

Every API error (4xx, 5xx) must include these fields:

```python
class ErrorResponse(BaseModel):
    error: str                          # human-readable message
    error_code: str                     # machine-readable: "INVALID_CLIENT_ID"
    category: Literal["user", "system"] # user = fix the request; system = backend problem
    ai_hint: str                        # recovery instruction for AI
    suggested_next_steps: list[str]     # ordered list of diagnostic actions
    related_endpoints: list[str]        # endpoints that provide more context
    last_successful_at: str | None      # ISO timestamp, helps distinguish new vs old failures
```

Example:
```json
{
  "error": "Pipeline data is stale",
  "error_code": "STALE_DATA",
  "category": "system",
  "ai_hint": "Data hasn't refreshed since last night. The pipeline may have failed.",
  "suggested_next_steps": [
    "Call GET /api/health to check pipeline subsystem status",
    "Call GET /api/logs?service=pipeline&level=error&limit=10 to see recent errors",
    "If pipeline failed, check /api/debug/state for queue depth"
  ],
  "related_endpoints": ["/api/health", "/api/logs", "/api/debug/state"],
  "last_successful_at": "2026-05-02T23:03:00Z"
}
```

### 4d. Structured JSON logs

Use structlog (Python) or pino (Node) — never plaintext. Required fields on every log line:

```python
import structlog
log = structlog.get_logger()

log.info("pipeline.run.complete",
    service="pipeline",
    operation="order_items_sync",
    request_id=request_id,
    rows_written=412,
    duration_ms=8200,
)

log.error("pipeline.run.failed",
    service="pipeline",
    operation="order_items_sync",
    request_id=request_id,
    error_code="AMAZON_RATE_LIMIT",
    error=str(e),
)
```

Required fields: `ts` (ISO), `level`, `service`, `operation`, `request_id`, `error_code` (on errors).

### 4e. `/api/logs` — queryable log tail

```
GET /api/logs?service=pipeline&level=error&limit=20&since=2026-05-03T00:00:00Z

Response:
{
  "logs": [
    {
      "ts": "2026-05-03T00:03:12Z",
      "level": "error",
      "service": "pipeline",
      "operation": "order_items_sync",
      "error_code": "AMAZON_RATE_LIMIT",
      "error": "429 Too Many Requests"
    }
  ],
  "total": 1
}
```

### 4f. `/api/debug/state` — runtime snapshot

Call when you need to understand current system state, not just health.

```python
@router.get("/debug/state", operation_id="get_debug_state")
async def debug_state():
    """
    Current runtime state snapshot. Call when health is degraded and logs aren't enough.
    Returns queue depths, active request count, and last 10 errors.
    """
    return {
        "active_requests": 3,
        "queue_depths": {"pipeline": 0, "batch_api": 4},
        "last_10_errors": [...],
        "last_pipeline_run": { "at": "...", "rows": 412, "status": "ok" },
    }
```

### 4g. `window.__debugState()` — frontend state dump

In `providers.tsx`, expose TanStack Query cache and Zustand state for agent-browser inspection:

```ts
if (typeof window !== "undefined" && process.env.NODE_ENV !== "production") {
  (window as any).__debugState = () => ({
    queryCache: queryClient.getQueryCache().getAll().map(q => ({
      key: q.queryKey,
      status: q.state.status,
      dataUpdatedAt: q.state.dataUpdatedAt,
    })),
    // spread any Zustand store slices here
  });
}
```

Agent-browser calls `window.__debugState()` in the console to inspect frontend state without reading the DOM.

---

## Full Checklist (~40 min per new app)

```
DISCOVERABILITY
□ Copy sitemap.py → update ROUTES array
□ Add data-testid to all nav links
□ Add data-testid to all data containers (tables, charts, summary cards)
□ Add response_model to every FastAPI endpoint
□ Add Zod schema for every API response in frontend

OPERABILITY
□ Add fastapi-mcp to pyproject.toml
□ Mount MCP in main.py with include_operations allowlist
□ Add nginx /internal/mcp location (SSE-safe)
□ Add fetch interceptor to providers.tsx (call in render body + useEffect)
□ Set NEXT_PUBLIC_API_KEY env var on Vercel
□ Verify no NEXT_PUBLIC_API_URL used as fetch base prefix
□ Set operation_id on every route (verb_noun format)
□ Write trigger+return docstrings on all MCP-exposed routes
□ Use Literal[...] for all str params with finite valid sets
□ Add ai_hint to all error responses
□ Register /mcp in ~/.claude/settings.json

VERIFIABILITY
□ Implement /api/smoke-test endpoint (DB + token + freshness checks)
□ Add data-testid to all primary data containers
□ Convert smoke-test.sh to emit structured smoke-results.json
□ Replace keyword checks with testid + row-count assertions
□ Add /api/verify/{operation} for the 3 main write operations
□ Run smoke-test.sh --login to seed session
□ Run smoke-test.sh to verify all green

TROUBLESHOOTING
□ Implement /api/health (fast, always 200, per-subsystem status)
□ Implement /api/health/detailed (with suggested_next_steps per subsystem)
□ Add ErrorResponse schema with error_code, category, ai_hint, suggested_next_steps
□ Switch to structured JSON logging (structlog/pino) with required fields
□ Implement /api/logs?service=&level=&limit= endpoint
□ Implement /api/debug/state endpoint
□ Add window.__debugState() to providers.tsx (dev/staging only)
```

---

## Common Pitfalls

| Symptom | Cause | Fix |
|---|---|---|
| API calls return 404 in browser | `NEXT_PUBLIC_API_URL` prepended to fetch URLs | Remove API_BASE; use relative `/api/` paths |
| First page load shows no data, retry loads it | Auth interceptor in `useEffect` races React Query | Call `installApiKeyFetchInterceptor()` in render body |
| MCP SSE connection drops immediately | nginx buffering SSE responses | Add `proxy_buffering off` to `/internal/mcp` location |
| agent-browser can't find elements | Missing or wrong `data-testid` | Add stable testids; don't rely on text/CSS selectors |
| Smoke test passes but data is empty | Keyword too generic (e.g. checking for "profit" in page title) | Use testid + row-count assertions; emit `failure_mode` enum |
| MCP tool names are unreadable (`get_profit_profit_get`) | Missing `operation_id` on route | Set `operation_id="get_profit_summary"` on every route |
| AI agent loops on bad parameter, can't self-correct | Error lacks recovery hint | Add `ai_hint` field to all 4xx responses |
| AI diagnoses "unknown error" despite logs existing | Logs are plaintext or unfiltered | Switch to structlog; expose `/api/logs` with filters |
| Health check returns 200 but subsystem is broken | Health only checks HTTP layer | Check each subsystem explicitly; set `status: "degraded"` in body |
| AI can't tell if a write operation succeeded | No post-write verification endpoint | Add `/api/verify/{operation}` that returns `verified` + `evidence` |
