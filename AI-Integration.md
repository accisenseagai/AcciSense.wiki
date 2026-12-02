# AI Integration

How AcciSense uses AI, from a camera frame to a phone ringing. This page is for the team: read it to explain the system in the pitch and to know where each piece lives.

## The pitch in 30 seconds

- **The AI runs next to the cameras, not in the cloud.** A GPU laptop (the camera gateway) watches each road camera live and decides on the spot whether a crash happened. The video never has to leave the site to be analysed.
- **It is several AI models, not one.** One model finds and follows every vehicle and person. A second, trained by us, recognises what a crash scene looks like. A third judges visible damage for severity. A rule engine combines what they see with how the vehicles move.
- **Every step is built to avoid false alarms.** A crash must look like a crash *and* move like a crash: sudden stop, change of direction, contact, a wreck left standing. Bad light, blur and camera shake make it stricter or pause it.
- **It learns from the operators.** Every alert an operator marks "Real accident" or "False alarm" in the dashboard becomes training and test material. A camera that keeps fooling the AI gets stricter rules and a model retrained on its own mistakes.
- **It acts, not just detects.** Within seconds of a crash: an SMS with the clip and map link, and for severe crashes an automatic call to the nearest responder.
- **Measured:** 35 of 43 crashes caught on our test clips, 0 false alarms in 57 minutes of normal traffic (see [Performance and Stats](Performance-and-Stats)).

## The whole path

```mermaid
flowchart LR
  cam[Road camera] -->|RTSP| gw[Camera gateway<br/>GPU laptop]
  subgraph gw_box [On site: the AI]
    gw --> det[Vehicle and person detector<br/>YOLO11s + ByteTrack]
    det --> eng[Crash engine<br/>motion rules]
    gw --> scene[Crash-scene model<br/>accm.pt]
    scene --> eng
    eng -->|alert| sev[Severity: damage.pt<br/>Medical priority]
    gw --> mon[Scene and sound monitors]
    mon --> eng
  end
  sev -->|clip, snapshot, AI view| db[(Supabase)]
  db --> fn[alerts function]
  fn -->|SMS + call| phone[Responders and team]
  db --> dash[Dashboard]
  dash -->|Real / False alarm verdicts| learn[Learning loop<br/>training_sync.py, hard_negatives.py]
  learn -->|stricter profile, retrained model| gw
```

## 1. Seeing: what is on the road

**Model:** `yolo11s.pt` (YOLO11 small, trained on COCO), run on every frame on the laptop's GPU in half precision.

- It finds **cars, motorcycles, buses, trucks and people** in each frame (`CLASSES` in `detect_accidents.py`).
- **ByteTrack** gives each object an ID that it keeps from frame to frame, so the system knows that "car #7" now is the same car #7 a second ago. That is what lets it measure speed, braking and turning.
- People are used in two ways:
  - **Riders:** a person whose track was a motorcycle a moment before (the detector sometimes switches label as a bike comes towards the camera). These keep counting as the vehicle.
  - **People on foot:** only when a camera's **pedestrian watch** switch is on (Camera settings, "Also watch for vehicles hitting pedestrians"). They are then drawn as a blue "person" box in the AI view and checked for being hit. Otherwise they are ignored, so someone standing next to a car never sets off an alarm.
- If the tracker loses a vehicle at the moment of impact (common with motorcycles), the engine re-links the new ID to the old vehicle when it reappears where it vanished.

## 2. Judging: did a crash happen?

The **crash engine** (`AccidentEngine` in `detect_accidents.py`) works on the tracks, not on pixels. Every vehicle is followed for 2 seconds of history, and its speed is measured in vehicle-lengths per second, so it works at any camera distance.

An alert needs several things to agree:

| Check | What it looks for |
|---|---|
| Per vehicle | Moving before (at least 0.8 vehicle-lengths/s), then a stop far harder than braking, a sudden shove forward (rear-end hit) or a sudden turn |
| Per pair | Two boxes start touching, overlap enough, and are closing in, over several frames (3 hits within 1.2 s) |
| Verification | About 1 s later: did they slow down, turn or get pushed? Vehicles that drive on normally are **not** a crash |
| Single vehicle | A steady vehicle stops much harder than braking, stays, and its box changes shape (spun, tipped, crumpled): a pole, wall or rollover |
| Wreck left behind | Something stays lying where a vehicle vanished at contact |
| Pedestrian (if on) | A moving vehicle covers part of a person whose feet are at the same depth, then the person goes down (box turns from tall to wide) or is thrown in the vehicle's direction |

What kind of crash it was is part of the alert: collision, crash scene, single-vehicle crash, rollover or wreck, collision with a pedestrian, and whether a motorcycle or bicycle was involved.

## 3. A second opinion: the crash-scene model

**Model:** `accm.pt`, our own model (YOLO26m) trained on public traffic-camera crash frames, with one class: "accident".

- It looks about **6 times a second**, whatever the camera's frame rate.
- It catches what motion alone misses: crashes where the tracker loses both vehicles at impact, and single-vehicle crashes.
- It is never trusted alone. A "crash scene" counts only when a vehicle that was driving braked hard at that spot, the model stays sure over most of 1.5 s, and the scene is at rest. Without those gates it called two white cars side by side or a car behind a signal pole a crash.

## 4. Conditions: knowing when not to trust the picture

