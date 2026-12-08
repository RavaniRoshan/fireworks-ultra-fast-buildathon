# Instructions for coding agents

This repo is the **planning and context record** for a 3–5 person entry in the Fireworks
Ultra-fast Buildathon (online, build window 2026-12-14 to 2026-12-20). It is not the
submission product.

## Read order

1. [README.md](README.md) — why the repo exists and current status.
2. [docs/event-brief.md](docs/event-brief.md) — verified facts, with source links.
3. [docs/rules-and-submission.md](docs/rules-and-submission.md) — hard requirements.
4. [docs/planning-status.md](docs/planning-status.md) — what is done and what is open.
5. [research/](research/) — findings, ranked concepts, decision memo.
6. [PRD.md](PRD.md) — the selected concept and its demo scenario.

## Ground rules

- **Do not invent event access.** Free Nexus access is only for accepted builders. If the
  repo says access is unconfirmed, treat credentials, quotas, and model availability as
  unknown unless a newer document in this repo says otherwise.
- **Do not fabricate evidence.** Usage screenshots, benchmark numbers, and "measured"
  results must be real. Rules explicitly allow disqualification for fabrication. Label
  estimates as estimates.
- **Respect the build window.** Rules require a project started during Dec 14–20. Work
  before that is research, design, and throwaway scaffolding; do not present pre-built
  code as build-period work.
- **Keep the audit trail.** When a decision changes, update the decision memo and note the
  date and reason. Do not silently rewrite history.
- **No secrets or personal data.** Public repo, read by judges. Team codes, emails, and
  dashboard screenshots stay out of version control.
- **Date discipline.** Today's date matters. If a document is stale relative to the event
  timeline, say so rather than assuming it is still current.

## Where to write

| Kind of work | Location |
|---|---|
| Event facts, corrections | `docs/` |
| Research findings, rankings, decision | `research/` |
| Product spec, demo plan | `PRD.md` |
| Build code (after Dec 14) | separate submission repo, not this one |

## Updating status

When a planning milestone completes, tick it in
[docs/planning-status.md](docs/planning-status.md) and update the status section of
[README.md](README.md). Accuracy matters more than optimism.
