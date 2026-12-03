# Progress and Roadmap

How AcciSense got from its first test run (25 Nov 2026) to today (3 Dec 2026): accuracy, false alarms, precision and recall, training, speed, latency and the size of the system, with the road ahead.

Every number here was measured by the team. Sources: `evaluate.py` runs, the training logs in `sjroad_v2/runs/`, the live incidents and operator verdicts in Supabase, and the git history. All times are Philippine time. Hardware for every speed number: RTX 3050 Laptop GPU (4 GB), 16 GB RAM.

## Where we are now (3 Dec)

| | Now | At the start |
|---|---|---|
| Crashes caught on the test set | **35 of 43 (81 % recall)** | 7 of 15 (47 %) on 25 Nov |
| False alarms on the crash clips | **0 (100 % precision)** | 2 |
| False alarms in 57 min of normal traffic | **0** | 36 |
| Live false alarms per day | **1** (2 and 3 Dec) | 323 on 1 Dec, one busy camera |
| Vehicle-type classifier, unseen crops | **62.8 %** (11 types) | 57.3 % |
| Frames checked per second, 1 camera | **32** (Python), 39 (Rust side build) | 37–46 on the first, simpler detector |
| Camera to dashboard live video | **about 1.1 s** | 1.6–2.3 s |
| Opening a camera feed in the dashboard | **0.5–0.8 s** | about 35 s |
| Our own code | **30.2k lines, 161 commits** | 2.8k lines |

---

## 1. Accuracy on the crash test set

![Crash test set: share of crashes caught, by detector version](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-crash-test.png)

`labels.csv` started as 16 clips with 15 crashes. On 26 Nov the long compilation clip `test_video_14` was labelled, and the set grew to 43 crashes, which is why recall dips at that point: the bar is measured against a harder test, not a worse detector.

- **25–26 Nov:** tuning the crash engine and adding the first crash-scene model (`accident.pt`) took recall from 47 % to 87 % on the small set and false alarms from 2 to 0.
- **27 Nov:** `accm.pt` (YOLO26m) replaced `accident.pt`. At confidence 0.6 it removed every false alarm (31/43, 0). A box-size condition then brought recall up to **35/43 with 0 false alarms**, where it has stayed through every later change.
- **30 Nov:** the Rust crash engine gives the same 35/43 alert for alert, about 15x faster.
- **2 Dec:** the CAM-010 camera profile and the retrained `accm_v2` fixed the live false alarms (section 3) without losing a crash on the test set.

7 of the 8 misses are in `test_video_14` (28 crashes in 6 minutes). Both test sets were used while tuning, so these are not held-out results.

| Version | Date | Caught | Recall | False alarms | Precision |
|---|---|---|---|---|---|
| First eval | 25 Nov 21:14 | 7 / 15 | 47 % | 2 | 78 % |
| Tuned | 25 Nov 23:23 | 9 / 15 | 60 % | 2 | 82 % |
| + accident.pt | 26 Nov 02:01 | 11 / 15 | 73 % | 2 | 85 % |
| Tuned | 26 Nov 19:12 | 13 / 15 | 87 % | 0 | 100 % |
| Set grows to 43 | 26 Nov 22:05 | 31 / 43 | 72 % | 2 | 94 % |
| Tuned | 26 Nov 22:21 | 33 / 43 | 77 % | 3 | 92 % |
| accm.pt at conf 0.6 | 27 Nov 08:40 | 31 / 43 | 72 % | 0 | 100 % |
| Size condition | 27 Nov 10:51 | **35 / 43** | **81 %** | **0** | **100 %** |
| Final five-set check | 3 Dec 02:58 | 35 / 43 | 81 % | 0 | 100 % |

Precision = true alerts / all alerts on these clips; recall = crashes caught / crashes labelled.

## 2. False alarms on normal traffic

![False alarms on 57 minutes of normal traffic](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-normal-false-alarms.png)

The normal-traffic set (`labels_normal.csv`, SLICE dataset, Caltrans cameras, 14 clips, 57 min) has no crashes, so every alert on it is a false alarm. It went from 36 to 0 in one morning of tuning on 26 Nov and has stayed at 0. The final check on 3 Dec added two more sets, also at 0: `labels_fa_test.csv` (37 min of footage that once fooled the detector) and `labels_cam010_normal_test.csv` (8 min of CAM-010).

## 3. Live cameras: false alarms per day

![Live cameras: false alarms per day](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-live-false-alarms.png)

Every live alert is reviewed by an operator in the dashboard ("Real accident" / "False alarm"). The first busy street camera, CAM-010, raised **323 false alarms on 1 Dec**: crowded traffic and street stalls looked like crashes to the crash-scene model.

