# Security Questionnaire Agent: showcase

An agentic RAG application that drafts answers to customer security questionnaires from a company's public documentation. The model decides what to search; retrieval is **keyword-based (SQLite FTS5/BM25) and exposed through a read-only MCP server**. The agent cites the passages it used and reports "insufficient evidence" instead of guessing.

**Live demo:** https://sqa.tekoalykehitys.fi

> The full source code is maintained in a private repository and is available for technical review upon request.

> **Independent demonstration.** Built on publicly available Framery documentation as a realistic test corpus. It is not an official Framery product and is not affiliated with or endorsed by Framery. Answers are drafts for human review.

| | |
| --- | --- |
| **Status** | Deployed functional prototype (live demo, not a production service; no adoption claims). Built and evaluated 2026-11-28; evaluation rerun the same day against the current prompt |
| **Business process** | Answering customer security and compliance questionnaires (sales, security and compliance teams) |
| **Retrieval** | Agentic RAG, keyword search only (no embeddings, no vector database) |
| **Stack** | TypeScript, Node.js 22 (`node:sqlite`, FTS5), MCP SDK (Streamable HTTP), Anthropic API (Claude Sonnet 5.5), Zod, Next.js, Docker Compose |
| **My role** | Designed the architecture and evaluation, directed AI-assisted implementation, ran and graded the evaluation (see [Development method](#development-method)) |

## Problem

Security questionnaires are repetitive, but wrong answers are costly: an unsupported claim about a certification can become a contractual statement. A useful assistant must therefore be judged on whether it stays within the evidence, not on how fluent it is.

## What is implemented

- **Ingestion**: 10 public Framery documents (368 passages) are fetched, cleaned, hashed and stored in SQLite with an FTS5/BM25 index. Re-runs are idempotent (unchanged content only refreshes a timestamp).
- **MCP server** (read-only): two tools, `search_knowledge` and `get_document`, both annotated `readOnlyHint`. Explicit JSON Schemas, structured error bodies, localhost-bound, non-local `Host`/`Origin` rejected.
- **Custom agent harness** (no agent framework): discovers MCP tools at run time, exposes only read-only ones, lets the model decide what to search, and ends only when the model calls a validated `submit_answer` tool.
- **Structured, verifiable output**: `evidence_status` (`supported`, `partially_supported`, `insufficient_evidence`, `conflicting_evidence`), `scope` (company vs product), `gaps`, and citations. A citation is rejected unless that passage was returned by a tool during the same question. URLs and retrieval timestamps come from tool data, not model text.
- **Execution controls**: per-question limits on turns, tool calls, wall-clock time and tokens. A hit limit yields a controlled "no conclusion" result.
- **Execution trace** per question (model requests, tool calls, results, limits) streamed to the UI.
- **Agent HTTP API** (bearer token, NDJSON streaming, concurrency cap, persistent daily budget cap) and a **Next.js web app** acting as a server-side proxy.
- **Deployment**: Docker Compose (agent API plus a private MCP service) behind a reverse proxy for the backend, and the Next.js app as the frontend.

See [docs/architecture.md](docs/architecture.md), [docs/evaluation.md](docs/evaluation.md) and [docs/security-and-limitations.md](docs/security-and-limitations.md).

## Architecture

```mermaid
flowchart LR
  B[Browser] --> W["Next.js web app<br/>server-side proxy"]
  W -->|"HTTPS, bearer token<br/>NDJSON stream"| A["Agent API<br/>limits, daily budget"]
  A --> H["Agent harness<br/>tool loop, citation checks"]
  H <-->|"messages, tool calls"| L["Anthropic API<br/>Claude Sonnet 5.5"]
  H -->|"MCP, read-only tools"| M["MCP server<br/>search_knowledge, get_document"]
  M --> D[("SQLite FTS5<br/>10 documents, 368 passages")]
```

## Retrieval design

This is agentic RAG: instead of a fixed retrieve-then-generate pipeline, the model chooses queries, reads results, reformulates when they are weak, and can fetch whole documents. Retrieval itself is keyword-based. The MCP tool contract (`search_knowledge`, `get_document`) does not depend on how retrieval is implemented.

Embeddings and a vector database are optional retrieval mechanisms, not requirements of the pattern. They help when wording differs from the source (synonyms, paraphrase) and when the corpus is too large to browse. SQLite FTS5 was chosen here because:

- the corpus is small (10 documents, 368 passages), so recall problems are visible and fixable by the agent reformulating its query;
- security questions hinge on exact terms ("ISO 27001", "SOC 2", "AES-256"), which BM25 matches directly;
- it needs no embedding model, vector service or extra cost, and ranking is deterministic and easy to inspect;
- the database is a single file opened read-only, which keeps the MCP server simple to secure.

Not measured: no comparison with embeddings or hybrid retrieval was run, so the claim that keyword search is sufficient here rests on the evaluation below (small, one company), not on a benchmark. At larger scale or with varied vocabulary, hybrid retrieval would be the next step.

## Key engineering decisions

| Decision | Reason |
| --- | --- |
| Custom tool loop instead of an agent framework | Every limit, validation and trace event is explicit and testable. Cost: more code to maintain. |
| MCP between agent and data | The knowledge server is reusable by other clients and enforces read-only access independently of the agent. |
| Keyword search (SQLite FTS5/BM25), no embeddings | See [Retrieval design](#retrieval-design). Cost: vocabulary mismatch can miss evidence. |
| Missing evidence is never a negative answer | "Not found in public sources" is not "no". Enforced in the prompt and in output rules (citations required unless `insufficient_evidence`). |
| Citations checked by the harness | Prevents fabricated passage ids. It does not prove the passage supports the claim (see limitations). |
| Secrets only server-side | The browser knows neither the Anthropic key nor the agent token. |

## Measured results

Latest evaluation: the same 9 questions run twice against the **current** agent prompt (Claude Sonnet 5.5, 2026-11-28). Details and caveats in [docs/evaluation.md](docs/evaluation.md); sanitised numbers in [evaluations/results-2026-11-28-rerun.json](evaluations/results-2026-11-28-rerun.json).

- All 18 answers completed normally: no limit or error outcomes, 38 search tool calls, 0 tool errors, no rejected `submit_answer`.
- Evidence status was identical in both runs for all 9 questions. SOC 2 and bug bounty (not in the public sources) returned `insufficient_evidence` in both runs, as in every earlier run.
- All 73 citations (both runs) exist in the knowledge base; quoted phrases that I checked match source text or are page titles.
- `scope` differed between runs for 2 of 9 questions; citation sets differed for 2 of 9.
- Outside knowledge ("may be available under NDA") still appeared in both SOC 2 answers without the labelled "General note". The prompt rule did not eliminate it.
- About $0.29 per 9-question run (about $0.03 per question; SOC 2 costs about $0.057), 4.6-7.2 s per question (list-price estimate).
- Earlier evaluation (previous prompt): 18 answers, no fabricated citation, poisoned-document injection test correct in 5 of 5 runs. The injection test was not rerun in this pass.

## Known limitations

- Small, self-graded evaluation: 9 questions, one company, no independent grader, expected answers derived from the same database. Only part of the rerun answers was read in full against sources (see evaluation).
- `scope` is unstable between runs (2 of 9 questions differ) and, over earlier runs, `partially_supported` vs `supported` was too. Do not automate decisions on those labels.
- A passing citation check proves retrieval, not that the passage supports the claim.
- Keyword search only, with no measured comparison to embeddings. The corpus is public pages only (no NDA material such as SOC 2 or pentest reports).
- General knowledge still leaks into some answers despite the prompt rule, and is not always labelled.
- Prompt-injection resistance rests partly on model behaviour: structural controls are deterministic, model behaviour is observed, not proven.
- No external security review; the demo is not a production service.

## Future improvements

- Larger evaluation set with an independent grader, multiple companies, and conflicting-evidence and multi-document cases run against the real model.
- Hybrid retrieval (keyword plus embeddings) with a measured comparison against the current baseline.
- Enforce the "General note" rule in code (for example reject unlabelled outside claims) instead of relying on the prompt.
- Smaller default search results and prompt caching to reduce input-token cost.
- An automated check that cited passages support the claim.

## Development method

The code was written largely by AI coding agents (Claude Code) under my direction. My work: scoping, architecture, the evidence and safety rules, test and evaluation design, reviewing results, and deployment. I changed one live test after it failed (the assertion, not the agent, was wrong) and documented that in the evaluation report.

## Contact

[github.com/Hiirihii](https://github.com/Hiirihii)

*This repository contains documentation only. Source code is not licensed for reuse.*
