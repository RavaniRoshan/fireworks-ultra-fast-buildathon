# Event brief — Fireworks Ultra-fast Buildathon

Verified on **2026-12-08** from the event page and official rules. Quoted text is from
those pages; everything else is labelled as inference or open question.

## 1. Identity and format

- **Event:** Fireworks Ultra-fast Buildathon, organised by Fireworks AI with HackerSquad.
- **Format:** online, seven-day build window.
- **Premise** (event page): "Fireworks Nexus connects supported coding agents to Fireworks
  models so you can build in a tool you already use." "Ultra-fast" is "a Fireworks preview
  mode that makes select models generate responses faster."
- **Goal** (event page): "Pick one idea worth taking seriously. Build a first version, put
  it in someone's hands, and use what you learn to make the demo better."
- **Tracks:** Startup or Indie Team. Both build with Nexus; choice of model option is
  independent of track.
- **Model options:** "Nexus Auto" (open and closed models) or "Fireworks-hosted
  open-weight-only".

## 2. Timeline

| Moment | Date/time | Source |
|---|---|---|
| Planning (us) | until 2026-12-13 | — |
| Build window opens | Mon **2026-12-14** | rules §5 |
| Build window closes | Sun **2026-12-20**, 11:59 PM PST | event page, rules §5 |
| Submission deadline | Mon **2026-12-21**, 07:59 UTC | rules §5 |
| Judging | planned Mon 2026-12-21 | rules §9 |

**Contradiction, now resolved:** the Luma body line reads "December 15 — Kickoff", but
every Fireworks-owned surface says Dec 14: the home page ("Mon, Dec 14 — Nexus access
goes out. Live kickoff."), the rules ("Live kickoff Monday, December 14"), the waiver
(dated Dec 3: "The live kickoff is Monday, December 14"), and Fireworks' X post of
Dec 4 ("Live kickoff is Mon, Dec 14"). Luma's own header and JSON-LD also start on
Dec 14. The "Dec 15" line is stale copy from an earlier description; Dec 15, 17:00 UTC
is a Discord build stream. **Build starts Dec 14.**

## 3. Eligibility and registration

- Every teammate must register **individually**, as part of a **3–5 person team**, report
  country/region of residence, and be **approved** before competing (rules §1).
- Teammates link applications with a **shared team code** (event page).
- Minimum age 18 (or local age of majority).
- Must build from a location where Nexus and the chosen model option are permitted; US
  sanctions, export controls, and local contest law can affect eligibility (rules §1).
- Applications are **reviewed in waves**; a separate decision follows review (event page).
- The Luma RSVP emails the application link; the official application is on a separate
  registration site (event page).
- Solo entries are ineligible (rules §2).

**Open question:** whether applications are still open on 2026-12-08, expected review
latency, and which countries are eligible. See the logistics research section.

## 4. What must be built

- A **new project**, started during the build window (rules §3, §5).
- It must "show a working example that solves a concrete problem for a specific user"
  (rules §3).
- It must use Nexus "for meaningful work on the submitted project", with an explanation
  of how that work contributed (rules §3).
- Prior work must be identified and credited; the team must explain which parts it built
  during the event (rules §4). AI assistance must be disclosed.

## 5. Required submission materials (rules §6)

1. **Project overview** — intended user, problem, approach.
2. **Public GitHub repository** for judges.
3. **Demo video** on HackerSquad — explain the problem, run the project on screen with a
   real input, and show a specific use of Nexus. Length/presenter rules/captions pending.
4. **Team and track information** — all teammates, track, coding agent, Nexus model option.
5. **Private Nexus usage proof** — a redacted dashboard screenshot from **each teammate's**
   registered account, showing models and usage/spend during the build window, plus
   estimated savings, plus a short note on how each teammate's activity connects to the
   project.
6. Submission through **HackerSquad**; intake link and instructions to be published.

## 6. Judging

- Final criteria and weights are **pending** (rules §9).
- **Verified Nexus use is a requirement for prize eligibility** (rules §9).
- **Token count, spend, and estimated savings earn no judging points** (rules §9).
- Judges can only score entries they can review; links must stay accessible (rules §7).
- Fabricated usage, results, or contributions may disqualify (rules §8).

## 7. Prizes and access — what we actually have

- "Accepted builders will get free Fireworks Nexus access during the remote buildathon"
  (event page). The official site adds "Register and claim your Nexus Pro pass or credits"
  and "Mon, Dec 14 — Nexus access goes out."
- **Ultra-fast is not automatic.** From **Dec 15–19** Fireworks posts a daily challenge at
  17:00 UTC; you complete it in a LinkedIn or X post, submit the link and a screenshot by
  23:00 UTC, and Fireworks enables Ultra-fast on approved accounts "by the following day"
  (home page, `/get-ultra-fast`). As of Dec 8 the challenge page says "No challenges
  released yet."
- **Access ≠ admission.** The home page says "Everyone who registers gets 7 days of Nexus
  Pro free"; rules §1 requires every teammate to "receive an approval before competing";
  the waiver says applications may be approved, waitlisted, or declined. Reading: the pass
  is provisioned broadly, but **competing requires approval**. Card and renewal terms for
  the event pass are explicitly "still to be confirmed" (waiver) — do not repeat the
  $1-hold-then-$8/month claim as fact.
- Up to **$100,000** in prizes, subject to rules, prize verification, and geography
  (event page, rules §11). The privacy notice suggests the pool can be calculated from
  paid-account matching, so treat $100k as a ceiling, not a fixed number.

**Conclusion as of 2026-12-08:** the pass is free but not in hand, and **admission is not
guaranteed**. Nothing in this repo may assume credentials, approval, free inference, or a
fixed prize before a teammate personally holds them.

## 8. Operational constraints that shape the build

- Seven days total; submission materials (repo, video, per-teammate proof) eat into that.
- Per-teammate dashboard screenshots mean **each** teammate must personally use Nexus on
  the project — usage cannot be concentrated in one account.
- Public repo means no secrets, no private data, no unlicensed assets.
- Demo must run with a **real input**, so a canned slideware demo is out.

## 9. Known unknowns

1. Actual kickoff date (Dec 14 vs Dec 15).
2. Whether applications remain open, and review latency.
3. Eligible countries for participation and prizes.
4. Judging criteria and weights.
5. Demo video length, presenter rules, caption requirements.
6. Nexus quotas/rate limits for accepted teams, and which agents/models are supported.
7. Our team roster and team-code status (tracked privately, not in this repo).

Sources: <https://luma.com/fireworks-ultra-fast-buildathon>,
<https://ultra-fast-buildathon.fireworks.ai/rules>.