What fixed it, in order:

1. **1 Dec 09:21, busy-street rule:** cut CAM-010 alerts by 78 % (65 to 14 on the reviewed clips), test set still 35/43.
2. **1 Dec 19:31, `accm_v2`:** `accm.pt` retrained with 1,411 CAM-010 frames as negatives (the false alarms operators had marked).
3. **2 Dec 08:11, camera profile:** per-camera thresholds for CAM-010. On held-out CAM-010 footage, false alarms went from **43 to 0 in 45 minutes**.

Since then: 1 false alarm on 2 Dec (CAM-009) and 1 on 3 Dec (a new camera). **This is the system learning from its operators:** the alerts they marked became the training data that removed them.

## 4. Training the models

### Crash-scene model

![Crash-scene model training](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-crash-model-training.png)

mAP50-95 measures how well the model draws a box around a crash (1.0 = perfect). Each line is one training round on the public traffic-camera crash dataset (589 validation images). The validation images resemble the training images, so these scores are higher than real-world performance. That is why every model is also scored on our own crash clips (section 1) before it is used.

| Round | Date | Base | Epochs | Precision | Recall | mAP50 | mAP50-95 | Used? |
|---|---|---|---|---|---|---|---|---|
| `accident.pt` | 26 Nov 01:51 | YOLO26s | 30 | 0.87 | 0.85 | 0.90 | 0.53 | Yes, until 27 Nov |
| + more scenes | 26 Nov 08:19 | accident.pt | 20 | 0.85 | 0.87 | 0.90 | 0.54 | No: no gain on our clips |
| `accm.pt` | 27 Nov 07:40 | YOLO26m | 24 | 0.86 | 0.83 | 0.87 | 0.49 | Yes |
| `accm_v2` (+ negatives) | 1 Dec 19:31 | accm.pt | 10 | 0.84 | 0.82 | 0.85 | 0.48 | Yes, with the camera profile |

`accm.pt` scores slightly lower on validation than `accident.pt` but was chosen because it caught more crashes with fewer false alarms on our own clips. `accm_v2` gives up a little validation score to stop the CAM-010 false alarms.

### Precision and recall of every trained detector

![Trained detectors: precision and recall](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-precision-recall.png)

Each pair is measured on that model's own validation set, so compare the two bars within a pair, not across models. `damage.pt` (22 Nov) rates visible damage for severity. The local-vehicle fine-tune (2 Dec) scored very high on validation (mAP50 0.98) but found fewer vehicles on held-out operator answers (8 of 62 vs 10 of 62), so the stock `yolo11s.pt` stays live.

### Vehicle-type classifier

![Vehicle-type classifier accuracy](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-vehicle-types.png)

A second model names each vehicle the detector finds: car, motorcycle, tricycle, jeepney, multicab, van, bus, truck, bicycle, pedicab, or not a vehicle. It is scored on 733 crops filmed after 10:00 on 1 Dec, which no model was trained on. The live model (`vehicle_types.pt`, e3: 224 px, rare types repeated to 200 training crops) gets **62.8 %** right. The e4 candidate (63.3 %) is within noise of it and not adopted yet.

## 5. Experiments that were measured and rejected

![Experiments: kept only if accuracy held](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-experiments.png)

Every speed-up or model swap was scored on the same clips and kept only if accuracy held.

| Experiment | Date | Result | Kept? |
|---|---|---|---|
| TensorRT for the crash-scene model only | 26 Nov | 13/15, 0 FA, 38 to 42 fps | Yes (then superseded by accm.pt) |
| TensorRT for both models | 26 Nov | 12/15, 3 FA, 60 fps | No |
| TensorRT FP16 vehicle model | 30 Nov | 34/43 | No |
| GPU video decoding | 30 Nov | 30.5 to 24.7 fps total | No |
| YOLO26s as the vehicle detector | 30 Nov | 28/43, 3 FA | No |
| Night blur rule | 30 Nov | 28/43 | No |
| 1280 px input, conf 0.25 | 1 Dec | 23/43, 5 FA; 17 FA on normal traffic | No |
| SmolVLM false-alarm filter | 2 Dec | Rejected 19 of 20 false alarms, but also 13 of 30 real crashes | No |
| Qwen3-VL-2B (4-bit) false-alarm filter | 2 Dec | Kept 28/30 crashes, passed 0/20 false alarms; 4.7 s per image | Promising, not integrated |

## 6. Speed

![Speed: frames checked per second](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-speed.png)

