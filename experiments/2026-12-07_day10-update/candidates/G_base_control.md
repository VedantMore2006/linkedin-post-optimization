**Arm:** G — base model, no skill applied (this account's existing house
style from `docs/linkedin_posts/`, used as the control every other arm must
beat).

---

Day 10 of building our preschool classroom monitoring system: we cut CPU inference time by up to 92.7%, with zero GPU.

**The problem:** our pose-estimation model was running full PyTorch inference on every frame, on a laptop CPU (Intel Core i5-10210U). That's expensive, and expensive doesn't scale to a real classroom deployment.

**What we built:**
- A one-time static-geometry cache, so the 450-frame camera calibration from Day 9 only runs once per camera, not on every single run.
- OpenVINO INT8 export of the pose model, routed automatically on CPU.
- `max_workers=1` to stop two models fighting for the same four cores.

**The numbers (local CPU benchmark, two real classroom clips):**
- PyTorch baseline: 0.81–0.94 FPS.
- yolov8s-pose INT8: 1.59–2.35 FPS (-68% to -71% CPU time).
- yolo11n-pose INT8: 4.66–5.82 FPS (-89% to -93% CPU time).

Attached: the before/after CPU-time and FPS comparison table across both clips.

**Honest limitations:** that nano-model speed-up isn't free. Median detected kids dropped on one clip (27 to 22), and stationary-teacher detection on the other stayed thin at 31.9% — a recall gap we inherited from Day 9's confidence threshold change, not yet fixed. Day 11 is about recovering that recall without giving back the CPU savings.

#ComputerVision #ObjectTracking #BuildInPublic #VitalsNVectors
