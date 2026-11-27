# Backend data contract: sjroad_v2 → Supabase → frontend

What goes into Supabase for each accident sjroad_v2 detects, and how each field reaches the dashboard.

## Flow

1. `sjroad_v2/detect_accidents.py` runs on a video or camera stream.
2. It writes these to `sjroad_v2/incidents/` (all JSON Lines, appended, one record per line):

   | File | When | One line per | Goes to table |
   |---|---|---|---|
   | `<YYYYMMDD_HHMMSS>_<video>_<t>s.jpg` | at the alert | alert (snapshot, crash boxed in red) | Supabase Storage |
   | `incidents.jsonl` | at the alert | alert | `incidents` (sections A + B) |
   | `incidents_final.jsonl` | 10 s after the alert, at the next alert, or at the end of the run | alert | `incidents` (section C), joined on `snapshot` |
   | `events.jsonl` | as they happen | engine note (rejected, merged, verified, ...) | `detection_events` |
   | `runs.jsonl` | at the end of a run | video or stream | `detection_runs` |

3. A human reviews the alert, fills in the fields the detector cannot know (camera, location), and uploads:
   - the snapshot to Supabase Storage (bucket suggestion: `snapshots`)
   - one row to the `incidents` table: the `incidents.jsonl` line merged with the `incidents_final.jsonl` line that has the same `snapshot`
   - the `events.jsonl` and `runs.jsonl` lines, if the team wants those tables
4. The frontend reads `incidents` (and `cameras`) and converts each row to the shape in `src/data/mock-data.js`.

## Table `incidents`

### A. Fields the frontend shows (required)

These names and values must match `src/data/mock-data.js` exactly. Otherwise filters and maps break.

| Column | Type | Example | Where it comes from |
|---|---|---|---|
| `id` | text, primary key | `INC-20261127-001` | Generated: `INC-` + date + 3-digit sequence for that day |
| `date` | date (`YYYY-MM-DD`) | `2026-11-27` | First 8 digits of the snapshot filename |
| `time` | text (`hh:mm AM/PM`) | `10:51 AM` | Digits 10-13 of the snapshot filename (`105108` → `10:51 AM`) |
| `severity` | text: `High` / `Moderate` / `Low` | `Moderate` | `final_severity` from `incidents_final.jsonl` (alert-time `severity` if missing), mapped as shown in the severity table below |
| `type` | text | `crash scene` | Detector `type` |
| `description` | text | `crash scene recognised (6 of 9 looks by the trained model); now at rest` | Detector `reasons` joined with `"; "` |
| `cameraId` | text, references `cameras.id` | `CAM-001` | **Human.** Which camera or video `source` this was |
| `location` | text (barangay name) | `Alangilan` | **Human.** Must be a name from the `locations` list in `mock-data.js` |
| `locationDescription` | text | `Northern urban district along the Jose P. Laurel Highway` | From the chosen location's `description` |
| `x`, `y` | number, 0-100 | `37`, `17` | Map position. Use the chosen location's `x` / `y` |
| `footageRef` | text | `snapshots/20261127_105108_test_video_8_3.2s.jpg` | Storage path of the uploaded snapshot (detector `snapshot`) |
| `dispatchStatus` | text | `Auto-relayed` | Constant. The only value the UI filter knows |
| `responderDestination` | text | `Nearest emergency responder` | Constant for now |
| `routingMode` | text | `AI-triggered automatic relay` | Constant for now |

### B. Detector fields to keep (not shown yet, useful later)

Copy these straight from the `incidents.jsonl` line.

| Column | Type | Example | Meaning |
|---|---|---|---|
| `confidence` | float 0-1 | `0.628` | How sure the detector is |
| `medical` | text: `IMMEDIATE` / `URGENT` / `CHECK` | `URGENT` | Medical priority |
| `medical_why` | text | `moderate impact or damage, injuries likely` | Reason for the medical priority |
| `detector_severity` | text: `MINOR` / `MODERATE` / `SEVERE` / `CRITICAL` | `MODERATE` | Raw detector severity before mapping |
| `impact` | float | `1.77` | Speed before the crash, in vehicle-lengths per second |
| `vehicles` | int[] | `{4}` | Tracker IDs of the vehicles involved |
| `box` | int[4] | `{144,304,427,497}` | Crash box in the frame, as x1, y1, x2, y2 in pixels |
| `sound_db` | float, nullable | `0.9` | Loudness spike at the crash. `null` if there is no audio |
| `degraded` | boolean | `false` | `true` if night or blur made the detector use stricter thresholds |
| `source` | text | `test_videos/test_video_8.mp4` | Video file or stream the alert came from |
| `t_event` | float, seconds | `3.17` | When the crash happens in the video |

