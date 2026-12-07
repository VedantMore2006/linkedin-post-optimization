**Arm:** R2 — LinkedIn Growth Engine. Modules loaded for a single post:
01 (ground rules) + 02 (anti-patterns) + 04 (engagement) + 08 (hashtags).
No brand-profile file existed, so pillars were approximated as "Expertise"
(this is a technical build post, not a personal story or promo). Applied:
Tier 1/2/3 banned-word blacklist, no banned structural patterns (no broetry,
no negation-reframe opener), Closing Type B (incomplete statement, since a
forced question would violate "don't force it" from R3/R1 too), em dash
count: 0, link-in-body avoided (none needed), 200–350 word dwell sweet spot.

---

Our classroom monitoring pipeline was spending more CPU time waiting on itself than actually watching the room.

Every run re-did a 450-frame camera calibration from scratch. Every frame got full inference on a 4-core laptop CPU, no GPU. That's the setup we had going into Day 10.

What changed:

A one-time geometry cache. The calibration now runs once per camera and gets reused — validated by resolution and rotation before trusting it. An OpenVINO INT8 export of the pose model, so the CPU runs a model built for it instead of a model built for a GPU. And `max_workers=1`, so two models stop competing for the same four cores.

The result, measured on two real clips, same hardware: PyTorch sat at 0.81–0.94 FPS. The INT8 nano model hit 4.66–5.82 FPS. CPU time dropped by as much as 92.7%.

That's the part worth posting. Here's the part worth not hiding: the faster model also missed things the bigger one caught. Median detected kids slipped from 27 to 22 on one clip. Teacher detection on another clip is still sitting at 31.9%, a gap that started with a confidence-threshold change on Day 9, not this optimization.

So Day 10 bought speed. Day 11 has to buy the recall back, on the same budget.

Attached below: the CPU-time and FPS table across both clips.

Where does the line sit for you between "fast enough" and "accurate enough" when the hardware budget is fixed.

#ComputerVision #ObjectTracking #BuildInPublic
