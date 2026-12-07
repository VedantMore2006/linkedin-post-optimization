**Arm:** R5 — li-toolkit, analytics-assisted writer. The extension-based
collector is disabled (per audit); instead, this arm was given the account's
own first-party exported analytics (`docs/linkedin_posts/` in the main
project + the Dec 1–7 pull) directly, as the protocol instructs when no
compliant automated collection path is available. This is a "same base
model, informed by real data" arm, not an independent drafting engine (li-toolkit
ships no SKILL.md — it's an analytics tool, not a voice/structure skill).

**What the data actually said, applied here:**
- This account's 4 most recent posts (Dec 4–7) show flat-to-low impressions
  (33, 51, 45, 67) and near-zero engagement on several days — a sign the
  current hooks aren't earning attention, not a sign length or structure is
  the lever.
- Within that small set, the daily-update post (33 impressions) underperformed
  the three standalone deep-dives (45–67) — weak evidence, but it argues
  against assuming a "daily update" framing alone helps.
- The account's only posts that ever crossed 900+ impressions (Nov 21, 23)
  used exactly `#ComputerVision #ObjectTracking #BuildInPublic` — kept here,
  nothing narrower added.
- **Decision:** lead with the single most concrete number in the first line,
  cut everything that doesn't serve one claim, keep it shorter than this
  account's recent posts, since none of the recent longer posts outperformed
  the baseline either.

---

92.7% less CPU time, same laptop, no GPU — here's the fix that did it.

Our classroom-monitoring pipeline was re-running a 450-frame camera calibration on every pass, and running full PyTorch inference frame-by-frame on an Intel Core i5-10210U. Slow, and not something you can deploy at scale.

Day 10's fix: cache that calibration once per camera, export the pose model to OpenVINO INT8, and stop two models fighting over four CPU cores.

Measured on two real test clips: PyTorch 0.81–0.94 FPS. OpenVINO INT8 (yolo11n-pose) 4.66–5.82 FPS.

The honest part: that speed cost recall. Detected kids dropped 27→22 on one clip; teacher detection held at 31.9% on the other, carried over from a Day 9 threshold change. Day 11 recovers that without giving the speed back.

Attached: the CPU-time and FPS table, both clips, before and after.

#ComputerVision #ObjectTracking #BuildInPublic #VitalsNVectors
