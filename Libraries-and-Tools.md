# Libraries and Tools

Every library, model and outside service AcciSense uses, what it does for us, and where in the code it is used. The AI / ML part comes first because that is where most of the work happens; the rest is grouped by component.

Versions are the ones installed on the camera gateway laptop (Python 3.14, CUDA 12.8) on 3 Dec 2026, or the ones pinned in the project files.

## At a glance

| Component | Language | Main libraries |
|---|---|---|
| Accident scanner + training tools (`sjroad_v2/`) | Python | Ultralytics YOLO, PyTorch, OpenCV, NumPy, ByteTrack (via Ultralytics, uses `lap`) |
| Uploader and sync scripts (`sjroad_v2/`) | Python | requests, urllib3, Google API client |
| Camera gateway + Windows relay (`sjroad_v2/gateway/app`) | Rust | eframe (egui), ureq, serde, zip, windows-sys |
| Experimental Rust core (`sjroad_v2/rust_core`) | Rust + Python | PyO3, rust-numpy |
| Alerts Edge Function (`supabase/functions/alerts`) | TypeScript (Deno) | supabase-js, nodemailer, Twilio REST, OSRM |
| Dashboard (`frontend/`) | HTML / CSS / JavaScript | hls.js, Leaflet, Leaflet.GoogleMutant, Lenis |
| Mac relay + voice box (`sjroad_v2/gateway/mac-app`) | Swift | Apple frameworks only (SwiftUI, AVFoundation, CoreAudio, IOBluetooth ...) |
| Gateway phone (`sjroad_v2/sms-gateway-app`) | Kotlin (Android) | Ktor, OkHttp, Room, WorkManager, Koin, Firebase Messaging, libphonenumber |

---

## 1. AI / ML (Python, `sjroad_v2/`)

Install: `pip install -r sjroad_v2/requirements.txt` (after installing PyTorch with CUDA from pytorch.org).

### Libraries

| Library | Version | What it does for AcciSense | Where |
|---|---|---|---|
| **Ultralytics** (`ultralytics`) | 8.4.204 | The YOLO framework. Loads the `.pt` models, runs detection on each frame, runs **ByteTrack** to give every vehicle and person a stable ID across frames (`model.track(..., persist=True, tracker="bytetrack.yaml")`), trains our own models, exports TensorRT / ONNX engines. Everything the AI "sees" goes through it. | `detect_accidents.py` (live scanner), `dataset_tools.py` (build datasets, train), `vehicle_finetune.py`, `vehicle_types.py`, `vtype_experiment.py`, `hard_negatives.py`, `scan_cache.py`, `export_trt.py`, `evaluate.py` |
| **PyTorch** (`torch`) | 2.11.0 + CUDA 12.8 | The deep-learning engine under Ultralytics. We use it directly only to pick the device: CUDA GPU, Apple GPU (MPS) or CPU, and to turn on half precision (FP16) on the GPU (~2x faster, same detections). | `detect_accidents.py` (`load_yolo`), `dataset_tools.py`, `rust_core/multicam.py` |
| **torchvision** | 0.26.0 | Image ops PyTorch / Ultralytics need (NMS, transforms). Not imported by our code. | (dependency) |
| **OpenCV** (`cv2`) | 5.0.0 | Reads video files and RTSP streams frame by frame, draws the boxes and the "ACCIDENT DETECTED" banner, resizes, writes snapshots (JPEG) and clips, blur, night and scene-cut checks (Laplacian sharpness, brightness), crops vehicles for the type classifier and builds the review sheets. | `detect_accidents.py`, `evaluate.py`, `dataset_tools.py`, `vehicle_types.py`, `hard_negatives.py`, `training_sync.py`, `demo_runner.py` |
| **NumPy** (`numpy`) | 2.5.4 | All the crash-engine math: box overlap (IoU), speeds, direction changes, rolling averages of each track, frame differences for "a wreck left standing", image arrays for OpenCV. | `detect_accidents.py`, `evaluate.py`, `dataset_tools.py`, `vehicle_types.py`, `test_scenarios.py` |
| **lap** | 0.5.14 | Linear-assignment solver ByteTrack uses to match new detections to existing tracks. Not imported by our code. | (dependency of Ultralytics tracking) |
| **pyarrow** | 26.0.1 | Reads the Hugging Face crash dataset (`hiennguyen9874/traffic-accident-detection`, a `.parquet` file) and turns it into a YOLO dataset. Only needed when rebuilding that dataset. | `dataset_tools.py parquet` |
| **psutil** | 7.2.2 | Measures CPU and RAM of the scanner and its ffmpeg children for the dashboard's System status page. Optional: without it that report is skipped. | `detect_accidents.py` |
| **ONNX / onnxslim / onnxruntime-gpu** | 1.23.2 / 0.1.99 / 1.32.0 | Used by Ultralytics' export when building a TensorRT engine (`.pt` -> `.onnx` -> `.engine`). Optional, speed only. | `export_trt.py` |
| **TensorRT** | not installed now | Optional faster GPU engine for the vehicle detector. Note: `yolo11s.engine` did not pass the accuracy check, so the live scanner uses the `.pt`. | `export_trt.py` |

