# Topic brief given verbatim to every arm

**Type:** Daily build-in-public update (T6-shaped: project milestone), from a
real, author-confirmed project (Preschool Monitoring System, computer vision
classroom monitoring, client project — no public repo link allowed).

**Audience:** Primarily computer vision / ML engineers and technical
recruiters, per the account's own analytics demographics (64% tech/IT/software
industries; Entry 23% / Senior 13% seniority split; job titles include
Founder, Software Engineer, Computer Vision Engineer, AI Engineer).

**Facts (author-confirmed, from the project's own benchmark run, Day 10,
Intel Core i5-10210U laptop CPU, no GPU):**

- Built: a one-time static-geometry cache (`.npz`, validated by width/height/
  rotation before reuse, so the 450-frame calibration only runs once per
  camera instead of on every run), OpenVINO INT8 CPU export of the pose
  model, `max_workers=1` to avoid CPU thread contention, resolution-matched
  dynamic `imgsz`, and reduced back-row re-inference frequency.
- Local CPU benchmark, `super_fast` mode, two real test clips:
  - PyTorch baseline: `test_video1.mp4` 0.81 FPS (4509.3s CPU time);
    `test_video6.mkv` 0.94 FPS (6696.3s CPU time).
  - `yolov8s-pose` OpenVINO INT8: 1.59 FPS / 2.35 FPS (-68.1% / -70.8% CPU
    time).
  - `yolo11n-pose` OpenVINO INT8: 5.82 FPS / 4.66 FPS (-92.7% / -88.7% CPU
    time) — the biggest win.
- Honest trade-off: the `yolo11n-pose` speed-up cost some recall — median
  detected kids dropped (27→22 on clip 1), and stationary-teacher detection
  on clip 6 stayed thin (31.9%, inherited from Day 9's conf threshold change,
  not fixed yet).
- Day 11 (next): recover that recall while keeping the CPU savings.

**Constraints inherited from this account's established house rules** (for
fairness, every arm receives these as hard constraints, not stylistic
suggestions): no emojis; must end with a genuine, specific limitations
section (not a generic disclaimer); must state what visual is attached (a
benchmark comparison chart/table) since LinkedIn carousels carry no
per-image caption; no public GitHub link (client project); standard text
post, English, ≤3,000 characters.

**Format:** standard LinkedIn text post (optionally with a described visual
brief, not a rendered image, for this pilot).
