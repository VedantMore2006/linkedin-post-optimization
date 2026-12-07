**Arm:** R6 — Social Media Skills `linkedin-skill`. Voice-from-past-posts
step skipped (no `work/voice.py` run in this pilot — no live account
connection), so this follows its generic rules directly: hook above the
~140-char mobile fold, no engagement bait, no hashtag walls, no AI phrasing,
results compared only against the account's *own* past posts (never
external benchmarks), explicit honest-expectations framing ("reach on
LinkedIn has fallen for most accounts" is this skill's own documented
default caveat — applied here since it matches this account's real Dec 1–7
data).

---

We cut our pose model's CPU time by up to 92.7% this week. Here's exactly what changed and what it cost us.

The classroom-monitoring pipeline had two slow habits: redoing a 450-frame camera calibration on every run, and running full PyTorch inference on every frame — on a 4-core laptop CPU, no GPU.

Day 10 fixed both. The calibration is now cached once per camera. The pose model runs through OpenVINO INT8 instead of raw PyTorch. And we stopped two models competing for the same four cores at once.

On our two real test clips: PyTorch ran at 0.81 and 0.94 FPS. The INT8 nano model ran at 4.66 and 5.82 FPS — a 92.7% drop in CPU time on the heavier clip, measured against our own earlier runs, not an industry benchmark.

It wasn't free. Median detected kids on one clip fell from 27 to 22. Teacher detection on the other stayed at 31.9%, a gap we introduced on Day 9 and haven't closed yet.

Day 11 is about getting that recall back without losing today's speed.

Attached: the CPU-time and FPS comparison table for both clips.

What's actually in the numbers matters more to us than the headline — so if anything above looks off, say so.

#ComputerVision #ObjectTracking #BuildInPublic