### Models (the `.pt` files)

| Model | Base | Trained by | What it does |
|---|---|---|---|
| `yolo11s.pt` | YOLO11 small (COCO) | Ultralytics (stock) | **Vehicle and person detector.** Finds cars, motorcycles, buses, trucks, bicycles and people in every frame; ByteTrack follows them. Default `--weights`. |
| `yolo11s_ph.pt` | `yolo11s.pt` | Us (`vehicle_finetune.py`) | Fine-tuned on this city's traffic (jeepneys, tricycles). Candidate, used only when it scores better. |
| `accm.pt` | YOLO26 medium | Us (`dataset_tools.py`, `accident_ds/holdout_plus.yaml`) | **Crash-scene model.** One class, "accident": draws a box around what a crash looks like from a traffic camera. Runs every 5th frame. Default `--damage-weights`. |
| `accident.pt`, `accm_v2.pt` | YOLO | Us | Earlier / experimental crash-scene models, kept for comparison in `evaluate.py`. |
| `damage.pt` | YOLO | Us | **Damage level** (minor, moderate, severe, totaled). Sets severity from visible damage. Optional (`--damage-weights accm.pt,damage.pt`): it also flags parked cars, so it is not on by default. |
| `vehicle_types.pt` | YOLO11n-cls | Us (`vtype_experiment.py`) | **Vehicle-type classifier.** Names each box the detector found: car, motorcycle, tricycle, jeepney, multicab, van, bus, truck, bicycle, pedicab, not_vehicle. 62.8 % right on unseen test crops. |
| `yolo11n-cls.pt` | YOLO11 nano classifier | Ultralytics (stock) | Starting point for training `vehicle_types.pt`. |
| `yolo26s.pt`, `yolo26m.pt` | YOLO26 | Ultralytics (stock) | Alternative detectors (`--weights yolo26s.pt`) and the base for `accm.pt`. |

### How they work together in the scanner

1. **OpenCV** reads a frame from the camera (RTSP from MediaMTX).
2. **Ultralytics + PyTorch** run `yolo11s.pt` on the GPU; **ByteTrack** links each box to a track ID.
3. The crash engine (**NumPy**, our own code in `detect_accidents.py`) scores each vehicle and each pair: sudden stop, turn, contact, closing speed, a wreck left standing.
4. Every 5th frame `accm.pt` looks for a crash scene; a mark that stays at the spot of a vehicle that was driving confirms it.
5. On an alert, **OpenCV** saves the snapshot and clip; `upload_supabase.py` sends them to Supabase.

Tests: `python test_scenarios.py` (synthetic tracks, no GPU), `python evaluate.py` (real labelled clips).

### Command-line tools (not Python libraries)

| Tool | What it does |
|---|---|
| **ffmpeg** | Listens to the camera's sound for crash bangs (optional), writes the AI-view stream (H.264, NVENC on the GPU when available) to MediaMTX, cuts clips. |
| **MediaMTX** (`mediamtx.exe`) | RTSP / HLS media server on the gateway: takes the camera's RTSP, gives the scanner a local feed and the dashboard LL-HLS. |
| **Tailscale** (Funnel) | Publishes the gateway's HLS over HTTPS without opening router ports; links the camera relays. |
| **yt-dlp** (`yt-dlp.exe`) | Gets the live video URL of a YouTube traffic camera so it can be used like an RTSP camera. |

---

## 2. Uploader and sync scripts (Python, `sjroad_v2/`)

| Library | Version | What it does | Where |
|---|---|---|---|
| **requests** | 2.34.2 | HTTP calls to the Supabase REST API and Storage: incidents, snapshots, clips, demo runs, training answers. | `upload_supabase.py`, `demo_runner.py`, `training_sync.py` |
| **urllib3** | 2.8.0 | The HTTP layer under requests. We patch its TLS setup to offer only the X25519 key share: the larger post-quantum TLS hello of OpenSSL 3.5 was dropped on the gateway's network and uploads timed out. | `upload_supabase.py` |
| **google-api-python-client** + **google-auth-oauthlib** | 2.202.0 / 1.5.0 | Google Drive API: keeps a copy of the test and training clips in the "AcciSense clips" Drive folder. | `drive_sync.py` |

Standard library modules used throughout (no install): `argparse`, `json`, `csv`, `pathlib`, `subprocess` (runs ffmpeg), `threading` / `queue` (sound listener, AI-view writer), `hashlib`, `zipfile`, `urllib`.

---

