**Arm:** R3 — LinkedIn Master, `linkedin-writing` module. Single central
claim identified: "a one-time geometry cache + OpenVINO INT8 cut CPU time up
to 92.7% on commodity hardware, at a measured recall cost." Educational
explanation chosen over personal-experience framing (per its "choose
educational when no personal experience is confirmed" default, even though
authorship is confirmed here — kept consistent with its documented default
behavior). Close fits the content rather than forcing a question, per its
explicit instruction not to force one.

---

A one-time caching fix and a model export cut our classroom-monitoring pipeline's CPU time by up to 92.7%, on a laptop CPU with no GPU.

The central problem on Day 9 was redundant work: a 450-frame static-geometry calibration re-ran on every pass over a video, and pose inference ran in full PyTorch, frame by frame, on an Intel Core i5-10210U (4 cores, no GPU).

Three changes on Day 10:

1. The calibration result is now cached to disk per camera (validated against resolution and rotation before reuse), so it runs once instead of every time.
2. The pose model was exported to OpenVINO INT8, which Intel CPUs run meaningfully faster than native PyTorch.
3. `max_workers=1` removed a thread-contention bottleneck from running two models at once on four cores.

Measured on two held-out test clips: PyTorch baseline ran at 0.81 and 0.94 FPS. The INT8 export of yolov8s-pose ran at 1.59 and 2.35 FPS. The smaller yolo11n-pose INT8 model ran at 4.66 and 5.82 FPS — a 92.7% reduction in CPU time on the heavier clip.

That speed came with a cost, and it's worth stating precisely rather than rounding it away: median detected children on one clip fell from 27 to 22, and detected teacher presence on the other clip remained at 31.9%, a figure that traces back to a confidence-threshold change made on Day 9, not to this round of work.

The next step is recovering that recall without losing the CPU gain — not a new optimization, a correction to this one.

Attached: a table comparing CPU time and FPS across both clips, before and after.

#ComputerVision #ObjectTracking #BuildInPublic #VitalsNVectors
