# Architecture

> The full source code is maintained in a private repository and is available for technical review upon request.

## Components

| Component | Responsibility |
| --- | --- |
| Ingestion | Fetches 10 public pages (one from a public OpenAPI file), extracts main content, splits into passages (about 200-1200 characters, stable ids such as `security-and-compliance#p12`), stores with content hash and retrieval time. |
| MCP server | Keyword retrieval (FTS5/BM25), no embeddings. Read-only. `search_knowledge(query, limit)` and `get_document(document_id)`. Opens the database read-only; binds to localhost; validates every call and returns structured errors. |
| Agent harness | Connects over MCP, filters tools to read-only ones, runs the model loop, validates `submit_answer`, resolves citations, enforces limits, records a trace. |
| Agent API | `POST /v1/answer`, bearer token (constant-time compare, minimum token length enforced at startup), 1-10 questions, 20 kB body cap, NDJSON stream, concurrency cap, persistent daily budget. |
| Web app | Next.js. A server-side route proxies to the Agent API, so the token never reaches the browser. In-memory per-IP rate limit (best effort). |

## Per-question flow

```mermaid
sequenceDiagram
  participant H as Agent harness
  participant L as Claude Sonnet 5.5
  participant M as MCP server (read-only)
  H->>M: list tools (keep readOnlyHint only)
  loop until submit_answer accepted or a limit is hit
    H->>H: check turns, tokens, time
    H->>L: messages and tools
    L-->>H: tool calls
    H->>M: search_knowledge or get_document
    M-->>H: passages with ids, URLs, timestamps
  end
  L-->>H: submit_answer (answer, status, scope, gaps, cited ids)
  H->>H: schema check, every cited id was retrieved in this question
  alt invalid (max 3 attempts)
    H-->>L: rejection reason
  else valid
    H->>H: resolve citations to URL and timestamp from tool data
  end
```

## Result contract

Per question: `answer`, `evidence_status`, `scope`, `gaps`, `evidence[]` (document, passage, URL, title, retrieval time), `outcome` (`answered`, `limit_reached`, `error`), token usage, duration and trace. Plain-text model replies are never delivered as answers.

## Deployment

```mermaid
flowchart LR
  U[Browser] --> V["Next.js web app"]
  V -->|HTTPS| P[Reverse proxy]
  subgraph VM["Linux VM, Docker Compose"]
    P --> API[agent-api]
    API --> MCP["mcp<br/>private network only"]
    MCP --> DB[("SQLite volume")]
  end
  API --> AN[Anthropic API]
```

Only the agent-api container receives the Anthropic key. The MCP service is not published to the host network.