## 3. Camera gateway and Windows relay (Rust, `sjroad_v2/gateway/app`)

Build: `cargo build --release` (GNU toolchain, needs `dlltool` from MSYS2).

| Crate | What it does |
|---|---|
| **eframe** (egui, `glow` renderer) | The gateway's window: setup steps, cameras table, logs, light / dark theme. Also the Windows relay's window. |
| **ureq** + **native-tls** | HTTP client for the Supabase REST API (camera sync every 10 s, heartbeats, status) using Windows' own TLS. |
| **serde** / **serde_json** | Reads and writes the JSON the API returns and the gateway's state file. |
| **zip** | Unpacks MediaMTX and other downloads. |
| **sha2** | Checks downloaded files against their SHA-256. |
| **getrandom** | Random IDs (gateway ID, stream names). |
| **percent-encoding** | Safe query strings and RTSP addresses. |
| **chrono** | Timestamps in the log. |
| **image** | Loads the PNG window icon. |
| **windows-sys** | Job objects (closing the window stops MediaMTX and every scanner), keep-the-PC-awake while relaying, console and system info. |
| **libc** (Mac / Linux only) | The same process handling on Unix. |

## 4. Experimental Rust core (`sjroad_v2/rust_core`, not used live)

| Crate | What it does |
|---|---|
| **PyO3** | Makes the Rust code importable from Python as `accisense_core`. |
| **numpy** (rust-numpy) | Passes frames and boxes between Rust and NumPy without copying. |
| **indexmap** | Ordered maps for the track table. |

---

## 5. Alerts Edge Function (Deno / TypeScript, `supabase/functions/alerts`)

| Library / service | What it does |
|---|---|
| **@supabase/supabase-js** (`npm:@supabase/supabase-js@2`) | Reads incidents, responders and settings; calls the `claim_dispatch` and `nearest_responders` database functions; writes notification records. |
| **nodemailer** (`npm:nodemailer@6`) | Sends alert emails through Gmail SMTP. |
| **Twilio REST API** (plain `fetch`) | Sends the alert SMS and places the voice calls (`api.twilio.com`). |
| **OSRM** (`router.project-osrm.org`, plain `fetch`) | Road distance and driving time from each camera to each responder, so the nearest responder is nearest by road. |
| **@std/assert** (`jsr:@std/assert@1`) | Assertions in the 19 function tests (`deno test`). |

---

## 6. Dashboard (`frontend/`, no build step)

| Library | Version | What it does |
|---|---|---|
| **hls.js** | 1.7.4 | Plays the cameras' LL-HLS streams (camera and AI view) in browsers without native HLS; low-latency settings keep the delay near 1 s. |
| **Leaflet** | 1.9.4 | The incident map, responder map and the camera "place on the map" picker. |
| **Leaflet.GoogleMutant** | 0.16.0 | Shows Google Maps tiles inside Leaflet when a Google map style is picked (loads the Google Maps JavaScript API only then). |
| **Lenis** | 1.3.29 | Smooth scrolling. |
| **Supabase REST** (plain `fetch`, `src/data/data-adapter.js`) | - | Sign-in, all data, signed links for clips. No Supabase SDK in the browser. |

---

## 7. Mac relay and voice box (Swift, `sjroad_v2/gateway/mac-app`)

Apple frameworks only, nothing to install: **SwiftUI** (window), **AppKit**, **AVFoundation** (`AVSpeechSynthesizer` reads the alert aloud for the voice box), **CoreAudio** (audio routing), **IOBluetooth** (hands-free experiment), **CoreLocation** (the relay's position for the camera map), **Network** (connections).

## 8. Gateway phone (Kotlin, `sjroad_v2/sms-gateway-app`)

Based on the open-source [capcom6/android-sms-gateway](https://github.com/capcom6/android-sms-gateway). Main libraries: **Ktor** (local HTTP server and client), **OkHttp** + **okhttp-sse** (server connection, live events), **Room** (message database), **WorkManager** (background sending), **Koin** (dependency injection), **Firebase Messaging** (push wake-ups), **libphonenumber** (number formatting), **Kotlin coroutines**, AndroidX and Material components.

---

## Where to look first (AI / ML)

| I want to ... | Open |
|---|---|
| Change how a crash is decided | `detect_accidents.py` (thresholds at the top, `Track` and `AccidentEngine` classes) |
| Train or retrain the crash-scene model | `dataset_tools.py` (see its docstring) |
| Teach the detector local vehicles | `vehicle_finetune.py` |
| Train the vehicle-type classifier | `vehicle_types.py`, `vtype_experiment.py` |
| Turn operator answers into training data | `training_sync.py`, `hard_negatives.py` |
| Measure accuracy | `evaluate.py`, `test_scenarios.py` |

See also [AI Integration](AI-Integration) for how the models fit together and [Performance and Stats](Performance-and-Stats) for the numbers.
