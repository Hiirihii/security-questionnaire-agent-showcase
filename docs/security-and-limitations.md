# Security and limitations

> The full source code is maintained in a private repository and is available for technical review upon request.

## Controls implemented

| Risk | Control | Type |
| --- | --- | --- |
| Model writes or deletes data | Only `readOnlyHint` MCP tools are offered; unknown tool names are refused; the agent has no database, file or shell access; database opened read-only | Deterministic, tested |
| Fabricated citations | Cited passage ids must have been returned by a tool in the same question | Deterministic, tested |
| Overconfident "no" answers | Prompt rules; citations required for every status except `insufficient_evidence` | Prompt plus validation |
| Indirect prompt injection | Retrieved text only travels in tool results and is declared untrusted; structural controls above | Partly model behaviour (5 of 5 observed runs) |
| Runaway cost or loops | Per-question turn, tool-call, time and token limits; concurrency cap; persistent daily budget, request and question caps | Deterministic |
| Secret exposure | Anthropic key only in the agent-api container; web app holds only a shared token, server-side; API errors redact keys; `.env` files are git-ignored and a script checks the key is not in Git history | Checked |
| Unauthorised API use | Bearer token, constant-time comparison, minimum length enforced at startup, size and content-type checks | Tested |
| FTS query injection | All terms quoted before reaching FTS5 | Tested |
| Confidential input | The UI warns not to enter confidential content; questions go to Anthropic for processing | Notice only |

## Limitations

- Public pages only. NDA material (SOC 2, pentest reports, certificates) is not covered; "not found" does not mean "no".
- Keyword search only (no embeddings, by design for this corpus size); vocabulary mismatch can miss evidence, and no comparison with embeddings was measured.
- Prompt rules (for example separating outside knowledge) are not enforced in code, and the evaluation shows they are not always followed. Table content is flattened; the OpenAPI document is indexed as plain text.
- Some Framery Connect pages are client-rendered and read from site JavaScript bundles, which may break when the site changes.
- Ingestion is manual, with no scheduler; passage ids are stable only while a document is unchanged.
- Sequential question processing, no caching, no memory across calls.
- The web rate limiter is in-memory per instance and best effort. The demo has no user accounts.
- Injection resistance is not proven; a model that follows injected text could still colour the wording of an answer.
- The system has not had an external security review.
