# LinkedIn Post Optimization

An open-ended, open-source lab for finding out what actually makes a LinkedIn
build-in-public post perform well — not by guessing, but by running multiple
post-generation approaches ("skills") against the same real topic, judging
the candidates against an explicit rubric, publishing the winner, and
tracking real LinkedIn analytics back against the method that produced it.

This repo is the permanent record. It is meant to be upgraded forever, not
finished.

## Why this exists

Writing LinkedIn posts by feel doesn't scale and doesn't compound. This repo
treats "how do I write a good build-in-public post" as an ongoing experiment:
every topic becomes a small bake-off between generation methods, every result
gets logged, and over time the log itself becomes the evidence for which
style, structure, and hook actually works for this specific audience
(computer vision engineers, recruiters, and tech hiring managers).

## How it works

1. **Pick a topic.** Usually a real daily-build update from an active project
   (e.g. "Day 10 update" from the Preschool Monitoring System project).
2. **Generate candidates.** Run the same topic through every installed skill
   in `skills/`, each producing its own version of the post.
3. **Judge the candidates.** Score every candidate against the rubric in
   `docs/JUDGING_CRITERIA.md`.
4. **Publish the winner.** Post the highest-scoring candidate to LinkedIn.
5. **Track real performance.** Once LinkedIn analytics are available for that
   post, log them in `records/analytics_log.csv`, linked back to the
   experiment that produced it.
6. **Review and upgrade.** Periodically look at the accumulated log to see
   which skills, structures, or hooks are actually winning in the real world,
   not just in the judging round — and adjust the rubric or add new skills
   accordingly.

## Repository layout

```
linkedin-post-optimization/
├── skills/                  # Each installed post-generation skill/method,
│                            # one subfolder per skill (its own README,
│                            # source, and any install notes)
├── experiments/             # One folder per experiment run:
│                            # experiments/<date>_<topic-slug>/
│                            # containing every candidate post + the judging
│                            # scorecard + the chosen winner
├── records/
│   ├── experiments_log.csv  # Every experiment run, every skill's score
│   └── analytics_log.csv    # Real LinkedIn performance per published post,
│                            # linked back to its experiment_id
└── docs/
    ├── FRAMEWORK.md         # The methodology in detail, and how to extend it
    └── JUDGING_CRITERIA.md  # The current scoring rubric (versioned, since
                             # it will evolve)
```

## Status

Early stage. Framework scaffolding is in place; skills and judging criteria
are being added incrementally as they're identified and installed.

## License

MIT — see [LICENSE](LICENSE).
