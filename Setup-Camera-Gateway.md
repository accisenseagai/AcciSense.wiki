# Setup 2: Camera Gateway and Scanner

The camera gateway runs on the Windows PC with the GPU, next to the cameras. It:

- turns each camera's RTSP address into browser video;
- runs the accident scanner on every camera;
- uploads each alert with its photo and clips;
- reports the PC's CPU, RAM, GPU and VRAM to the dashboard's System status page.

```
camera --RTSP--> MediaMTX (laptop) --HLS--> Tailscale Funnel (HTTPS) --> dashboard
                    +--RTSP 127.0.0.1--> detect_accidents.py --> upload_supabase.py --> dashboard alerts
```

## Requirements

- Windows 10 or 11 PC with an NVIDIA GPU. The development laptop has an RTX 3050 with 4 GB; an RTX 4060 laptop is the planned edge node.
- 16 GB RAM. The scanner uses about 2.1 GB plus about 1 GB of GPU memory per camera.
- Python environment in `sjroad_v2\venv`: `python -m venv venv`, then `venv\Scripts\pip install -r requirements.txt`.
- Model files in `sjroad_v2\`: `yolo11s.pt`, `accm.pt`, `damage.pt`.
- `sjroad_v2\supabase.env` with the Supabase URL and secret key. Copy it from `supabase.env.example`; it is git-ignored. Paste the key yourself and never commit it.

## Run

Double-click `sjroad_v2\gateway\accisense-gateway.exe`. The window does each step in order:

1. **Supabase:** asks for the URL and key if `supabase.env` is missing.
2. **MediaMTX:** downloads v1.21.4 once and checks its SHA-256.
3. **Tailscale:** installs it if missing, then shows the sign-in and Funnel links to click.
4. **Dashboard address:** saves the public `https://<pc>.<tailnet>.ts.net` address in the dashboard, then checks it once a minute.
5. **Every 10 seconds:**
   - syncs cameras from the dashboard;
   - starts a scanner on each streaming camera;
   - uploads alerts;
   - reports PC usage.

The first time, Windows SmartScreen warns, because the exe isn't signed: choose More info › Run anyway.

Closing the window stops MediaMTX and every scanner. Scanner output goes to `sjroad_v2\incidents_live\<camera>\`, with the log in `detector.log`.

## Add a camera

1. In the dashboard, go to Footage › the camera's settings icon, or **Set up camera**.
2. Type the camera's RTSP address, for example `rtsp://admin:password@192.168.1.64:554/Streaming/Channels/101`. A password can be typed as it is.
3. Place it on the map: click the map, use **Use my location**, or paste a relay address that includes `?loc=lat,lng`.
4. Within about 10 s the camera shows as **live**. If it doesn't, `gateway\mediamtx.log` says why, for example `i/o timeout` when this PC can't reach the camera.

RTSP addresses contain camera passwords, so only admins can read them. Only HLS video (port 8888) goes through Funnel. The MediaMTX API and the scanner's feed stay on 127.0.0.1.

## Options

| Option | How |
|---|---|
| Turn one camera's scanner off (low GPU memory) | Uncheck **Scan** in the gateway window |
| Rust scanner (one process for all cameras) | Put `rust` in `sjroad_v2\gateway\scanner.txt`. Experimental; see [Performance](Performance-and-Stats) |
| One sync pass, no window | `accisense-gateway.exe --once` |
| Keep a different public address (e.g. Cloudflare Tunnel) | `accisense-gateway.exe --no-tailscale` |

## Run the scanner by hand (testing)

```powershell
cd sjroad_v2
venv\Scripts\python detect_accidents.py test_videos\test_video_1.mp4          # with a window
venv\Scripts\python evaluate.py                                               # accuracy on labels.csv
venv\Scripts\python evaluate.py --labels labels_normal.csv                    # false alarms on normal traffic
venv\Scripts\python rust_core\pipeline.py A=test_videos\test_video_1.mp4 --show --no-clips --no-sound --every-frame   # Rust build, AI view window
```

## Build the gateway

The source is in `sjroad_v2\gateway\app` (Rust, GNU toolchain; needs `dlltool` from MSYS2 on PATH):

```powershell
rustup default stable-x86_64-pc-windows-gnu
cd sjroad_v2\gateway\app
cargo test --release
cargo build --release
copy target\release\accisense-gateway.exe ..\
```

Stop the running gateway before replacing the exe. Keep old copies in `gateway\backup\` so the right one is easy to find.
