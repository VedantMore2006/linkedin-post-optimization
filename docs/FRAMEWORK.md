# Framework

This document describes the methodology behind this repo, and how to extend
it as more skills, topics, and data accumulate.

## Core loop

```
topic  ->  [skill A, skill B, skill C, ...]  ->  N candidate posts
                                                        |
                                                        v
                                          score each against the rubric
                                                        |
                                                        v
                                              pick the highest scorer
                                                        |
                                                        v
                                          publish it to LinkedIn
                                                        |
                                                        v
                                   wait for real analytics, log them
                                                        |
                                                        v
                         periodically mine records/ for what's actually working
```

Every run through this loop is one **experiment**. Every experiment gets its
own folder under `experiments/` and one row (or more) in
`records/experiments_log.csv`.

## Experiment folder convention

```
experiments/<YYYY-MM-DD>_<topic-slug>/
├── topic.md               # the raw topic/context given to every skill
├── candidates/
│   ├── <skill-name>.md    # each skill's generated post, verbatim
│   └── ...
├── scorecard.md           # judging scores for every candidate, with notes
├── winner.md              # the exact text + visual plan that got published
└── attachments/           # the actual rendered attachment(s) for the winner
    └── ...                # (chart image, PDF, etc. — not just the plan for one)
```

`<topic-slug>` should be short and stable, e.g. `2026-12-07_day10-update`.

If the topic is the account's actual daily build-update post (not a
standalone deep-dive), `topic.md` must state the exact day number
explicitly as a hard constraint every arm receives — don't rely on the
folder name or metadata to carry it. See `docs/JUDGING_CRITERIA.md`
Amendment 2: a daily-update candidate that omits the day number in its
body text is scored down for it, not just corrected by hand afterward.

### Mandatory rule: an experiment isn't done until its attachment exists

A post is not `editorially_ready` if its topic needed a visual and `winner.md`
only describes one. This was missed once (the 2026-12-07 Day 10 pilot
shipped a "visual plan" paragraph in `winner.md` with no rendered file next
to it) and is now a hard rule, not a reminder:

1. If the topic has real numbers to show (a benchmark, a before/after, a
   comparison table), the winning candidate's `winner.md` **must** specify
   exactly what attachment it needs.
2. That attachment must then actually be rendered and placed in the
   experiment's `attachments/` folder before the experiment is marked done
   — not left as a description for a human to build later.
3. Follow this account's established attachment rules (from the main
   project's `CLAUDE.md`): default to a plain image (LinkedIn supports up
   to 20 in a carousel); only build a PDF when there are more than 20
   visuals, a long data table, or fixed per-page captions a raw image
   carousel can't carry. PDFs are landscape, and images inside them are
   shown in full (not cropped) unless a forced zoom-fill crop is explicitly
   requested for a single hero image.
4. Once the final post is approved, both the post text and its rendered
   attachment(s) get copied into the main project's
   `docs/linkedin_posts/LINKEDIN_POSTS_ARCHIVE.md` and
   `demos/linkedin_post_visuals/` respectively — that account's live record,
   not a copy that only exists inside this lab.

## Skills

Each skill lives in its own subfolder under `skills/`, e.g.:

```
skills/<skill-name>/
├── README.md     # source repo link, what it claims to do, install notes
└── ...           # whatever the skill itself needs (script, prompt file, etc.)
```

A "skill" here is any repeatable method for turning a topic into a candidate
LinkedIn post — it does not have to be code. It can be a prompt template, a
Claude Code skill, a standalone script, or a manual checklist. What matters is
that it's repeatable and its output can be judged the same way every time.

## Judging

See `docs/JUDGING_CRITERIA.md` for the live rubric. The rubric is versioned —
when it changes, note the change and the date at the top of that file, since
old experiment scores were judged under the old version and shouldn't be
silently treated as comparable to new ones without that context.

## Records

Two CSVs do the long-term bookkeeping:

- **`records/experiments_log.csv`** — one row per (experiment, skill)
  pairing: what topic, which skill, what it scored, and whether it won.
- **`records/analytics_log.csv`** — one row per published post: real
  LinkedIn impressions/engagements/follower-gain, linked back to the
  `experiment_id` that produced it.

Because `experiments_log.csv` captures the *predicted* winner (via judging)
and `analytics_log.csv` captures the *actual* outcome (via real LinkedIn
data), the two together let us eventually check whether the judging rubric
itself is any good — a skill that always scores well in judging but flops on
real reach is a signal to revise the rubric, not just to drop the skill.

## Scaling this up later

The folder/CSV structure is intentionally plain so it's easy to:
- add a new skill without touching existing experiments,
- add a new topic without touching the skill roster,
- later replace the CSVs with a real database or a small web dashboard
  without losing any history, since every record is already structured and
  dated.
