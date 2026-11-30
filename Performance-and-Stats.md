# Performance and Stats

All numbers were measured by the team in November 2026 on the development laptop: **RTX 3050 Laptop GPU (4 GB), 16 GB RAM, Windows 11**. Video is 1280×720. Treat them as a baseline: a bigger GPU changes the capacity numbers, not the accuracy.

## Detection accuracy

Scored with `python evaluate.py` (crash clips, `labels.csv`) and `python evaluate.py --labels labels_normal.csv` (normal traffic).

| Test set | Size | Result |
|---|---|---|
| Crash clips | 17 clips, 10.5 min, 43 labelled crashes | **35 of 43 caught** (32 of 39 two-vehicle, 3 of 4 single-vehicle), **0 false alarms** |
| Normal traffic (SLICE dataset, Caltrans cameras, CC BY 4.0) | 14 clips, 57 min: freeways, a jam, intersections, 2 at night | **0 false alarms** |

- 7 of the 8 misses are in one long compilation clip (`test_video_14`, 28 crashes in 6 minutes).
- Both sets were used while tuning, so these are not held-out results. Fresh local footage from a pilot is the real test.
- Alert confidence does not separate true from false alerts (false at 0.74, true as low as 0.53), so a confidence cut-off is not used.

### What each alert carries

- **Kind:** collision, crash scene, single-vehicle crash, rollover or wreck. Also whether a motorcycle or bicycle is involved.
- **Severity:** minor to critical, from impact speed, visible damage and the number of vehicles. It can rise in the 10 s after the alert.
- **Medical priority:** IMMEDIATE, URGENT or CHECK (a heuristic, not medically validated).
- **Evidence:** snapshot, a 25 s clip, an "AI view" clip with the boxes drawn, and the camera sound level when available.

## Speed and capacity (RTX 3050 Laptop)

| Setup | Frames checked per second |
|---|---|
| Python scanner, 1 camera, as fast as possible | 29–32 |
| Rust side build, 1 camera, every frame (`--every-frame`) | 27–39 (varies with laptop load) |
| Rust side build, 3 cameras together | about 30–39 in total, 10–13 per camera |

- **The GPU is the limit.** The two AI models together top out at about 30–39 frames per second on this GPU, shared by all cameras.
- **Frame rate matters for motorcycles.** Two-car crashes are caught at 10 frames per second. The motorcycle crash in `test_video_4` needs about 30, because the tracker loses a fast small vehicle between frames.
- **Practical capacity of one RTX 3050 laptop:** 1 camera at full rate, or about 3 cameras at 10 frames per second with a boost to 30 for 3 s when two vehicles get close. The business model assumes about 4 cameras per node with an RTX 4060; confirm in the pilot.

## Resources

| Resource | Measured |
|---|---|
| GPU memory, Python scanner | about 1 GB per camera (one process each) |
| GPU memory, Rust side build, detection and tracking only | 121 MB for 2 cameras, 169 MB for 4, 221 MB for 6 |
| RAM, live scanner | about 2.1 GB |
| Storage per incident | about 2.5 MB (clip, AI clip, snapshot); 1,000 incidents ≈ 2.5 GB |
| Node power draw | about 120 W (estimate, not measured) |

## Latency

| Path | Measured |
|---|---|
| Camera to laptop | 0.5–1.2 s (read from the camera's on-screen clock) |
| Camera to dashboard live video (LL-HLS over Tailscale Funnel) | about 1.1 s with hls.js `liveSyncDuration: 1` |
| Phone to voice box (Wi-Fi request) | 29–104 ms |
| Business target, crash to first alert | under 30 s |

Re-encoding the camera with 1 s keyframes made live video slower (1.86 s median, 9.5 s spikes), so cameras are passed through unchanged.

## Rust side build vs the live Python scanner

The live system runs `detect_accidents.py`, one process per camera. A Rust core in `sjroad_v2/rust_core/` reads every camera in one process and runs the crash engine in Rust. It is optional and off by default: the gateway uses it only when `gateway\scanner.txt` contains `rust`.

| | Python (live) | Rust side build |
|---|---|---|
| Crash engine time, all 17 clips | 13.5 s | 0.88 s (about 15× faster) |
| Alerts on the 17 clips | 35 of 43, 0 false | identical, alert for alert |
| Processes for N cameras | N | 1 |
| GPU memory | about 1 GB per camera | shared, far lower |

## Speed-ups tried and rejected

Each was measured on the same clips. Each was kept only if accuracy stayed the same.

| Idea | Result | Kept? |
|---|---|---|
| TensorRT FP16 vehicle model | Missed 1 more crash | No |
| TensorRT FP16 damage model | Missed 1 crash, added 1 false alarm | No |
| YOLO26s instead of YOLO11s | 28 of 43, 3 false alarms (the crash rules are tuned to YOLO11s) | No |
| Skip damage-model checks when no vehicle braked | 42% fewer checks, but loses a crash | No |
| GPU video decoding | CPU 25% → 15%, but 30.5 → 24.7 frames per second | No (off by default) |
| Damage model on its own thread | Same accuracy, no measurable speed gain | No |

## Models

| Model | Job |
|---|---|
| `yolo11s.pt` (COCO) | Finds cars, motorcycles, buses, trucks and riders, every frame |
| ByteTrack | Gives each vehicle an ID across frames (`match_thresh` 0.9 helps at low frame rates) |
| Crash engine (`detect_accidents.py`, `rust_core/src/engine.rs`) | Contact, sudden stop, change of direction, vehicle vanishing at contact, wreck left on the road, debris |
| `accm.pt` (trained, one class "accident") | Second signal, about 6 looks per second, behind strict gates |
| `damage.pt` (trained, damage levels) | Severity of visible damage |
