**Arm:** R4 — Viral Toolkit `linkedin-post-writer`, **cold-start mode**
(no `linkedin-analyzer` SOP exists, since the analyzer's only documented
data path is unauthorized Apify scraping — blocked per `artifacts/repo-audit.json`).
Per the skill's own fallback: told the user once that it'd be stronger with
a SOP, then continued on generic playbook veins. The skill is designed to
be interactive (AskUserQuestion loop); since this is a non-interactive pilot
run, the three choices it would normally ask the user were made on the
user's behalf and are logged below rather than actually asked, which is a
real deviation from how this skill is meant to run — noted in the scorecard.

**Simulated answers to its Step 1 questions:** (1) vein = "receipts" (numbers
as proof, since there's no SOP-backed winning vein to draw from); (2)
protagonist = the author, first-person; (3) job of this post = build
authority (not raw-reach-maximize), since the audience is CV engineers who
weight credibility over virality.

**Note:** *"This will be stronger after you run the linkedin-analyzer skill
on your post export — then I write from your actual winners instead of
generic best practice."* — surfaced once, per the skill's instruction.

---

92.7% less CPU time. Same laptop, same model, no GPU. Here are the numbers.

Day 9 of this project ended with a working pipeline that was also slow: full PyTorch inference every frame, and a 450-frame camera calibration that re-ran on every single pass. On an Intel Core i5-10210U, that's expensive.

Day 10 was three fixes:
→ Cache the calibration once per camera instead of recomputing it every run
→ Export the pose model to OpenVINO INT8
→ Stop two models from fighting over four CPU cores at once

Receipts, same two test clips, same hardware:
PyTorch: 0.81 / 0.94 FPS
yolov8s-pose INT8: 1.59 / 2.35 FPS
yolo11n-pose INT8: 4.66 / 5.82 FPS

That last number is a 92.7% cut in CPU time on the heavier clip.

Here's the number I won't round away: the faster model missed more. Detected kids dropped from 27 to 22 on one clip. Teacher detection sat at 31.9% on the other — a gap from a confidence change on Day 9, carried forward, not caused by today's work.

Day 11: get that recall back without losing the speed.

Attached: the CPU-time and FPS table, before and after, both clips.

**Planted first comment (to seed discussion, posted by the author, not automated):** "Happy to go deeper on the OpenVINO export step if anyone's hit the same CPU wall — it wasn't a one-line change."

**Image brief:** single comparison table, landscape, three rows (PyTorch / yolov8s INT8 / yolo11n INT8) × two columns (clip 1, clip 6), FPS and CPU-time-reduction % as the two numbers per cell.

#ComputerVision #BuildInPublic #VitalsNVectors
