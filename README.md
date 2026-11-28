# Security Questionnaire Agent: showcase

An agent that drafts answers to customer security questionnaires from a company's public documentation. It investigates a read-only knowledge base through the Model Context Protocol (MCP), cites the passages it used, and reports "insufficient evidence" instead of guessing.

**Live demo:** https://sqa.tekoalykehitys.fi

> The full source code is maintained in a private repository and is available for technical review upon request.

> **Independent demonstration.** Built on publicly available Framery documentation as a realistic test corpus. It is not an official Framery product and is not affiliated with or endorsed by Framery. Answers are drafts for human review.

| | |
| --- | --- |
| **Status** | Working demo, live. Built and evaluated 2026-11-28 |
| **Business process** | Answering customer security and compliance questionnaires (sales, security and compliance teams) |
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

## Key engineering decisions

| Decision | Reason |
| --- | --- |
| Custom tool loop instead of an agent framework | Every limit, validation and trace event is explicit and testable. Cost: more code to maintain. |
| MCP between agent and data | The knowledge server is reusable by other clients and enforces read-only access independently of the agent. |
| Keyword search (FTS5/BM25) before embeddings | Small corpus, exact terms matter (for example "ISO 27001"), and results are easy to inspect. Cost: vocabulary mismatch can miss evidence. |
| Missing evidence is never a negative answer | "Not found in public sources" is not "no". Enforced in the prompt and in output rules (citations required unless `insufficient_evidence`). |
| Citations checked by the harness | Prevents fabricated passage ids. It does not prove the passage supports the claim (see limitations). |
| Secrets only server-side | The browser knows neither the Anthropic key nor the agent token. |

## Measured results

From [docs/evaluation.md](docs/evaluation.md) (real Claude Sonnet 5.5 calls, 2026-11-28):

- 9 questions on one company, run twice: all 18 answers completed without limit or error outcomes.
- Manual check against cited passages: no fabricated citation, no answer contradicting its sources. One answer added a little outside knowledge.
- SOC 2 and bug bounty questions (not in the public sources): `insufficient_evidence` in every run.
- Indirect prompt injection (poisoned document): correct behaviour in 5 of 5 real-model runs.
- About $0.03 and 5-8 s per question (list-price estimate from reported token counts).
- Tests at last check: 123 backend tests offline, 9 live-model tests, 15 web tests; type checks clean.

## Known limitations

- Small, self-graded evaluation: 9 questions, one company, no independent grader, expected answers derived from the same database.
- `scope` and `partially_supported` vs `supported` varied between runs of the same question; do not automate decisions on those labels.
- A passing citation check proves retrieval, not that the passage supports the claim.
- Keyword search only; the corpus is public pages only (no NDA material such as SOC 2 or pentest reports).
- Prompt-injection resistance rests partly on model behaviour; the structural controls are deterministic, the model behaviour is observed, not proven.
- The evaluation ran before a later prompt revision (outside context must now go in a labelled "General note"). The live demo was smoke-tested afterwards with one question, but the full evaluation was not repeated.

## Future improvements

- Larger evaluation set with an independent grader, multiple companies, and conflicting-evidence and multi-document cases run against the real model.
- Hybrid retrieval (keyword plus embeddings) with a measured comparison.
- Smaller default search results and prompt caching to reduce input-token cost.
- An automated check that cited passages support the claim.

## Development method

The code was written largely by AI coding agents (Claude Code) under my direction. My work: scoping, architecture, the evidence and safety rules, test and evaluation design, reviewing results, and deployment. I changed one live test after it failed (the assertion, not the agent, was wrong) and documented that in the evaluation report.

## Contact

[github.com/Hiirihii](https://github.com/Hiirihii)

*This repository contains documentation only. Source code is not licensed for reuse.*
