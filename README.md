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

> **Date discrepancy, unresolved:** the Luma page lists "December 15 — Kickoff", while
> the official rules say "Live kickoff Monday, December 14" and a build period of
> December 14–20. December 14, 2026 is a Monday, so the rules page is internally
> consistent and the Luma line is likely a typo. Plan for Dec 14 and treat Dec 15 as
> the outer bound. See [docs/event-brief.md](docs/event-brief.md).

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
| [PRD.md](PRD.md) | Product spec for the selected concept (personas, MVP, non-goals, acceptance criteria, demo scenario) |
| [AGENTS.md](AGENTS.md) | How a coding agent should pick this work up |

---

## Status right now

**As of 2026-12-08 (planning phase, six days before the build window).**

- **No Fireworks Nexus access.** Free access is granted to *accepted builders* during
  the buildathon. Our application/approval status is not confirmed in this repo — that
  is an open item, not an assumption. Do not plan work that depends on credentials we
  do not hold.
- **Team composition must be 3–5 people**, each registered individually with a shared
  team code. Roster and codes are tracked outside this repo for privacy; confirm before
  the deadline.
- **No product code yet.** Rules require the project to be started during the build
  period (from Dec 14), so pre-build work is research, design, and scaffolding only.
- **Planning work is complete when** the ranked concept list, decision memo, PRD, and
  demo scenario exist in this repo.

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