| Measurement | Date | Result |
|---|---|---|
| First detector, tracker only / with damage model | 25 Nov | 46 / 37 fps |
| Python scanner, 1 camera, headless | 26 Nov | 32 fps |
| Live scanner on a remote camera (CAM-009) | 29 Nov | about 10 fps |
| Rust core, 6 camera streams (detection only) | 30 Nov | about 65 fps total, 221 MB GPU memory |
| Rust core, 3 cameras, full pipeline | 30 Nov | 4.7 to **9.9 fps per camera** (14 to 29.7 total) |
| Rust crash engine vs Python, all 17 clips | 30 Nov | **0.88 s vs 13.5 s** (about 15x) |
| Live CAM-010 with the AI-view stream | 2 Dec | 21.1 fps, CPU 9.8 %, GPU 24 % |
| Pedestrian watch switched on | 2 Dec | +0.13 ms per frame, no change in alerts |

The GPU is the limit: about 30–39 frames per second in total on the RTX 3050, shared by all cameras. Two-car crashes are caught at 10 fps; a fast motorcycle crash needs about 30.

## 7. Latency

| Path | Date | Result |
|---|---|---|
| Camera to dashboard, first measurement | 29 Nov | 1.6–2.3 s |
| Camera to dashboard, with `liveSyncDuration: 1` | 29 Nov | **about 1.1 s** |
| Re-encoding with 1 s keyframes (rejected) | 29 Nov | 1.86 s median, 9.5 s spikes |
| Detection to Supabase upload (bug) | 1 Dec | 38–54 min, 146 of 246 alerts stuck |
| Detection to Supabase upload (fixed) | 1 Dec | seconds |
| Opening a camera feed in the dashboard | 2 Dec | 35 s to **0.5–0.8 s** (AI view 0.4 s) |

The time from crash to the first SMS or call has not been measured end to end yet. The business target is under 30 s.

## 8. Size of the system

![Codebase growth](https://raw.githubusercontent.com/wiki/accisenseagai/AcciSense/images/progress-code.png)

From one detector script to a full system in eight days: about **30,000 lines** of our own code in Python, Rust, TypeScript, JavaScript, Swift, CSS, HTML and SQL (the Android gateway app, based on an open-source project, is not counted), and **161 commits** in the AcciSense repository.

## 9. Milestones

| Date | Milestone |
|---|---|
| 25 Nov | First tracker and crash-engine evaluation; damage model retrained |
| 26 Nov | `accident.pt` trained; first tracked detector version; normal-traffic test set; test set grows to 43 crashes |
| 27 Nov | `accm.pt` becomes the crash-scene model: 35/43, 0 false alarms; AcciSense repository created |
| 28 Nov | Dashboard, Supabase backend and uploader; staff accounts |
| 29 Nov | Camera gateway (RTSP to HLS); emergency alerts; Rust gateway app with live scanning; Mac camera relay; first SMS through the Android gateway phone |
| 30 Nov | Rust core: crash engine 15x faster; night-sky guard for CAM-009 |
| 1 Dec | CAM-010 live; YouTube camera sources; Training page with operator answers; busy-street rule; uploader fix |
| 2 Dec | Camera profile and `accm_v2` from operator verdicts; pedestrian watch; Twilio SMS and calls; demo phones; Pitch Day demo |
| 3 Dec | New vehicle-type model (62.8 %); calling card and triangulation map on Pitch Day; free-text camera areas |

## 10. Roadmap

| Next step | Why | Measure of success |
|---|---|---|
| Pilot on local cameras for 2–4 weeks | Every test set so far was used while tuning; local footage is the real held-out test | Recall and live false alarms per camera-day on footage never tuned on |
| Measure crash-to-alert time end to end | Not measured yet; target under 30 s | Median and worst case over the pilot |
| Close the `test_video_14` gap | 7 of 8 misses are in dense, back-to-back crashes | Above 38/43 with 0 false alarms |
| Integrate the Qwen3-VL false-alarm filter | Passed 0/20 false alarms and kept 28/30 crashes, but takes 4.7 s per image | Fewer live false alarms with no lost crashes; filter time under 2 s |
| Camera profiles for every new camera | Per-camera thresholds fixed CAM-010 (43 to 0 false alarms) | Each new camera below 1 false alarm per day within its first week |
| Vehicle types above 75 % | Jeepneys, tricycles and multicabs need more labelled crops | Accuracy on the unseen 733 crops |
| Move live scanning to the Rust core | One process for all cameras, 15x faster engine, far less GPU memory | 4 cameras at 10 fps on one laptop GPU with the same alerts |

See [Performance and Stats](Performance-and-Stats) for the full measurements and [AI Integration](AI-Integration) for how the models work together.
