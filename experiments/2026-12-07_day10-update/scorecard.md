# Scorecard — 2026-12-07 Day 10 update pilot

**Rubric used:** the protocol's own Section 7 (100 pts, Q1–Q10, 0–4 scale
per criterion, hard gates G1–G5) — not the repo's own placeholder
`docs/JUDGING_CRITERIA.md`, since the protocol document supplies a more
detailed, already-weighted instrument.

## Stated limitation (read before trusting this table)

The protocol calls for **3 independent judges from different model
families**, pre-registered rubric, randomized blind order, median
aggregation, adjudication on disagreement. **This pilot ran a single judge
(me, same model as every writer arm)** — a real deviation, not a hidden one.
Treat this table as directional, not as the rigorous blind-judged result the
full protocol requires. If you want the real version, the next step is
routing these same 7 anonymized drafts through at least one separate judge
(e.g. a fresh agent session with no authorship context) before trusting the
ranking enough to retire an arm.

Candidates were judged blind to source (IDs only), order randomized, then
revealed below.

| Anon ID | Q1 (16) | Q2 (12) | Q3 (14) | Q4 (12) | Q5 (10) | Q6 (8) | Q7 (8) | Q8 (8) | Q9 (6) | Q10 (6) | **Total** | Bracket |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| C1 = R3 (Master) | 16 | 9 | 14 | 6 | 7.5 | 8 | 8 | 4 | 3 | 4.5 | **80** | revise |
| C2 = G (base control) | 12 | 9 | 10.5 | 9 | 5 | 6 | 4 | 4 | 3 | 1.5 | **64** | reject |
| C3 = R1 (Liftli) | 12 | 9 | 10.5 | 9 | 10 | 6 | 6 | 6 | 6 | 4.5 | **79** | revise |
| C4 = R2 (Growth Engine) | 12 | 12 | 10.5 | 9 | 7.5 | 8 | 8 | 4 | 4.5 | 4.5 | **80** | revise |
| C5 = R4 (Viral Toolkit) | 12 | 9 | 10.5 | 6 | 10 | 6 | 6 | 6 | 2 | 6 | **73.5** | reject |
| C6 = R5 (li-toolkit, analytics-assisted) | 16 | 12 | 10.5 | 9 | 10 | 6 | 8 | 8 | 2 | 4.5 | **86** | **pass** |
| C7 = R6 (social-media-skills) | 16 | 9 | 10.5 | 12 | 7.5 | 6 | 6 | 4 | 6 | 4.5 | **81.5** | revise |

## Gate checks (G1–G4; G5 is always "pending human approval" for a private draft)

All 7 candidates: **pass** G1 (no fabricated metric — every number traces to
the real Day 10 benchmark run), G2 (no bait, no fake scarcity, no automated
engagement), G3 (no client identifiers or confidential data; client-project
no-repo-link rule respected by all), G4 (plain text, well under 3,000
characters, no broken links).

## Threshold check for the only candidate ≥85

**R5 (86):** Q1=4 (≥3 ✓), Q2=4 (≥3 ✓), Q3=3 (≥3 ✓, exactly at minimum),
Q4=3 (≥3 ✓), Q5=4 (≥3 ✓), no criterion below 2 (lowest is Q9=2). All
threshold conditions in Section 7.2 are met. **R5 passes outright — no
revision round needed.**

## Why R5 scored where it did, briefly

- **R3 / R2 (80 each):** Clean, factually tight, well-structured — but both
  lean slightly impersonal (R3's "educational, not personal" default; R2's
  module-driven neutrality), costing Q4 and Q9.
- **G (64, the control):** Scored lowest. The concrete flaw worth flagging:
  it uses `**bold**` markdown headers, which LinkedIn strips at render time
  — on the live platform this would show literal asterisks, a real Q10/Q7
  defect none of the skill-driven arms made, because several of them
  (R1, R6) explicitly document "plain text only, LinkedIn strips markdown"
  as a hard rule. That's a genuine, reproducible finding: the control
  this account has been publishing with has a rendering defect the
  installed skills catch by default.
- **R4 (73.5):** Good hook and a genuinely useful add (planted comment,
  image brief), but this pilot had to *simulate* its interactive
  question-answering loop instead of actually running it with you — a real
  process deviation that weakens how much its Q4/Q9 scores should be
  trusted either way.
- **R5 (86, winner):** The only arm that used this account's actual Dec 1–7
  analytics to make a concrete, falsifiable formatting decision (lead
  harder with the number, don't add length) rather than applying a generic
  rule. That data-grounded reasoning is what separated it — not voice, not
  hook cleverness.

## Next step if you want the rigorous version

Re-run this same 7-way comparison through an independent judge (a fresh,
context-free session) before treating this ranking as more than a directional
signal — per the protocol's own mandatory 3-judge requirement, which this
pilot did not meet.

## Update: arm H (ensemble) added after human review

Per protocol 6.1, an ensemble challenger (H) was built after seeing all 7
cold-start results and reviewing the winner (R5) with the account owner.
The owner's own critique — R5 was appropriately short but too thin on *why*
each fix worked — is exactly the kind of complementary-module signal
Section 10 asks for. H = R5's hook/brevity discipline + R3's mechanism-level
technical explanation.

| Anon ID | Q1 (16) | Q2 (12) | Q3 (14) | Q4 (12) | Q5 (10) | Q6 (8) | Q7 (8) | Q8 (8) | Q9 (6) | Q10 (6) | **Total** | Bracket |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| H (R5 + R3 ensemble) | 16 | 12 | 14 | 9 | 10 | 8 | 6 | 6 | 3 | 4.5 | **88.5** | **pass, new best** |

**New winner: H, 88.5/100** (up from R5's 86). Threshold check: Q1=4, Q2=4,
Q3=4, Q4=3, Q5=4 — all ≥3 ✓; lowest criterion is Q9=2, not below 2 ✓. Passes
outright, same as R5 did, but with the technical-depth gap closed.

This is a live example of why the protocol insists on human review before
finalizing a winner: the single-judge score alone picked R5; the account
owner's read of R5 caught something the rubric's Q3 weighting under-scored
on the first pass, and the ensemble it produced now beats every original arm.

## Rubric amendment triggered by this experiment

This pilot's judging gap (R5 passed Q3 while being mechanism-thin) is now a
permanent rubric amendment: `docs/JUDGING_CRITERIA.md`, Amendment 1. Future
technical-build pilots inherit this check automatically — a draft that
reports results without the underlying mechanism cannot score above 2/4 on
Q3, which should prevent this exact gap from reaching "pass" again without a
human catching it by hand each time.
