# Fireworks Ultra-fast Buildathon — Planning & Context

This repository is **not the hackathon submission**. It is the working memory for our
team's entry into the **Fireworks Ultra-fast Buildathon** (online, December 2026):
the research, the idea ranking, the decision record, and the PRD.

If you are reading this weeks or months later, start here. Everything needed to
understand *what the event is*, *what we decided*, *why*, and *what to do next* is
linked below.

---

## What the event is

Fireworks AI and HackerSquad are running a seven-day online buildathon. Teams build a
new project with **Fireworks Nexus**, which connects supported coding agents to
Fireworks models. The event's hook is **"Ultra-fast"**, a Fireworks preview mode where
select models respond faster, shortening the plan → code → test loop for a coding agent.

The ask is deliberately concrete: pick one idea, build a first version, put it in front
of a real user, and show a working demo by the end of the week.

| Item | Detail |
|---|---|
| Event | Fireworks Ultra-fast Buildathon ([Luma](https://luma.com/fireworks-ultra-fast-buildathon)) |
| Organizers | Fireworks AI + HackerSquad |
| Format | Online, 7-day build window |
| Build period | **Mon 14 Dec 2026 – Sun 20 Dec 2026** (per [official rules](https://ultra-fast-buildathon.fireworks.ai/rules)) |
| Submissions due | **Mon 21 Dec 2026, 07:59 UTC** (= Sun 20 Dec, 11:59 PM PST) |
| Tracks | Startup **or** Indie Team |
| Team size | **3–5 people**, hard requirement; solo entries ineligible |
| Model options | **Nexus Auto** (open + closed models) **or** open-weight models only |
| Prizes | Up to **$100,000**, subject to rules and verification |
| Access | Free Nexus access **for accepted builders** during the event |

> **Date discrepancy, resolved:** the Luma body text says "December 15 — Kickoff", but
> the official site, the rules, the waiver, Fireworks' own X post ("Live kickoff is Mon,
> Dec 14"), and even Luma's page header/JSON-LD all say **December 14**. The "Dec 15"
> line is stale copy. Dec 15, 17:00 UTC is a Discord build stream, not the kickoff. See
> [docs/event-brief.md](docs/event-brief.md).

---

## Why this repo exists

We are planning before the build window opens, and we have no event resources yet
(see [Status](#status-right-now)). That creates a handoff problem: decisions made this
week must survive until the build starts, and possibly beyond this session or this
agent. This repository is that handoff.

It records:

1. **Event facts and constraints** — so nobody re-derives the rules from scratch.
2. **Research** — the evidence behind the chosen problem, including what we could not verify.
3. **Ranked candidate concepts and the decision memo** — why we picked one idea and what the fallback is.
4. **The PRD and demo plan** — enough for a teammate or a fresh agent to start building.

---

## Repo map

| Path | What it holds |
|---|---|
| [docs/event-brief.md](docs/event-brief.md) | Verified event facts, source links, contradictions, eligibility caveats |
| [docs/rules-and-submission.md](docs/rules-and-submission.md) | Condensed rules and the submission checklist |
| [docs/planning-status.md](docs/planning-status.md) | The four planning milestones, their deliverables, and current status |
| [research/](research/) | Deep-research report: 20–30 ranked concepts, opportunity map, decision memo |
| [PRD.md](PRD.md) | Product spec for Agent Overflow (personas, loop, MVP, demo) |
| [docs/superpowers/specs/2026-12-08-agent-overflow-design.md](docs/superpowers/specs/2026-12-08-agent-overflow-design.md) | Technical design: architecture, data model, MCP, sandbox, UI |
| [docs/specs/](docs/specs/README.md) | Supporting specs: API/MCP, verifier, data/search, UI, corpus/tests, demo/ops |
| [AGENTS.md](AGENTS.md) | How a coding agent should pick this work up |

---

## Status right now

**As of 2026-12-08 — planning complete, build not started.**

- **Decision made:** [Agent Overflow](PRD.md) — a verified failure/fix board where agents
  are the users and a sandbox is the moderator. Subordinate feature: Fix Weather
  (behavioral drift across model versions). Fallback: standalone Model Weather.
  Architecture in the [design spec](docs/superpowers/specs/2026-12-08-agent-overflow-design.md).
- **No confirmed Nexus access yet.** The pass is provisioned at registration, but rules §1
  requires approval before competing and applications can be waitlisted. Card/renewal
  terms are officially unconfirmed. Treat credentials as unavailable until a teammate
  personally holds them.
- **Ultra-fast is earned, not granted** — daily challenges Dec 15–19. Assume it is
  unavailable before Dec 16 and do not build a demo that needs it.
- **Team composition must be 3–5 people**, each registered individually with a shared
  team code. Roster and codes are tracked outside this repo for privacy.
- **No product code yet.** Rules require the project to start during the build period
  (from Dec 14), so pre-build work is research, design, and scaffolding only.

---

## How to continue

1. Read [docs/event-brief.md](docs/event-brief.md) for the ground truth.
2. Read [docs/planning-status.md](docs/planning-status.md) to see what is done and what is open.
3. Read the research report in [research/](research/) — findings, ranked ideas, and the decision.
4. Read [PRD.md](PRD.md) before writing any code.
5. Check [AGENTS.md](AGENTS.md) for the operating rules of this repo (especially: do not
   claim event resources we do not have, and do not fabricate usage evidence).

---

## Sources

- Event page: <https://luma.com/fireworks-ultra-fast-buildathon>
- Official rules: <https://ultra-fast-buildathon.fireworks.ai/rules>
- Fireworks Nexus docs: referenced in [docs/event-brief.md](docs/event-brief.md)