- **Scene monitor:** low light (night sky darkness), blur, fog and rain (judged against the camera's own normal sharpness), and camera shake. Night and blur make the thresholds stricter; shake **pauses** crash scoring.
- **Scene cut:** when the picture jumps (camera switch, edited video), all tracking history is wiped so a car never "teleports" into a crash.
- **Sound monitor:** when the camera has audio, the loudness spike at the moment of the crash is saved with the alert.

## 5. After the alert: how bad is it?

- **Severity (MINOR, MODERATE, SEVERE, CRITICAL):** from impact speed, the visible damage the `damage.pt` model sees in the crash box during the next 10 seconds, and +1 when three or more vehicles are involved. It can rise as damage becomes visible. `damage.pt` only looks at an alert that already happened, so it can never add a false alarm.
- **Medical priority (IMMEDIATE, URGENT, CHECK):** from how the crash happened. A pedestrian struck, a motorcycle or bicycle rider involved, a rollover, or a high-speed impact is IMMEDIATE. A camera cannot see injuries, so this leans towards sending help. It is a heuristic, not a medical assessment.
- **Evidence:** a snapshot with the crash boxed in red, a 25 s clip (10 s before, 15 s after), and the same clip as the **AI view** with the boxes drawn on it.

## 6. From alert to phone

1. The scanner writes the alert to `incidents_live/<camera>/`.
2. The gateway uploads it to Supabase (`upload_supabase.py`): the incident row, snapshot and clips.
3. A database trigger calls the `alerts` Edge Function:
   - SMS with the clip link and a map link to the operations team and the nearest responder (by road distance, from OSRM).
   - Severe and critical: an automatic voice call to the nearest responder's hotline.
   - Through Twilio, or through the team's Android gateway phone. In test mode every message goes to the test numbers instead.
4. The dashboard shows the incident, the clip with a Camera / AI vision switch, and the responder's status.

## 7. Learning: how it gets better

This is what makes AcciSense more than a fixed model.

| Step | What happens | Where |
|---|---|---|
| Operators answer | Each incident gets "Real accident" or "False alarm" in the dashboard | Incident logs |
| Collected | Every 10 minutes the gateway downloads the answered clips into test sets | `training_sync.py` |
| Hard camera found | A camera with many false alarms gets a profile: its motion-only alerts are held until the crash-scene model also sees a crash at that spot | `hard_negatives.py profile`, `camera_profiles.json` |
| Model retrained | The crash-scene model is fine-tuned on the exact frames it got wrong on that camera | `hard_negatives.py train`, `accm_v2.pt` |
| Vehicle types | Operators answer "Is this a vehicle?" and what type (tricycle, jeepney, multicab ...) on the Training page | `vehicle_types.py`, `vehicle_finetune.py` |
| Only if better | A retrained model goes live only when the held-out test sets improve | `evaluate.py` |

**Real example, CAM-010:** a busy market street full of tricycles and motorcycles weaving past each other. On 1 December it raised 323 alerts, and operators marked 316 of the reviewed ones false. The system gave CAM-010 a profile (alerts must be confirmed by the retrained `accm_v2.pt`). Live on 2 December with the profile on, it has raised none so far.

Test sets are split **by time** (training on the morning, testing on later hours), so a model is never graded on scenes it has already seen.

## Where each part runs

| Part | Code | Runs on |
|---|---|---|
| Scanner (all AI above) | `sjroad_v2/detect_accidents.py`, one process per camera | Camera gateway laptop GPU (RTX 3050 in the demo) |
| Optional faster engine | `sjroad_v2/rust_core/`: same crash rules in Rust, one process for all cameras, 15x faster | Same laptop, off unless `gateway\scanner.txt` says `rust` |
| Gateway app | `sjroad_v2/gateway/app` (Rust): starts and restarts scanners, publishes the AI view, uploads, reports CPU/GPU use per camera | Same laptop |
| Alerts | `supabase/functions/alerts` | Supabase cloud |
| Dashboard | `frontend/` | Vercel |

The scanner publishes its **AI view** (the live picture with boxes) as a second stream, so anyone can watch exactly what the AI sees on the Footage page.

## Honest limits (good answers for judges)

- **Fixed cameras only.** Speed is measured from a still view, so a dashcam or a camera that pans breaks it.
- **Test results are not held-out yet.** The 35 of 43 and 0 false alarms were measured on clips we also tuned on. Fresh local footage from a pilot is the real test.
- **Motorcycles need frame rate.** Two-car crashes are caught at 10 frames per second; a fast motorcycle crash needs about 30.
- **Pedestrian detection is new.** It passes our synthetic tests and added no false alarms on 491 real clips, but we have no real pedestrian-crash footage to prove it catches one.
- **Severity and medical priority are heuristics**, not validated against real injury outcomes.
- **A GPU per site.** One RTX 3050 laptop handles 1 camera at full rate or about 3 at 10 frames per second.

## Questions you may get

- **"Why not just send the video to the cloud and use a big model?"** Bandwidth and delay: dozens of cameras streaming to the cloud cost more and are slower than one laptop on site. Only the alert and a 25 s clip leave the site.
- **"Is it a large language model?"** No. It is computer vision: detection and tracking models plus our own crash-scene model, combined with physics-style rules about motion. That is why it runs in real time on a laptop.
- **"How do you stop false alarms?"** Several signals must agree, bad conditions make it stricter, and every false alarm an operator marks makes the next version stricter for that camera.
- **"What if the AI is wrong?"** Operators see the clip and the AI view before acting, test mode keeps alerts on test numbers, and their verdicts train the next version.
