**Arm:** H — ensemble challenger, built after seeing all 7 cold-start results
(per protocol 6.1: "add H as a combined master-skill challenger" after
initial independent tests). Combines R5's number-led hook + brevity
discipline + honest-limitations closer with R3's mechanism-level technical
explanation (why caching helps, why INT8 is faster on this CPU, why
max_workers=1 mattered) — the gap identified by human review of R5 as the
winner: short was right, technically thin was not.

---

92.7% less CPU time, same laptop, no GPU — here's the actual mechanism, not just the headline.

Our classroom-monitoring pipeline had two real sources of waste: it re-ran a 450-frame camera calibration on every single pass (pure redundant work, zero accuracy benefit from redoing it), and it ran full PyTorch inference frame-by-frame on an Intel Core i5-10210U — a CPU PyTorch was never built to target.

Three fixes, each targeting a specific waste:
— Cache the calibration once per camera (validated by resolution + rotation before reuse), so it runs once instead of every run.
— Export the pose model to OpenVINO INT8 — int8 ops run natively on this CPU's vector instructions, which PyTorch's float32 graph doesn't use.
— `max_workers=1` — two models were fighting over the same 4 physical cores; running them sequentially let each one actually use all 4.

Measured on two real test clips: PyTorch 0.81–0.94 FPS. OpenVINO INT8 (yolo11n-pose) 4.66–5.82 FPS.

The honest part: that speed cost recall. Detected kids dropped 27→22 on one clip; teacher detection held at 31.9% on the other, carried over from a Day 9 threshold change. Day 11 recovers that without giving the speed back.

Attached: the CPU-time and FPS table, both clips, before and after.

#ComputerVision #ObjectTracking #BuildInPublic #VitalsNVectors
