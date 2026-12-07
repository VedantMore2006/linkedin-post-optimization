# Experiments

One folder per experiment run, named `<YYYY-MM-DD>_<topic-slug>/`.

Each experiment folder should contain:

```
<date>_<topic-slug>/
├── topic.md          # the raw topic/context given to every skill, verbatim
├── candidates/
│   ├── <skill-name>.md
│   └── ...
├── scorecard.md       # scores for every candidate against docs/JUDGING_CRITERIA.md
└── winner.md           # the final published text + which visual was used
```

After an experiment is judged and published, add one row per candidate to
`records/experiments_log.csv`, and once real LinkedIn analytics are in for
the winner, add a row to `records/analytics_log.csv`.

_(no experiments run yet)_