### Severity mapping

| Detector `severity` | Frontend `severity` |
|---|---|
| `NONE` | do not upload |
| `MINOR` | `Low` |
| `MODERATE` | `Moderate` |
| `SEVERE` | `High` |
| `CRITICAL` | `High` |

### C. Values that are only final after the alert

`incidents.jsonl` is written at the moment of the alert. The detector keeps watching the crash for 10 s (`INCIDENT_WATCH_S`), and severity, medical priority and confidence can rise in that time. `kind`, `vru` and `evidence` are in `incidents.jsonl`. The rest are in `incidents_final.jsonl`. **Use the `final_*` values in the frontend's `severity`**, not the alert-time `severity`.

**Per incident** (`incidents_final.jsonl` unless noted)

| Column | Type | Example | Where it lives in sjroad_v2 |
|---|---|---|---|
| `final_severity` | text: `MINOR`..`CRITICAL` | `SEVERE` | `incident["shown"]`. Console line `[SEVERITY] SEVERE (...)`. Can rise after the alert, so the JSONL value can be stale |
| `visible_damage` | text: `NONE`..`CRITICAL` | `MODERATE` | `dmg` from `engine.severity()`. Damage the damage model sees in the crash box |
| `impact_level` | text: `MINOR`..`CRITICAL` | `MODERATE` | `imp` from `engine.severity()`. Impact speed in bands: < 1.5 / 2.5 / 4.0 vehicle-lengths/s |
| `vehicles_involved` | int | `2` | `n_veh` from `engine.severity()`. Vehicles in or overlapping the crash box. 3 or more adds +1 severity |
| `final_medical` | text: `IMMEDIATE` / `URGENT` / `CHECK` | `IMMEDIATE` | `incident["med"]`. Console line `[MEDICAL] ...`. Can change after the alert like severity |
| `final_medical_why` | text | `high-speed impact or heavy damage` | Second value from `triage()`, printed with `[MEDICAL]` |
| `final_confidence` | float 0-1 | `0.728` | `incident["conf"]`. Rises by 0.10 if debris is found later (console `[DEBRIS] ... confidence now 0.73`) |
| `debris` | boolean | `true` | `incident["debris"]`. Debris on the road around the crash, checked at the alert and for 3 s after |
| `vru` | boolean | `true` | In `incidents.jsonl`. `info["vru"]`: a motorcycle or bicycle is involved |
| `kind` | text: `collision` / `crash scene` / `single-vehicle crash` / `rollover or wreck` | `collision` | In `incidents.jsonl`. `info["kind"]`. `type` is this plus " with a motorcycle or bicycle" when `vru` is true |
| `evidence` | float | `1.0` | In `incidents.jsonl`. `info["evidence"]`: extra signals backing the alert; feeds the confidence factor |

**Per run: one row per video/stream processed** (`runs.jsonl`, suggested table `detection_runs`; the same numbers `print_summary()` prints as `[summary]`)

| Column | Type | Where it lives in sjroad_v2 |
|---|---|---|
| `source` | text | `args.source` |
| `finished` | timestamp (`YYYY-MM-DDTHH:MM:SS`, local time) | when the run ended |
| `frames` | int | `st["frames"]` |
| `video_seconds` | float | `st["frames"] / fps` |
| `avg_vehicles_per_frame`, `max_vehicles_per_frame` | float, int | `st["veh_sum"] / frames`, `st["veh_max"]` |
| `frames_no_vehicle` | int | `st["no_veh"]` |
| `tracks_created`, `relinks`, `track_resets` | int | `stats["ids"] + stats["relinks"]`, `stats["relinks"]`, `st["resets"]` |
| `shake_frames`, `low_light_frames`, `low_visibility_frames`, `scene_cuts` | int | `st["shake"]`, `st["dark"]`, `st["blur"]`, `st["cuts"]` |
| `touching_frames`, `best_pair_score` | int, float | `st["touching"]`, `st["best"]` |
| `candidates`, `verified`, `rejected`, `solo`, `damage_model_hits` | int | `engine.stats[...]` |
| `alerts` | int | `st["alerts"]` |
| `hints` | text[] | The `hint:` lines `print_summary()` prints |

**Per event: the detector's reasoning notes** (`events.jsonl`, suggested table `detection_events`, from `engine.events`). Filter `event` to `rejected` / `merged` to see candidates that did NOT become alerts.

| Column | Type | Example |
|---|---|---|
| `source` | text | `test_videos/test_video_14.mp4` |
| `event` | text: `rejected` / `merged` / `verified` / `solo` / `stranded` / `damage` / `relink` | `rejected` |
| `t` | float, seconds | `184.20` |
| `detail` | text | `vehicles (3, 7): confidence 0.41 below ...` |

