# Winner — 2026-12-07 Day 10 update pilot

**Arm:** H — ensemble (R5's hook/brevity discipline + R3's mechanism-level
technical explanation) — score 88.5/100, superseding R5 (86/100) after
human review flagged R5 as too technically thin. See `scorecard.md` for the
full score history and why the single-judge rubric under-weighted this on
the first pass.

**Publication status: `editorially_ready`, NOT `authorized_to_publish`.**
Per protocol hard gate G5, a missing explicit human approval caps status at
editorially_ready. Nothing here has been posted.

---

## Final text

92.7% less CPU time, same laptop, no GPU — here's the actual mechanism, not just the headline.

Our classroom-monitoring pipeline had two real sources of waste: it re-ran a 450-frame camera calibration on every single pass (pure redundant work, zero accuracy benefit from redoing it), and it ran full PyTorch inference frame-by-frame on an Intel Core i5-10210U — a CPU PyTorch was never built to target.

Three fixes, each targeting a specific waste:
— Cache the calibration once per camera (validated by resolution + rotation before reuse), so it runs once instead of every run.
— Export the pose model to OpenVINO INT8 — int8 ops run natively on this CPU's vector instructions, which PyTorch's float32 graph doesn't use.
— `max_workers=1` — two models were fighting over the same 4 physical cores; running them sequentially let each one actually use all 4.

Measured on two real test clips: PyTorch 0.81–0.94 FPS. OpenVINO INT8 (yolo11n-pose) 4.66–5.82 FPS.

The honest part: that speed cost recall. Detected kids dropped 27→22 on one clip; teacher detection held at 31.9% on the other, carried over from a Day 9 threshold change. Day 11 recovers that without giving the speed back.

Attached: two charts, both clips — the CPU-time and FPS win, and the detection-recall trade-off that comes with it.

#ComputerVision #ObjectTracking #BuildInPublic #VitalsNVectors

## Attachments — rendered (see `attachments/`)

- **`post_day10_cpu_benchmark_chart.jpg`** — the first LinkedIn attachment:
  a grouped bar chart, PyTorch vs. yolov8s-pose INT8 vs. yolo11n-pose INT8,
  FPS and CPU-time-reduction % per test clip. Used as a plain image per this
  account's established rule (not a long table, not >20 visuals, so no PDF
  needed for the post itself).
- **`post_day10_detection_recall_chart.jpg`** — the second LinkedIn
  attachment, added to show the honest cost side of the same benchmark: a
  matching grouped bar chart (same palette/layout as the CPU chart) of
  median kids detected per clip across PyTorch / yolov8s-pose INT8 /
  yolo11n-pose INT8, with max annotated per bar. Ships as a 2-image
  carousel alongside the CPU chart, per the account's "default to images"
  rule (only 2 visuals total, well under the 20-image carousel limit).
- **`post_day10_cpu_benchmark.pdf`** — a supplementary 4-page landscape
  record (title page, the CPU/FPS chart full-page without cropping, the
  new detection-recall chart full-page without cropping, exact-figures
  table) built as this experiment's fuller "demo" artifact; not the
  LinkedIn attachment, kept here and in the main project for
  reference/documentation.

All three copied into the main project at
`demos/linkedin_post_visuals/post_day10_cpu_benchmark_chart.jpg`,
`demos/linkedin_post_visuals/post_day10_detection_recall_chart.jpg`, and
`demos/linkedin_post_visuals/post_day10_cpu_benchmark.pdf`, and the post
text appended to `docs/linkedin_posts/LINKEDIN_POSTS_ARCHIVE.md` there.

## What would need to happen before this is `authorized_to_publish`

1. You review and approve this exact text (or request edits) — done.
2. The comparison visual is built and attached — done.
3. You post it yourself — no tool here has LinkedIn posting access, and
   none of the six repos' publishing/auth integrations are enabled (see
   `artifacts/repo-audit.json`).
