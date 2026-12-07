# Winner — 2026-12-07 Day 10 update pilot

**Arm:** R5 (li-toolkit, analytics-assisted writer) — score 86/100, passes
outright per `scorecard.md`.

**Publication status: `editorially_ready`, NOT `authorized_to_publish`.**
Per protocol hard gate G5, a missing explicit human approval caps status at
editorially_ready. Nothing here has been posted.

---

## Final text

92.7% less CPU time, same laptop, no GPU — here's the fix that did it.

Our classroom-monitoring pipeline was re-running a 450-frame camera calibration on every pass, and running full PyTorch inference frame-by-frame on an Intel Core i5-10210U. Slow, and not something you can deploy at scale.

Day 10's fix: cache that calibration once per camera, export the pose model to OpenVINO INT8, and stop two models fighting over four CPU cores.

Measured on two real test clips: PyTorch 0.81–0.94 FPS. OpenVINO INT8 (yolo11n-pose) 4.66–5.82 FPS.

The honest part: that speed cost recall. Detected kids dropped 27→22 on one clip; teacher detection held at 31.9% on the other, carried over from a Day 9 threshold change. Day 11 recovers that without giving the speed back.

Attached: the CPU-time and FPS table, both clips, before and after.

#ComputerVision #ObjectTracking #BuildInPublic #VitalsNVectors

## Visual plan

One landscape image: a simple table/bar comparison, PyTorch vs. yolov8s-pose
INT8 vs. yolo11n-pose INT8, FPS and CPU-time-reduction % per test clip (clip
1, clip 6). Default to a plain image per this account's established rule
(no PDF needed — not a long table, not >20 visuals).

## What would need to happen before this is `authorized_to_publish`

1. You review and approve this exact text (or request edits).
2. The comparison visual gets built and attached.
3. You post it yourself — no tool here has LinkedIn posting access, and
   none of the six repos' publishing/auth integrations are enabled (see
   `artifacts/repo-audit.json`).