**Live camera state: per frame, NOT saved** (too much data per frame; only the per-run counts go to `runs.jsonl`) (use for a camera health/status field instead)

| Field | Where it lives |
|---|---|
| `shake` | `SceneMonitor.update()` → `cond["shake"]`. Crash scoring is paused while true |
| `low_light` | `cond["low_light"]`. Mean brightness below 45. Stricter thresholds |
| `blurry` | `cond["blurry"]`. Fog, rain or blur. Stricter thresholds |
| `cut` | `cond["cut"]`. Scene cut or camera switch. The tracker resets |
| `verifying` | `engine.pending` not empty. Shown on screen as "verifying possible collision..." |

## Table `cameras`

Every `incidents.cameraId` must point to a row here.

| Column | Type | Example |
|---|---|---|
| `id` | text, primary key | `CAM-001` |
| `name` | text | `Laurel Highway` |
| `location` | text (barangay name) | `Alangilan` |
| `locationDescription` | text | `Northern urban district along the Jose P. Laurel Highway` |
| `status` | text: `live` / `offline` / `maintenance` | `live` |
| `x`, `y` | number, 0-100 | `37`, `17` |

## Worked example

Detector output, from a real run on `test_video_8.mp4`. `incidents.jsonl` line:

```json
{"source": "test_videos/test_video_8.mp4", "t_event": 3.17, "confidence": 0.628, "vehicles": [4], "impact": 1.77, "box": [144, 304, 427, 497], "reasons": ["crash scene recognised (6 of 9 looks by the trained model)", "it was driving at 1.8 vehicle-lengths/s just before", "now at rest"], "degraded": false, "snapshot": "20261127_105108_test_video_8_3.2s.jpg", "kind": "crash scene", "vru": false, "evidence": 1.0, "type": "crash scene", "severity": "MODERATE", "medical": "URGENT", "medical_why": "moderate impact or damage, injuries likely", "sound_db": 0.9}
```

Matching `incidents_final.jsonl` line. Debris was found after the alert, so confidence rose from 0.628 to 0.728:

```json
{"snapshot": "20261127_105108_test_video_8_3.2s.jpg", "final_severity": "MODERATE", "visible_damage": "NONE", "impact_level": "MODERATE", "vehicles_involved": 1, "final_medical": "URGENT", "final_medical_why": "moderate impact or damage, injuries likely", "final_confidence": 0.728, "debris": true}
```

Row to insert (the human chose `CAM-001` / Alangilan):

```json
{
  "id": "INC-20261127-001",
  "date": "2026-11-27",
  "time": "10:51 AM",
  "severity": "Moderate",
  "type": "crash scene",
  "description": "crash scene recognised (6 of 9 looks by the trained model); it was driving at 1.8 vehicle-lengths/s just before; now at rest",
  "cameraId": "CAM-001",
  "location": "Alangilan",
  "locationDescription": "Northern urban district along the Jose P. Laurel Highway",
  "x": 37,
  "y": 17,
  "footageRef": "snapshots/20261127_105108_test_video_8_3.2s.jpg",
  "dispatchStatus": "Auto-relayed",
  "responderDestination": "Nearest emergency responder",
  "routingMode": "AI-triggered automatic relay",
  "confidence": 0.628,
  "final_confidence": 0.728,
  "final_severity": "MODERATE",
  "final_medical": "URGENT",
  "final_medical_why": "moderate impact or damage, injuries likely",
  "visible_damage": "NONE",
  "impact_level": "MODERATE",
  "vehicles_involved": 1,
  "debris": true,
  "kind": "crash scene",
  "vru": false,
  "evidence": 1.0,
  "medical": "URGENT",
  "medical_why": "moderate impact or damage, injuries likely",
  "detector_severity": "MODERATE",
  "impact": 1.77,
  "vehicles": [4],
  "box": [144, 304, 427, 497],
  "sound_db": 0.9,
  "degraded": false,
  "source": "test_videos/test_video_8.mp4",
  "t_event": 3.17
}
```

## Rules for the person uploading

- **Use the final severity.** Take `final_severity` / `final_medical` / `final_confidence` from `incidents_final.jsonl` (same `snapshot`). If a run was killed before the line was written, fall back to the alert-time values.
- **Dedupe.** Running the same clip twice writes two lines that differ only in `snapshot`. Skip a line if a row with the same `source` + `t_event` already exists.
- **Column name case.** Postgres folds unquoted names to lowercase (`cameraId` → `cameraid`). Either quote the camelCase names when creating the table, or use snake_case columns and rename them in the frontend adapter.
