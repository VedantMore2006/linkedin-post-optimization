# Skills

Each post-generation method under test gets its own subfolder here:

```
skills/<skill-name>/README.md   # source repo link, what it claims to do, how to run it
```

## Installed skills

Full per-repo audit (commit hashes, licenses, blocked components, and why):
[`artifacts/repo-audit.json`](../artifacts/repo-audit.json). Raw clones for
inspection live in `vendor/` (gitignored — not committed; re-run the clone
step in `docs/FRAMEWORK.md` to reproduce).

| ID | Skill | Source | Status | Notes |
|---|---|---|---|---|
| R1 | Liftli LinkedIn Agent Skills | [liftli-ai/linkedin-agent-skills](https://github.com/liftli-ai/linkedin-agent-skills) | Audited, cleared for tournament | 31 skills; `linkedin-publish` disabled (no live posting) |
| R2 | LinkedIn Growth Engine | [AdrienCastelain/linkedin-growth-engine](https://github.com/AdrienCastelain/linkedin-growth-engine) | Audited, cleared for tournament | Single editorial rulebook, not a multi-skill router |
| R3 | LinkedIn Master | [hrudaymahajan/linkedin-master](https://github.com/hrudaymahajan/linkedin-master) | Audited, cleared for tournament | `linkedin-publishing`, `linkedin-auth`, and bundled `browsing-skills` excluded |
| R4 | LinkedIn Viral Toolkit | [TheZaraAI/linkedin-viral-toolkit](https://github.com/TheZaraAI/linkedin-viral-toolkit) | Partially blocked | Writer skill cleared; analyzer/capture blocked (depends on unauthorized Apify scraping) |
| R5 | LI Toolkit | [dorianganessa/li-toolkit](https://github.com/dorianganessa/li-toolkit) | Partially blocked | Server/CLI analytics-assisted writer cleared; Chrome extension collector disabled entirely |
| R6 | Social Media Skills: LinkedIn Skill | [social-media-skills/linkedin-skill](https://github.com/social-media-skills/linkedin-skill) | Audited, cleared for tournament | WoopSocial third-party publishing integration not connected |

No repo's publishing, auth, or scraping/extraction capability is enabled.
All six are read-only clones used for drafting logic and local media
preflight only; see `artifacts/repo-audit.json` for the full reasoning
behind each exclusion.

## Adding a new skill

1. Create `skills/<skill-name>/`.
2. Add a `README.md` there with: the original repo link, a one-line summary
   of its approach, and exact install/run instructions.
3. Add a row to the table above.
4. Include it in the next experiment run.
