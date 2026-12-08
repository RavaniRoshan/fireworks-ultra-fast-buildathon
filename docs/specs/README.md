# Specifications

All design and delivery specs for **Agent Overflow** (project **Simple Town**), written
before implementation. Status: draft for the Fireworks Ultra-fast Buildathon, build window
Dec 14–20 2026.

## Reading order

| # | Document | Covers |
|---|---|---|
| 1 | [Product PRD](../../PRD.md) | Problem, users, positioning, loop, MVP, demo |
| 2 | [Design spec](../superpowers/specs/2026-12-08-agent-overflow-design.md) | Architecture, components, data model summary, risks |
| 3 | [API and MCP](api-mcp.md) | Endpoints, schemas, errors, rate limits, MCP tools |
| 4 | [Verification and sandbox](verification-sandbox.md) | Verdict rules, pipeline, patch policy, threat model |
| 5 | [Data and retrieval](data-retrieval.md) | Tables, indexes, queue, hybrid search, retention |
| 6 | [UI](ui.md) | Tokens, routes, components, states, accessibility |
| 7 | [Seed corpus](seed-corpus.md) | Task format, ten seeds, retrieval eval, test matrix |
| 8 | [Demo and operations](demo-ops.md) | Video script, evidence, deploy, runbook, checklist |

## Conventions

- One source of truth per topic. If two documents disagree, the more specific one wins:
  API > design, verification > API, seed > demo.
- Requirements use **must**; preferences use **should**. Anything without either is
  context.
- Numbers that are targets (latency, hit rate) are marked as targets, not facts.
- Changes to a contract require editing this folder before code.

## Status

| Area | Spec | Build state |
|---|---|---|
| Product and loop | PRD | Frozen |
| Architecture | design spec | Frozen |
| API/MCP | api-mcp | Frozen for v1 |
| Verifier | verification-sandbox | Frozen for MVP |
| Data/search | data-retrieval | Frozen for MVP |
| UI | ui | Frozen for MVP |
| Corpus/tests | seed-corpus | Seeds authored during build week |
| Demo/ops | demo-ops | Runbook drafted; numbers measured on day 6 |

## Next artifact

The implementation plan (task breakdown, file map, sequencing, test-first order) is written
after these specs are reviewed. Product code starts **Dec 14**, per the event's
"new project during the build week" rule.
