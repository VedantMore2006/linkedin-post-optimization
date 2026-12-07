**Arm:** R1 — Liftli `linkedin-post-generator` (+ `linkedin-hook-generator`
pattern selection). No `.liftli/voice.md` found, so wrote anyway per the
skill's fallback instruction. Hook pattern used: **Before/after gap**
(selected over Number+outcome because the gap — 0.81 to 5.82 FPS — is the
single most "stoppable" fact in the brief). Structure: Hook → Setup → Turn →
Meat → Takeaway → Closer, 150–300 words, plain text, 0–3 hashtags at end.

---

Ten days ago our pose model ran at 0.81 FPS on a laptop CPU. Today it runs at 5.82 FPS. Same CPU, no GPU.

Here's what actually changed.

Our classroom monitoring pipeline was re-running a 450-frame camera calibration on every single run, and doing full PyTorch inference frame by frame — on an Intel Core i5-10210U, four cores, no GPU. That's not a deployable setup.

So we cached the calibration (one `.npz` file per camera, validated and reused), exported the pose model to OpenVINO INT8, and stopped two models from fighting over the same cores.

The jump: PyTorch baseline 0.81–0.94 FPS. OpenVINO INT8 on yolov8s-pose: 1.59–2.35 FPS. On the smaller yolo11n-pose: 4.66–5.82 FPS — a 92.7% cut in CPU time on our heaviest test clip.

But speed bought something back. Median detected kids on one clip dropped from 27 to 22. Stationary-teacher detection on another clip stayed at 31.9% — a gap from Day 9's confidence tuning, not Day 10's.

Takeaway: a 7x speed-up on commodity CPU hardware is real, but it's not free, and pretending otherwise would be the easy lie.

Day 11 is about getting that recall back without giving the CPU savings back.

Attached: the FPS and CPU-time comparison across both test clips.

What's your read — chase the recall fix first, or push the speed further and fix recall separately?

#ComputerVision #BuildInPublic #VitalsNVectors
