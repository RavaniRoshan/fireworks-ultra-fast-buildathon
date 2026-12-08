# PRD — Second Look

**Status:** draft for the Fireworks Ultra-fast Buildathon · **Date:** 2026-12-08
**Owner:** the 3–5 person team · **Build window:** Dec 14–20, 2026
**Related:** [research report](research/fireworks-ultra-fast-buildathon.md) ·
[event brief](docs/event-brief.md) · [rules](docs/rules-and-submission.md)

> **One line:** Second Look turns an insurance denial letter into a submission-ready,
> fully cited appeal packet — in minutes, not evenings.

---

## 1. Problem and user

### The person

**Primary persona — "Maria," 52, adult daughter and caregiver.**
Her mother had a stroke and moved to a skilled nursing facility. A letter arrives: the
plan denied the stay as "not medically necessary." Maria works full time, handles her
mother's finances, and spends one to four hours a week on the phone with insurance
(source: [PMC13275011](https://pmc.ncbi.nlm.nih.gov/articles/PMC13275011/)). She does not
know what "not medically necessary" means in policy terms, what the appeal deadline is, or
what evidence the plan says is missing.

**Secondary persona — the patient herself,** when she is well enough to manage her own
claim.

### Why this problem

- 27 hours/week average caregiving; 24% provide 40+ hours; 58% manage the care
  recipient's finances (source: [AARP/NAC 2025](https://caregivingkinetics.com/wp-content/uploads/2025/08/AARP-NAC-caregiving-in-us-2025.doi_.10.26419-2fppi.00373.001.pdf)).
- 83% of caregivers of people with age-related conditions deal with medical paperwork;
  26% specifically want help "managing recipient's paperwork/eligibility for services"
  (same source; [PMC13275011](https://pmc.ncbi.nlm.nih.gov/articles/PMC13275011/)).
- The paid alternative is an elder-law attorney at roughly $1,500–5,000 flat or
  $150–350/hour (secondary source: [jimschuster.com](https://www.jimschuster.com/how-much-should-an-attorney-charge-for-a-medicaid-application/)).
- **The asymmetry that makes this software-shaped:** of 53M Medicare Advantage prior-auth
  determinations in 2024, only 11.5% of denials were appealed — and 80.7% of appeals
  overturned the denial (source: [KFF](https://www.kff.org/medicare/medicare-advantage-insurers-made-nearly-53-million-prior-authorization-determinations-in-2024/)).
  People are not losing because appeals fail; they are losing because appeals are hard.

### Job to be done

> "When a denial arrives, help me understand exactly why, what they need, and what to send
> — before the deadline — without hiring a lawyer."

---

## 2. Positioning

**It is:** a paperwork co-pilot. It extracts the denial reason and deadline, retrieves the
relevant plan criteria, maps each criterion to evidence, drafts an appeal letter with an
inline citation for every factual claim, flags missing evidence, and exports a packet.

**It is not:** legal advice, a filing service, a medical-necessity judgement, or a
replacement for an attorney. The UI says so, once, plainly, and not as a modal obstacle.

**Why now:** appeals work four times out of five, but the effort is concentrated in exactly
the document work a model can do — read a letter, find the clause, map the evidence, draft.
The bottleneck is comprehension and assembly, not argument.

---

## 3. Key workflows

### Primary flow (the only one in the MVP)

1. **Upload** — denial letter (PDF or image) + plan document (PDF).
2. **Extract** — denial type, plan name, member/claim identifiers (redacted in demo),
   denial reason text, cited policy clauses, appeal deadline, submission channel.
3. **Retrieve** — find the plan criteria that correspond to the denial reason; show the
   exact spans.
4. **Map** — build an evidence checklist: what the plan says it needs, what the uploaded
   record contains, what is missing.
5. **Draft** — produce a letter that follows the plan's appeal structure, with an inline
   citation on every factual sentence.
6. **Check** — a deterministic pass: every citation resolves to a span; no claim without a
   source; every required field present. Unsupported claims are removed or flagged, not
   silently kept.
7. **Export** — PDF packet + a one-page "what to send and where" summary.

### States the demo must show

`uploaded → parsed → criteria found → evidence mapped → draft → checked → exported`

Each state is visible; the user can inspect the citation behind any sentence. If a field
cannot be extracted, the UI says "not found" rather than guessing.

### Failure paths (must not crash the demo)

- Unreadable PDF → ask for a clearer scan, keep the session.
- No matching policy clause → say so and show the closest candidate with a confidence note.
- Citation check fails → block export of the offending claim, show why.

---

## 4. MVP scope

In:

- One denial type (skilled-nursing "not medically necessary") and one payer family in the
  synthetic corpus. A second payer family only if day 3 is on schedule.
- Two input documents per case.
- Letter output as PDF + copyable text.
- Citation inspector (click a sentence → see the source span).
- Deterministic checker with a visible pass/fail summary.
- Synthetic corpus of 20 cases for the benchmark and demo.

Out (deliberately):

- Filing, faxing, or portal submission on the user's behalf.
- Real PHI. Demo and benchmark use synthetic or fully de-identified documents.
- EHR, payer portal, or claims-system integrations.
- Multi-language output.
- Chat-style freeform legal Q&A.
- Accounts, billing, teams, persistence beyond a session.

---

## 5. Non-goals

- Predicting whether an appeal will succeed.
- Judging whether the care was medically necessary.
- Giving legal advice or interpreting law.
- Replacing an attorney in adversarial or ERISA-litigation scenarios.
- General-purpose document chat.

---

## 6. Acceptance criteria

All criteria are checked against the 20-case synthetic benchmark, not cherry-picked demos.

- [ ] **Extraction:** denial reason and appeal deadline extracted correctly in ≥ 90% of
      cases; required-field completeness ≥ 95%.
- [ ] **Citation grounding:** 100% of factual sentences in the exported letter resolve to a
      span in an uploaded document; unsupported-claim rate ≤ 5% after the checker runs.
- [ ] **Citation recall:** ≥ 90% of the policy criteria that a human annotator marks as
      decisive are cited in the letter.
- [ ] **Determinism:** the checker produces the same verdict on the same packet across
      three runs.
- [ ] **Time:** median upload → export < 10 minutes on the benchmark machine.
- [ ] **Honesty:** every "not found" and every estimate is labelled as such in the UI and
      the exported packet.
- [ ] **Safety:** no real PHI in the repo, demo, or screenshots; the "not legal advice"
      notice is present in the exported packet.
- [ ] **Demo reliability:** the exact demo path runs three times consecutively without a
      manual fix, and a backup recording exists.

---

## 7. Benchmark and evaluation

**Corpus.** 20 synthetic cases: 10 skilled-nursing denials, 10 variations (different
deadlines, missing evidence, ambiguous clauses). Two payer families at most. Each case has
a human-written answer key: denial reason, deadline, decisive criteria, required evidence,
and the spans that support each.

**Metrics.**

| Metric | Definition | Target |
|---|---|---|
| Field F1 | Extracted vs answer-key fields | ≥ 0.90 |
| Citation precision | Cited spans that actually support the sentence | ≥ 0.95 |
| Citation recall | Decisive criteria cited | ≥ 0.90 |
| Unsupported-claim rate | Sentences with no resolvable source | ≤ 5% |
| Packet completeness | Required sections present | ≥ 95% |
| Time-to-packet | Upload to export, median | < 10 min |

**Evaluation discipline.** The answer key is written before the prompt is tuned. Ten cases
are held out and never used for prompt iteration. Report the held-out number, not the
tuned number.

---

## 8. Demo scenario (the four beats the event requires)

Target length: **2:45–3:00**. Something running by **0:10**.

1. **0:00–0:25 — The problem.** Maria, the letter, the deadline, the 11.5%-vs-80.7%
   asymmetry. One sentence: "The appeal works; the paperwork is why people don't file."
2. **0:25–0:50 — The walkthrough.** Two uploads. One screen. The agent loop visible:
   extract → retrieve → map → draft → check. Name Nexus and the model option.
3. **0:50–2:15 — The working demo, real input.** Use a held-out synthetic case, not the
   one used in development. Show the citation inspector on one sentence. Show the checker
   removing an unsupported claim. Export the PDF. Say the measured numbers out loud:
   fields complete, citations resolved, time.
4. **2:15–2:45 — Nexus and close.** Say the required sentence: "My favorite feature about
   Fireworks Nexus is…" and give a build-specific example. Then the limitation, honestly:
   one denial type, synthetic data, not legal advice.

**Production rules.** Narrate; captions on; seed realistic names and dates; cut any loading
screen; keep a backup recording open in another tab.

---

## 9. Nexus and Fireworks usage

Two distinct uses, stated separately so judges are not misled:

1. **Build-time (the required use).** Every teammate uses a Nexus-connected coding agent
   (`nexus claude`, `nexus codex`, or `nexus opencode`) with the open-weights-only option,
   which needs no third-party subscription. We keep per-teammate usage evidence from day 1,
   because the submission requires a redacted dashboard screenshot from each account.
2. **Runtime (the product's own agent).** The document agent calls a Fireworks-hosted
   open-weight model through the OpenAI-compatible endpoint. This is feature-flagged: if
   the event account's quota or rate limits are hostile on demo day, the product falls back
   to a cached deterministic path for the demo and says so.

**What we will not claim:** that runtime latency is the product's value. The value is the
cited packet. Speed is shown as a secondary observation, not the thesis.

---

## 10. Seven-day plan and roles

| Day | Goal | Owner |
|---|---|---|
| 1 (Dec 14) | Access confirmed; repo scaffold; corpus v1; output schema frozen | All |
| 2 | Extraction pipeline + answer key for 20 cases | ML + backend |
| 3 | Retrieval + citation spans; first end-to-end draft | ML + backend |
| 4 | Deterministic checker; PDF export | Backend + frontend |
| 5 | UI, citation inspector, error states; held-out evaluation | Frontend + ML |
| 6 | Demo video, README, per-teammate proof, limitations | All |
| 7 | Buffer, submission, backup recording | All |

Roles for 3–5 people: one ML/prompt owner, one backend, one frontend, one demo/docs, and
a floating generalist. If the team is three, the frontend owner also does demo/docs.

---

## 11. Risks and kill criteria

| Risk | Likelihood | Mitigation |
|---|---|---|
| Output reads as legal advice | Medium | "Assembly, not advice" framing; no success predictions; attorney review of copy if available |
| Real PHI leaks into repo/demo | Medium | Synthetic corpus only; redaction checklist before every commit |
| Payer policy PDFs unavailable | Medium | Build corpus from public plan documents and synthetic policies; document the limitation |
| Citation checker is gamed by the model | Medium | Checker is deterministic and independent of the generator; it can only remove or flag |
| Demo depends on a rate-limited endpoint | Medium | Cached path + backup recording; pre-warm the exact case |
| Scope creep into filing/payments | High | Non-goals are enforced in review; no new surfaces after day 4 |

**Kill criteria.** End of day 2: if held-out extraction F1 < 0.7, or the corpus cannot be
assembled, pivot to the **Test-Gap Agent** fallback. Day 3: if no end-to-end packet exists,
cut scope to one case and one output section rather than adding features.

---

## 12. Open questions

- Which payer family has the most accessible public policy documents?
- Does the event pass require a card, and does that block any teammate? (Organizer says
  terms are still to be confirmed.)
- Will Ultra-fast be enabled before day 3, and does it persist through judging?
- Is runtime Nexus use expected, or is build-time use sufficient? Our reading is
  build-time; confirm with organizers if the opportunity arises.
- What are the video length and caption rules? (Still pending.)

---

## 13. Fallback concept

**Test-Gap Agent.** Given a pull request, find the branch the diff leaves untested, write
the test, and prove it fails on the parent commit and passes on the branch. Same team,
same stack, no PHI, no legal risk, deterministic demo. Trigger the fallback on the kill
criteria above rather than spending day 4 defending a broken premise.
