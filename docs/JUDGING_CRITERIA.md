# Judging Criteria

**Version:** v1
**Last updated:** 2026-12-07
**Supersedes:** v0 (see git history — the original 7-axis/35-point
placeholder, replaced once a real rubric was available)

## Primary rubric

Judging uses the 100-point, Q1–Q10 rubric with hard gates G1–G5 from
`docs/linkedin_posts/LinkedIn_Agent_Research_and_Benchmark_Protocol.md`
(main project, Section 7) — not a rubric maintained locally. That document
is the source of truth for weights and 0/2/4 anchors. This file holds only
the **local amendments** this account has had to make to it after a pilot
exposed a gap, so the reasoning survives even after the upstream document
stops changing.

## Local amendments

### Amendment 1 — Q3 "practical utility" must include mechanism, not just result (2026-12-07)

**What happened:** the 2026-12-07 Day 10 pilot
(`experiments/2026-12-07_day10-update/`) produced a winner (arm R5, 86/100)
that stated every number correctly and scored a *passing* 10.5/14 on Q3, but
only reported outcomes ("we cached it, we exported to INT8, CPU time dropped
92.7%") with no explanation of *why* any fix worked. A human read caught
this; the rubric's own Q3 anchor ("useful principle, diagnostic, trade-off
or action readers can apply") didn't catch it, because a correct-but-shallow
causal chain can still read as "exemplary" on a quick pass.

**The fix:** Q3 is reinterpreted locally as requiring BOTH of:
1. What was done (the original anchor's bar), AND
2. **Why it worked** — the actual mechanism, stated specifically enough
   that a reader could apply the same reasoning to a different problem.
   "We cached the calibration, so it stopped redoing a 450-frame pass every
   run" passes. "We made it faster by optimizing the pipeline" does not,
   even if a number follows it.

**Enforcement:** a candidate that states results without mechanism may not
score above **2/4 on Q3**, regardless of how clean its prose or how correct
its numbers are. This caps its total low enough that a mechanism-free draft
cannot pass the ≥85 threshold on technical-build topics (T1–T5 shaped
briefs) even if every other axis is strong. For non-technical topics (T6–T8:
career milestones, opinions, non-CV subjects) where there may be no
"mechanism" to explain, judge Q3 by the original anchor instead — this
amendment applies specifically to technical/build-update content.

**Why this belongs in the rubric and not just in one draft's fix:** patching
the one winning post would only have fixed Day 10. The judging gap would
still exist for every future technical-build brief. This amendment makes the
check structural, so a future pilot's judge — human or model — catches a
mechanism-free "fast because we optimized it" draft automatically, without
relying on the account owner noticing it again by hand.

### Amendment 2 — daily-update topics must carry "Day N" framing (2026-12-07)

**What happened:** the Day 10 pilot's winning draft (arm H) never actually
said "Day 10" anywhere in the post body — the experiment folder and
metadata were labeled Day 10, but the finalized text wasn't. The account
owner caught this and fixed it by hand in the archive, consistent with
their standing house rule (`pre-school_monitoring_system/CLAUDE.md`,
"Day-number framing: only the actual daily build-update post gets Day N
framing").

**The fix:** when `topic.md` marks a brief as the account's literal daily
build-update post (not a standalone deep-dive — see the house rule's
distinction), every candidate in that experiment must include the correct
day number in its body text, not just in the experiment's own filename or
metadata. A candidate missing this cannot score above **2/4 on Q2**
(audience/semantic relevance) for a daily-update brief, since the post is
failing to correctly signal what it is to the reader.

**Enforcement going forward:** `topic.md` for any daily-update brief must
state the exact day number explicitly in its constraints section (not just
imply it from the date), so every arm — including the base control — is
working from the same explicit requirement, the same way the account's
other house rules are already passed to every arm as hard constraints.

## Notes

- Judging should still be done blind to which arm produced which candidate
  where practical, to avoid bias toward a skill just because of its source.
- Amendments accumulate here, numbered, with the date and the experiment
  that triggered each one. Don't delete a superseded amendment — if the
  upstream protocol rubric is later revised to cover the same gap natively,
  note that here and mark the local amendment retired, rather than removing
  it.
