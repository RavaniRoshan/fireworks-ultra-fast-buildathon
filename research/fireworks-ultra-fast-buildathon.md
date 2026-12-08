# Fireworks Ultra-fast Buildathon — research, ranked concepts, and decision

**Compiled:** 2026-12-08 · **Depth:** deep · **Team assumed:** 3–5 people, zero budget
**Event:** [Fireworks Ultra-fast Buildathon](https://luma.com/fireworks-ultra-fast-buildathon),
build window **Dec 14–20 2026**, submissions **Dec 21, 07:59 UTC**
**Rules:** <https://ultra-fast-buildathon.fireworks.ai/rules>

This document is the output of eight parallel research passes plus one adversarial
verification pass. It is written to survive the event: every load-bearing claim has a
source, every weakness is stated, and the decision memo names a fallback.

---

## Executive summary

The event is real, short, and narrower than its marketing suggests. Teams of 3–5 get seven
days, a free Nexus Pro pass, and a shot at up to $100k — but **access is not admission**
(approval is required and can be waitlisted), and **Ultra-fast itself must be earned**
through daily challenges from Dec 15, so it may not be available until Dec 16 at the
earliest. Any plan that assumes credentials or fast mode on day one is unsupported.

The decisive finding is about what judges actually score. Nexus is a **build-time coding
agent router**; the rules verify how you built the project, not which endpoint the product
calls at runtime. No product category is privileged, and runtime latency is **not a
scoring axis**. That frees us to pick the problem with the best evidence rather than the
one that best demonstrates tokens per second.

Judging evidence from Fireworks and HackerSquad events points consistently at narrow,
single-workflow tools with a named user and a deterministic check the model cannot fake.
Breadth loses; one verifiable number wins.

**Decision (updated 2026-12-08):** build **Agent Overflow** — a board where agents post
failures and only execution-verified fixes are published, with **Fix Weather** as a
subordinate drift check. The earlier Second Look decision is retained later in this
document as the research-stage record. **Fallback:** standalone **Model Weather**.

---

## Background and key terms

| Term | What it actually means |
|---|---|
| **Fireworks Nexus** | A coding-agent router with its own account, sign-in, and billing, separate from the Fireworks platform. It maps supported coding agents onto Fireworks models. |
| **Nexus Auto** | A per-turn router (`model="auto"`). Requires the team's own Claude/Codex subscription or API keys for closed-model turns. |
| **Open-weights-only** | A Nexus setting that routes only to Fireworks-hosted open-weight models. Requires no third-party subscription — the zero-budget option. |
| **Ultra-fast** | A **serverless inference mode**, not a Nexus feature. Distinct model IDs (`…deepseek-v4p1-flash-1017-ultrafast`, `…kimi-k3p1-pro-ultrafast`), roughly 4× the standard price, 3–6× generation speed. |
| **HackerSquad** | The event platform: applications, builder dashboard, submission intake, demo video hosting. |
| **Track** | Startup or Indie. Both need 3–5 people; the judged emphasis differs (see §3). |

Source: <https://docs.fireworks.ai/nexus/plans>,
<https://docs.fireworks.ai/serverless/serverless-modes>.

---

## 1. Event reality — what is fixed and what is not

Fixed:

- Build window **Dec 14–20, 2026**; live kickoff **Mon Dec 14**; submissions close
  **Mon Dec 21, 07:59 UTC** (= Sun Dec 20, 11:59 PM PST). Verified across the home page,
  rules, waiver, and Fireworks' own X post.
- **Teams of 3–5**, every teammate registers individually with the same team code; solo
  entries are ineligible.
- New project, started inside the window; prior work must be disclosed and credited.
- Submission needs a public repo, a four-beat demo video, team/track info, and a redacted
  Nexus dashboard screenshot **from each teammate's account**.

Not fixed, and therefore risky:

- **Admission.** The home page says "Everyone who registers gets 7 days of Nexus Pro
  free," but rules §1 requires approval before competing and the waiver says applications
  may be approved, waitlisted, or declined. The coherent reading: the pass is provisioned,
  admission is not guaranteed.
- **Card terms.** The waiver states the event pass's payment-card and renewal terms are
  "still to be confirmed." A secondary report describes a $1 hold converting to $8/month,
  but that is the general Nexus checkout, not the event pass. Treat as unknown.
- **Ultra-fast availability.** Earned via challenges Dec 15–19 (post at 17:00 UTC, submit
  by 23:00 UTC, enabled "by the following day"). Realistic first use: **Dec 16**. Whether
  the booster persists through judging is unstated.
- **Quotas.** Nexus included-usage size is published nowhere; the documented failure mode
  is that agent turns pause until the window resets.
- **Judging weights, video length, caption rules, prize split, judge identity** — all
  explicitly pending.

Sources: <https://ultra-fast-buildathon.fireworks.ai/>, [rules](https://ultra-fast-buildathon.fireworks.ai/rules),
[waiver](https://ultra-fast-buildathon.fireworks.ai/waiver),
[Luma](https://luma.com/fireworks-ultra-fast-buildathon).

---

## 2. Platform reality — what Nexus and Ultra-fast actually are

Two products are conflated by the event name, and the difference matters for what we build.

- **Nexus is a build-time router**, with separate accounts and billing from the Fireworks
  platform: "A platform API key does not carry a Nexus plan." (source:
  <https://docs.fireworks.ai/nexus/plans>)
- **Ultra-fast is a serverless mode** with two router IDs, sold at roughly 4× standard
  price: DeepSeek V4.1 Flash 1017 at $1.20/$4.80 per 1M in/out vs $0.30/$1.20 standard.
  (source: <https://docs.fireworks.ai/serverless/pricing>)
- **12 coding harnesses** are supported, including Claude Code, Codex, OpenCode, Cursor
  IDE, VS Code, Copilot, and Claude Desktop. Cline and Aider are not Nexus CLI harnesses.
  (source: <https://docs.fireworks.ai/nexus/harnesses>)
- **Open-weights-only needs no third-party subscription**; Nexus Auto needs the team's own
  Claude/Codex subscription or API keys. For a zero-budget team, open-only is the only
  honest option. (source: <https://ultra-fast-buildathon.fireworks.ai/> registration form)
- **Pricing and limits:** Pro $8/month, Team $10/seat; Pro/Team do not include direct
  open-model selection (Enterprise only). Included usage has no published size. (source:
  <https://docs.fireworks.ai/nexus/plans>, <https://docs.fireworks.ai/nexus/open-models>)
- **A plain platform account gets $1 of credit, then, without a payment method, the account
  is suspended**; 10 requests/minute. Do not point a runtime demo at a fresh platform
  account. (source:
  <https://docs.fireworks.ai/faq-new/billing-pricing/what-happens-when-i-finish-my-1-dollar-credit>)
- **Serverless rate limits are adaptive per account and per model**, and staying under them
  does not prevent `503 Service Overloaded` under load. (source:
  <https://docs.fireworks.ai/serverless/rate-limits>)

**Planning consequence:** use Nexus to build (it is a requirement and a judged criterion),
but do not build a product whose demo depends on a runtime Fireworks endpoint we have not
load-tested on the event account. If the product does call Fireworks at runtime, call an
open-weight model and pre-warm the exact path.

---

## 3. Judging — what actually wins

The rubric is unpublished by design. What is published:

- **Track emphases.** Indie: "How well the project uses Nexus (required). Originality,
  ambition, and whether the build works end to end." Startup: "How well the project uses
  Nexus (required). Technical execution and whether customers could use it tomorrow."
  (source: <https://ultra-fast-buildathon.fireworks.ai/>)
- **Verified Nexus use gates prizes**; token count, spend, and estimated savings earn
  **zero** judging points. (source: [rules](https://ultra-fast-buildathon.fireworks.ai/rules) §9)
- **The video is a four-beat artifact**: problem → walkthrough incl. Nexus use → working
  demo with a real input → "My favorite feature about Fireworks Nexus is…" with an
  example. (source: <https://ultra-fast-buildathon.fireworks.ai/what-to-submit>)

What comparable events reward, repeatedly:

- **Narrow, single-workflow tools with a headline number.** Fireworks: Deploy winners were
  a PID-tuning tool (76 vs 27 on held-out ControlEval), an ATC-radio parser (parity with a
  frontier model at lower cost), and a clinical-trial pre-screener (74.1% on 900 pairs).
  (source: <https://hackersquad.io/events/fireworks-deploy-with-microsoft-nvidia>)
- **A deterministic check the model cannot fake.** Top Agent Harness projects paired an LLM
  with server-side invariants: "three operations attempted, exactly one row written";
  "849 evidence claims, 0 hallucinated fields". (source:
  <https://hackersquad.io/events/truefoundry-agent-harness-hackathon>)
- **The removal test for platform prizes.** HackerSquad language is explicit that removing
  the sponsor product must break the workflow — "status posting or logging an externally
  orchestrated workflow does not qualify." (source:
  <https://hackersquad.io/events/the-ai-conference-hack-day-2026>)
- **Demo craft beats code craft at the margin.** Five independent organizers converge on a
  ~3-minute, four-beat structure; show something running within the first 10–30 seconds;
  narrate; seed realistic data; keep a backup recording. (sources:
  <https://info.devpost.com/blog/6-tips-for-making-a-hackathon-demo-video>,
  <https://blog.jetbrains.com/ai/2026/06/how-to-win-a-hackathon-notes-from-the-judging-table/>)

**Correction carried from verification:** Fireworks: Deploy was a fine-tuning + eval event.
Its winners are a useful *shape* precedent (narrow + measured), not a scoring precedent for
this event, which never mentions fine-tuning and explicitly zeroes spend/savings.

---

## 4. Latency — where speed is perceptible, and why it barely matters here

If the product itself were latency-bound, the evidence ranks categories sharply:

| Category | Threshold that matters | Evidence |
|---|---|---|
| Voice agents | <1 s end-to-end; <500 ms feels human | (source: <https://livekit.com/blog/sequential-pipeline-architecture-voice-agents>) |
| Inline coding | 300–500 ms; acceptance falls past 1 s | (source: <https://arxiv.org/abs/2305.12050v2>) |
| Chat / reading | saturates ~5–20 tok/s; faster is imperceptible | (source: <https://arxiv.org/abs/2404.16283v2>) |
| Simultaneous translation | 1–3 s tolerated | (source: <https://arxiv.org/abs/2508.07964v1>) |
| Live captions | engineering ideal <300 ms; usability ceiling ~2 s | (source: <https://arxiv.org/abs/2604.25611v1>) |

But the event does not score runtime latency. **Speed is a demo garnish, not a product
thesis**, unless the product is genuinely voice or inline-coding. A 1,200 tok/s voice demo
earns nothing extra under the published criteria; a paperwork tool that finishes in 40
seconds is fully eligible.

This overturns the premise of the latency research as a selection tool. It is retained
here for one reason: it tells us where a speed claim would be *believable* if we choose to
make one.

---

## 5. Opportunity map — where the evidence is strongest

Pain evidence is graded: **[A]** multi-source institutional data; **[B]** large
practitioner threads or peer-reviewed studies; **[C]** vendor/consultancy content.

| Domain | Who hurts | Pain evidence | Today's workflow | Alternatives | Whitespace | 7-day fit |
|---|---|---|---|---|---|---|
| **Caregiver insurance / benefits paperwork** | Adult child managing a parent's care | 27 h/week care; 83% of caregivers of age-related conditions handle medical paperwork; 26% want help with paperwork/eligibility **[A/B]** | Phone calls (1–4 h/week), PDFs, denial letters, elder-law attorney | Elder-law attorney $150–350/h or $1,500–5,000 flat; generic AI chat | **High** — funded prior-auth vendors sell to providers, not families | **High** — document in → cited packet out |
| **Solo trades quoting** | One-person contractor | 30–45 min per quote for a 2-hour job; up to 2 weeks for a GC quote **[B]** | Excel/Word templates, price book, pen and paper | Joist ~$16/mo; Jobber ~$39/mo; Housecall ~$60–150/mo, team-oriented | Medium — $25–30/mo gap claimed, but incumbents and AI-hostile buyers | Medium — pricing, e-sign, payments add surface |
| **SMB bookkeeping exceptions** | Owner-operator | Monthly close "5+ hours at 11pm"; software still leaves manual receipt↔transaction matching **[B]** | Bank feed + OCR + manual cleanup | Wave (free), QuickBooks/Xero $35–100/mo, outsourced ~$300/mo | Low–medium — the residual is a bank-feed/permissions problem | Medium — CSV demo easy, real feeds hard |
| **Medical bill errors** | Patient / family | Errors and EOB mismatches are a known consumer problem; appeals asymmetry is documented in MA **[A]** | Call billing office, compare EOB, write letter | Patient advocates (paid), hospital financial counselors | Medium | High — bill + EOB → discrepancy report |
| **Pro se immigration forms** | Applicant without lawyer | 3.0M pending cases; 1.4M (46%) unrepresented; 67% of recent removal orders lacked counsel **[A]** | 20+ page PDFs, fee, no help | Attorneys $3k–8k; Docketwise/Filly/Lawfully sell to lawyers | High need, near-zero ability to pay | Medium — legal-advice risk, form complexity |
| **Special-ed IEP compliance** | Special educator | Meetings/paperwork cut into class time; compliance paper trail underserved vs lesson planning **[B/C]** | District templates, manual evidence gathering | SIS/IEP vendors sold to districts | Medium — district sales impossible in a week | Medium |
| **Prior authorization** | Clinic staff / physician | 12 h/week per physician; 43 requests/week; 94% say it delays care **[A]** | Portals, fax, phone | Funded vendors: Anterior $40M, Suki $90M, etc. | **Low** — most funded corner of health AI | Low — HIPAA, EHR integration, sales cycle |
| **Legal aid intake** | Low-income client / nonprofit | 92% of civil legal problems get no or insufficient help; LSC orgs turn away ~49% **[A]** | Phone intake, paper forms | Pro bono, self-help centers | High need, institutional buyer | Low — no reachable payer in 7 days |
| **Accessibility remediation** | SMB / municipality | EAA in force; ADA Title II deadline pushed to 2027–28 **[A]** | Manual audits, PDF remediation ~$15/page | Overlay vendors, consultants $15k–50k | Medium — crowded with overlays | Medium — audit tool demoable |
| **Teacher grading feedback** | K–12 teacher | 84% lack time for grading/planning/paperwork **[A]** | Rubrics, comment banks, evenings | MagicSchool/ChatGPT for planning; grading less served | Medium | High — rubric + work → cited feedback |

Sources: <https://www.ama-assn.org/press-center/ama-press-releases/ama-survey-indicates-prior-authorization-wreaks-havoc-patient-care>,
<https://www.kff.org/medicare/medicare-advantage-insurers-made-nearly-53-million-prior-authorization-determinations-in-2024/>,
<https://justicegap.lsc.gov/>, <https://www.vera.org/ending-mass-incarceration/reducing-incarceration/detention-of-immigrants/advancing-universal-representation-initiative/immigration-court-legal-representation-dashboard>,
<https://caregivingkinetics.com/wp-content/uploads/2025/08/AARP-NAC-caregiving-in-us-2025.doi_.10.26419-2fppi.00373.001.pdf>,
<https://pmc.ncbi.nlm.nih.gov/articles/PMC13275011/>,
<https://www.reddit.com/r/Contractor/comments/1rk9i6k/how_long_does_it_actually_take_you_to_write_up_a/>,
<https://www.reddit.com/r/smallbusiness/comments/1noa6lt/anyone_else_lose_their_mind_doing_bookkeeping/>,
<https://tntp.org/wp-content/uploads/2025/07/Teachers-Time-Use-Executive-Summary.pdf>.

### The three findings that decide the choice

1. **The appeal asymmetry is the strongest single fact in the corpus.** Of 53M Medicare
   Advantage prior-auth determinations in 2024, only **11.5% of denials were appealed —
   and 80.7% of appeals overturned the denial** (source:
   <https://www.kff.org/medicare/medicare-advantage-insurers-made-nearly-53-million-prior-authorization-determinations-in-2024/>).
   The system is not failing because appeals don't work; it fails because people give up.
   That is a software-shaped problem.
2. **The caregiver is a reachable, motivated buyer, and the incumbent set is thin.**
   Funded competition targets providers and payers, not families; the paid alternative is
   an elder-law attorney at $150–350/h. (source:
   <https://www.jimschuster.com/how-much-should-an-attorney-charge-for-a-medicaid-application/>,
   secondary on amounts)
3. **Saturated categories are saturated for a reason we can avoid.** Meeting notes, generic
   chat, writing assistants, and support bots are crowded or bundled; the gap is in
   vertical, document-heavy, regulated work (source:
   <https://dev.to/volutiontech/i-read-1674-app-store-reviews-of-the-top-ai-note-takers-the-1-complaint-isnt-the-ai-212c>,
   plus vendor analyses at <https://preuve.ai/blog/is-the-ai-market-saturated-2026> — treat
   the latter's market-size numbers as **[C]**).

---

## 6. Candidate concepts and ranking

### The rubric (100 points)

| Axis | Points | What earns them |
|---|---|---|
| **U — User & pain evidence** | 20 | Named user, documented pain, current workaround, frequency |
| **N — Nexus/Fireworks load-bearing** | 20 | Product or build genuinely depends on it; removal test passes |
| **D — Demo legibility & wow** | 20 | One flow, visible result in <60 s, one "this is possible now" moment |
| **F — 7-day feasibility** | 20 | 3–5 people, zero budget, no integrations we cannot get |
| **W — Whitespace** | 10 | Not a category judges have seen ten times |
| **M — Measurable outcome** | 10 | A number we can verify, not a vibe |

Scores are our judgement, informed by the evidence above. They are not measurements.

### Ranked list (29 concepts)

| # | Concept | U | N | D | F | W | M | **Total** |
|---|---|---|---|---|---|---|---|---|
| 1 | **Second Look** — denial letter → cited appeal packet for family caregivers | 19 | 15 | 19 | 15 | 7 | 9 | **84** |
| 2 | **Test-Gap Agent** — finds missing tests in a PR, proves they fail on the parent commit | 15 | 18 | 17 | 17 | 5 | 9 | **81** |
| 3 | **Quote-to-Invoice** — site photo/voice → itemized quote → e-sign → payment for solo trades | 17 | 13 | 18 | 13 | 6 | 8 | **75** |
| 4 | **Docs-Drift** — executes documentation snippets in a sandbox, flags stale claims | 13 | 17 | 15 | 15 | 6 | 8 | **74** |
| 5 | **Captioner + glossary** — sub-second live captions with domain terms and speaker labels | 15 | 15 | 18 | 13 | 5 | 7 | **73** |
| 6 | **Bill Check** — medical bill vs EOB → discrepancy report and dispute letter | 16 | 13 | 16 | 14 | 6 | 7 | **72** |
| 7 | **Agent Regression Gate** — prompt/agent snapshot tests in CI with semantic diffs | 14 | 17 | 12 | 14 | 8 | 7 | **72** |
| 8 | **A11y Fixer** — scans a PR's UI changes, fixes labels/alt text, reports axe delta | 14 | 15 | 16 | 16 | 5 | 5 | **71** |
| 9 | **Immigration Form Copilot** — interview → filled I-589/I-130 + evidence checklist | 19 | 12 | 16 | 10 | 7 | 6 | **70** |
| 10 | **Rubric Grader** — teacher rubric + student work → feedback citing rubric lines | 15 | 12 | 16 | 14 | 5 | 8 | **70** |
| 11 | **Vendor Invoice Auditor** — contract vs invoice → overcharge findings + dispute email | 15 | 12 | 15 | 14 | 6 | 7 | **69** |
| 12 | **Eldercare Navigator** — LTC/Medicaid eligibility from documents → checklist + deadlines | 17 | 12 | 13 | 12 | 6 | 8 | **68** |
| 13 | **Special-Ed IEP Assistant** — goals/notes → compliant IEP draft, missing-services flags | 16 | 12 | 14 | 12 | 7 | 7 | **68** |
| 14 | **Receipt Reconciler** — inbox + bank CSV → matched ledger + exception queue | 16 | 12 | 14 | 13 | 5 | 8 | **68** |
| 15 | **Tool-Call Fuzzer** — OpenAPI spec + agent → adversarial tool-use tests, pass rate | 12 | 17 | 11 | 15 | 8 | 5 | **68** |
| 16 | **Prompt-to-UI Diff** — generate component, screenshot-diff against a design, pass/fail | 12 | 15 | 17 | 13 | 6 | 4 | **67** |
| 17 | **Action Router** — meeting transcript → deduped tasks routed to owners in Jira/Linear | 13 | 12 | 15 | 15 | 4 | 7 | **66** |
| 18 | **Spec-to-Migration** — plain-language schema change → migration + rollback + tests | 13 | 16 | 12 | 12 | 6 | 7 | **66** |
| 19 | **Incident Timeline** — logs → evidence-linked postmortem draft | 13 | 15 | 14 | 13 | 4 | 5 | **64** |
| 20 | **Shift Handover** — voice notes → structured handoff with omissions flagged | 14 | 13 | 15 | 13 | 4 | 4 | **63** |
| 21 | **Lab TA** — answers from course materials with slide citations | 13 | 13 | 15 | 14 | 3 | 5 | **63** |
| 22 | **HoH Conversation Aid** — live summary + suggested replies in workplace chats | 13 | 12 | 14 | 13 | 4 | 5 | **61** |
| 23 | **Lit-Gap Finder** — maps a lab's papers against adjacent work, cites the gap | 12 | 13 | 12 | 15 | 5 | 4 | **61** |
| 24 | **Allergen Matrix** — menu + recipes → allergen grid and compliance gaps | 13 | 11 | 13 | 14 | 4 | 5 | **60** |
| 25 | **Codebase Q&A** — repo answers with file:line citations | 11 | 14 | 12 | 17 | 2 | 3 | **59** |
| 26 | **Dataset Search** — public datasets with source citations | 11 | 13 | 12 | 16 | 2 | 5 | **59** |
| 27 | **Field Report** — job photos → customer-ready report | 12 | 12 | 14 | 14 | 3 | 3 | **58** |
| 28 | **NPC Pacing** — LLM dialogue tuned for perceived responsiveness | 9 | 13 | 13 | 10 | 3 | 3 | **51** |
| 29 | **Voice Recipe Coach** — hands-free cooking guidance | 8 | 11 | 13 | 13 | 2 | 2 | **49** |

### Why the top of the list looks like that

**1. Second Look (84).** Highest pain evidence in the corpus, a reachable buyer, a
document-in/action-out shape that fits seven days, and a demo with an emotional payload:
a denial letter becomes a cited appeal packet while the user watches. The measurable
outcome is natural (field completeness, citation grounding, time-to-packet). The main risk
is legal: it must be a paperwork co-pilot, never advice.

**2. Test-Gap Agent (81).** The most premise-native concept. It uses the coding agent to
inspect a diff, write tests, and—critically—prove the tests fail on the parent commit, so
the "it works" claim is deterministic. Excellent demo, low data risk. It ranks second
because judges will see many coding-agent projects, and the whitespace score reflects that.

**3. Quote-to-Invoice (75).** The most visceral demo (photo → quote in 90 seconds) and
quantified pain (30–45 minutes per quote). It ranks third because the incumbents are
entrenched, the buyer is openly hostile to "AI" positioning, and pricing/e-sign/payments
add three integration surfaces a 7-day team should not carry.

**Watchlist:** Docs-Drift (74) and Captioner (73) are strong fallbacks if the top concept
hits a legal or data wall. Both have crisp, verifiable demos.

---

## 7. Shortlist of three, with the case against each

### A. Second Look — denial → appeal packet

- **User:** adult child (45–65) managing a parent's care; secondary: a patient with a
  denied claim.
- **Wedge:** the 11.5% appeal rate against an 80.7% overturn rate. The product's job is to
  remove the effort and confusion that cause abandonment.
- **Demo:** upload a (synthetic) denial letter and plan document; watch extraction, policy
  retrieval, drafting, and a citation check; export a packet.
- **Case against:** legal-advice risk (unauthorized practice of law), HIPAA if real
  documents enter the demo, and the possibility that payer policy PDFs are hard to obtain.
  Mitigation: synthetic corpus, explicit "not legal advice" framing, no filing on behalf,
  and a narrow first scope (one payer family, one denial type).

### B. Test-Gap Agent — missing tests in a PR

- **User:** a maintainer or reviewer on a small team.
- **Wedge:** the verification is deterministic — new tests must fail before the fix and
  pass after it, which is exactly the "check the model cannot fake" pattern that won
  comparable events.
- **Demo:** open a real PR, watch the agent find the uncovered branch, write the test, run
  it against the parent commit (red), then against the branch (green).
- **Case against:** crowded category; judges may have seen five of these; and "missing
  tests" is a vitamin for many teams, not a pain they will pay for.

### C. Quote-to-Invoice — solo trades

- **User:** one-person contractor or tradesperson.
- **Wedge:** 30–45 minutes per quote, a documented $25–30/month price gap, and a demo that
  any judge understands in ten seconds.
- **Case against:** incumbents at $16–60/month, a buyer segment that downvotes "just use
  ChatGPT" replies, and three integration surfaces (pricing, e-signature, payments) that
  can each eat a day.

---

## 8. Decision memo

> **Updated 2026-12-08.** After this research, the team chose **Agent Overflow** — the
> agent-to-agent verified fix board, with Fix Weather as a subordinate feature. The Second
> Look analysis below is retained as the record of the research-stage decision, not the
> current plan. Current product: [PRD](../PRD.md) and
> [design spec](../docs/superpowers/specs/2026-12-08-agent-overflow-design.md).

**Research-stage selection: Second Look.**

**Why this one.** It has the strongest evidence-to-effort ratio. The pain is documented by
institutional data, not vibes; the buyer is an individual we can reach; the workflow is a
single document-in/action-out loop; and the outcome can be checked deterministically
(every claim in the packet must map to a span in the denial letter or policy). It also
avoids the two failure modes we can predict: a saturated category and an integration we
cannot get.

**Measurable outcome.** On a held-out set of 20 synthetic denial/policy pairs:

- required-field completeness ≥ 95%;
- every factual claim cites a source span (unsupported-claim rate ≤ 5%);
- citation recall ≥ 90% for the fields that decide the appeal;
- median time from upload to export < 10 minutes, against a 3–6 hour manual baseline.

**Seven-day scope.** One payer family, one denial type, one output format (PDF packet).
No filing, no legal advice, no EHR integration, no real PHI.

**Nexus usage, stated honestly.** Nexus is used to build the project (the required use),
and the product's document agent runs on a Fireworks open-weight model. We will not claim
that runtime latency is the value; we will show the agent loop and the citation check.

**Fallback: Test-Gap Agent.** Trigger the fallback if, by end of day 2, extraction F1 on
held-out denials is below 0.7, the synthetic policy corpus cannot be assembled, or a legal
review says the core flow reads as advice rather than assembly.

**Kill criteria.** If by day 3 the packet cannot be produced end to end for one case, stop
adding scope and ship the narrowest working path; if the citation check cannot be made
deterministic, pivot to the fallback rather than demo a vibe.

---

## 9. Disagreements, corrections, and open questions

Carried from the adversarial verification pass:

1. **Access vs admission is a genuine site-level contradiction.** The home page says
   "everyone who registers" gets the pass; the rules require approval; the waiver allows
   waitlisting. Neither research pass noticed both halves. Planning response: apply on day
   one, assume nothing about admission latency, and never depend on all teammates being
   approved.
2. **The $1-hold/$8-renewal claim is unconfirmed for the event pass.** The waiver says card
   and renewal terms are still to be confirmed. Do not repeat the secondary report's claim
   as fact.
3. **The "13 harnesses" count was wrong; the docs list 12.**
4. **"Undisclosed AI assistance" is not in the rules' disqualifier list.** Rules §4 requires
   disclosure; §12 names harassment, plagiarism, fabricated evidence, and interference.
   The practical advice (disclose) stands; the citation was wrong.
5. **Fireworks: Deploy is a shape precedent, not a scoring precedent.** It rewarded
   fine-tuning and eval deltas; this event zeroes spend/savings and never mentions
   fine-tuning.
6. **Nexus Team is not required for per-teammate proof.** The requirement is a screenshot
   from each teammate's own account, not attribution inside one seat. Do not buy seats for
   this.
7. **Vendor latency ladders are syntheses, not settled science.** The 200/300/500 ms
   voice tiers come from vendor material with a commercial interest in strict numbers.
8. **The `/get-ultra-fast` "no challenges yet" state is client-rendered and was not
   reproducible**; treat challenge timing as scheduled, not confirmed-live.

Open questions that remain genuinely unresolved:

- The event pass's card/renewal terms (organizer says TBC).
- Nexus included-usage size and whether a 5-person team can exhaust it in a week.
- Whether the Ultra-fast booster persists through judging.
- Whether the product must call Nexus at runtime or only be built with it. The rules say
  "use Nexus for meaningful work on the submitted project"; the verification artifacts are
  build-window dashboard screenshots. Our reading is build-time, but this is an inference.
- Judging weights, video length, language, captions, judge identity, prize split.
- Whether the $100k pool is fixed or calculated from paid-account matching.

---

## 10. Limitations

- Market evidence is US-centric; "globally relevant" is inferred from structural similarity,
  not measured outside the US except EU accessibility law.
- Saturation and gap figures rest partly on content marketing that sells into the gaps it
  describes. They are labelled [C] where used.
- No source measures hackathon-judge exposure or win rates; demo advice is convergent
  practitioner opinion, not experimental evidence.
- The 7-day feasibility scores are our judgement from architecture complexity, not timed
  trials.
- We did not interview a caregiver or contractor. That is the single highest-value
  follow-up and can be done in a day (five questions in r/CaregiverSupport or a caregiver
  Facebook group).

---

## Sources

**Event and rules**
- <https://luma.com/fireworks-ultra-fast-buildathon>
- <https://ultra-fast-buildathon.fireworks.ai/>
- <https://ultra-fast-buildathon.fireworks.ai/rules>
- <https://ultra-fast-buildathon.fireworks.ai/waiver>
- <https://ultra-fast-buildathon.fireworks.ai/what-to-submit>
- <https://ultra-fast-buildathon.fireworks.ai/registration>
- <https://ultra-fast-buildathon.fireworks.ai/get-ultra-fast>
- <https://ultra-fast-buildathon.fireworks.ai/privacy>
- <https://x.com/FireworksAI_HQ/status/2128665667448795207>

**Platform**
- <https://docs.fireworks.ai/nexus/plans>
- <https://docs.fireworks.ai/nexus/auto>
- <https://docs.fireworks.ai/nexus/open-models>
- <https://docs.fireworks.ai/nexus/harnesses>
- <https://docs.fireworks.ai/nexus/cli-reference>
- <https://docs.fireworks.ai/nexus/metrics>
- <https://docs.fireworks.ai/serverless/serverless-modes>
- <https://docs.fireworks.ai/serverless/pricing>
- <https://docs.fireworks.ai/serverless/rate-limits>
- <https://docs.fireworks.ai/guides/quotas_usage/account-quotas>
- <https://docs.fireworks.ai/faq-new/billing-pricing/what-happens-when-i-finish-my-1-dollar-credit>
- <https://fireworks.ai/blog/ultra-fast-now-generally-available>
- <https://github.com/fw-ai-external/nexus-cli/issues/64>
- <https://github.com/fw-ai-external/nexus-cli/releases/tag/v0.12.4>

**Judging and demo craft**
- <https://hackersquad.io/events/fireworks-deploy-with-microsoft-nvidia>
- <https://hackersquad.io/events/truefoundry-agent-harness-hackathon>
- <https://hackersquad.io/events/the-ai-conference-hack-day-2026>
- <https://hackersquad.io/events/speedhacks-oct11>
- <https://openai.devpost.com/rules>
- <https://info.devpost.com/blog/6-tips-for-making-a-hackathon-demo-video>
- <https://info.devpost.com/blog/hackathon-judging-tips>
- <https://blog.jetbrains.com/ai/2026/06/how-to-win-a-hackathon-notes-from-the-judging-table/>
- <https://ycinsight.com/answers/yc-interview-how-to-demo-product>
- <https://dorahacks.io/blog/news/good-hackathon-submission>

**Latency**
- <https://hamming.ai/resources/voice-ai-latency-whats-fast-whats-slow-how-to-fix-it>
- <https://livekit.com/blog/sequential-pipeline-architecture-voice-agents>
- <https://arxiv.org/abs/2305.12050v2>
- <https://arxiv.org/abs/2404.16283v2>
- <https://arxiv.org/abs/2508.07964v1>
- <https://arxiv.org/abs/2604.25611v1>
- <https://www.nngroup.com/articles/response-times-3-important-limits/>

**Pain and market**
- <https://www.ama-assn.org/press-center/ama-press-releases/ama-survey-indicates-prior-authorization-wreaks-havoc-patient-care>
- <https://www.kff.org/medicare/medicare-advantage-insurers-made-nearly-53-million-prior-authorization-determinations-in-2024/>
- <https://justicegap.lsc.gov/>
- <https://www.vera.org/ending-mass-incarceration/reducing-incarceration/detention-of-immigrants/advancing-universal-representation-initiative/immigration-court-legal-representation-dashboard>
- <https://caregivingkinetics.com/wp-content/uploads/2025/08/AARP-NAC-caregiving-in-us-2025.doi_.10.26419-2fppi.00373.001.pdf>
- <https://pmc.ncbi.nlm.nih.gov/articles/PMC13275011/>
- <https://tntp.org/wp-content/uploads/2025/07/Teachers-Time-Use-Executive-Summary.pdf>
- <https://www.reddit.com/r/Contractor/comments/1rk9i6k/how_long_does_it_actually_take_you_to_write_up_a/>
- <https://www.reddit.com/r/smallbusiness/comments/1noa6lt/anyone_else_lose_their_mind_doing_bookkeeping/>
- <https://dev.to/volutiontech/i-read-1674-app-store-reviews-of-the-top-ai-note-takers-the-1-complaint-isnt-the-ai-212c>
- <https://preuve.ai/blog/is-the-ai-market-saturated-2026> [C]
- <https://falcoscan.com/articles/most-competitive-ai-markets> [C]
- <https://guptadeepak.com/ai-agent-observability-evaluation-governance-the-2026-market-reality-check/> [C]
- <https://www.producthunt.com/p/general/product-hunt-s-state-of-tech-discovery-q2-2026>

**Feasibility**
- <https://vercel.com/docs/plans/hobby>
- <https://supabase.com/docs/guides/platform/free-project-pausing>
- <https://developers.cloudflare.com/workers/platform/limits/>
- <https://artificialanalysis.ai/models/open-source>
- <https://gorilla.cs.berkeley.edu/leaderboard.html>
- <https://docs.fireworks.ai/guides/recommended-models>

---

## Appendix A — scoring notes

Scores reflect four inputs: the opportunity map's evidence grade, the removal test for
Nexus, the demo's legibility within the event's four-beat video, and the number of
novel surfaces (accounts, devices, payments, integrations) the build must absorb. A
concept with a strong pain story but three integration surfaces loses feasibility points;
a concept with a crisp demo but no evidence loses user points.

## Appendix B — seven-day shape

| Day | Work |
|---|---|
| 1 (Dec 14) | Confirm access; scaffold repo/app; freeze synthetic corpus (20 denial/policy pairs); define output schema |
| 2 | Extraction pipeline: denial reason, codes, deadline, required evidence |
| 3 | Policy retrieval + citation spans; drafting |
| 4 | Deterministic citation checker; packet export |
| 5 | UI polish; one end-to-end case; seed realistic data |
| 6 | Demo video, README, per-teammate usage proof, limitations section |
| 7 | Buffer, submission, backup recording |

Submission materials and per-teammate screenshots are produced in parallel from day 1,
not on the last day.

## Appendix C — submission checklist

See [../docs/rules-and-submission.md](../docs/rules-and-submission.md). Non-negotiables:
public repo, four-beat video with a real input, per-teammate redacted dashboard
screenshots, team/track info, and a live link that stays live through judging.
