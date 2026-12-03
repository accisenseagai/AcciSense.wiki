# AcciSense

AcciSense watches the road CCTV cameras a city already has, detects vehicle crashes with AI, and alerts people within seconds. Operators get an SMS with the clip and a map link. For severe crashes, the nearest responder also gets an automatic call. Every incident is kept with its clip, severity and response status.

**Every second seen, every life matters.**

## How it fits together

```
camera ──RTSP──> camera gateway (GPU laptop) ──HLS──> Tailscale Funnel ──> dashboard (Vercel)
                   │  MediaMTX + accident scanner (YOLO11s + ByteTrack + crash engine)
                   └──> Supabase (incidents, clips, alerts function) ──> gateway phone ──> SMS / calls
far camera ──> camera relay (Mac or Windows PC) ──RTSP over Tailscale──> camera gateway
gateway phone ──> voice box (Mac) reads the alert into the call
```

| Part | What it does | Runs on |
|---|---|---|
| Accident scanner (`sjroad_v2/detect_accidents.py`) | Tracks vehicles and decides when a crash happened | The GPU laptop next to the cameras |
| Camera gateway (`accisense-gateway.exe`) | Turns RTSP cameras into browser video, runs one scanner per camera and uploads alerts | The same laptop (Windows) |
| Supabase | Database, clip storage, staff accounts, and the `alerts` function (SMS, calls, road distances) | Supabase cloud |
| Dashboard (`frontend/`) | Live cameras, incidents, map, responders, settings, system status | Vercel |
| AcciSense Gateway app | Android phone that sends the alert texts and calls from its own SIM | An Android phone |
| Camera relay | Brings a camera that only a teammate's computer can reach into the system | Mac app or Windows exe |
| Voice box | A Mac reads the alert aloud into the phone's call | The Mac relay app |

## Pages

- [AI Integration](AI-Integration): how the AI sees, judges, alerts and learns (start here for the pitch)
- [Performance and Stats](Performance-and-Stats): accuracy, speed, capacity, latency, and what was tried
- [Progress and Roadmap](Progress-and-Roadmap): accuracy, false alarms, training, speed and latency from the first run to now, with charts and the next steps
- [Libraries and Tools](Libraries-and-Tools): every library, model and service, what each does and where it is used
- Setup:
  1. [Supabase and Dashboard](Setup-Supabase-and-Dashboard)
  2. [Camera Gateway and Scanner](Setup-Camera-Gateway)
  3. [Camera Relays (Mac and Windows)](Setup-Camera-Relays)
  4. [Gateway Phone: SMS and Calls](Setup-Gateway-Phone)
  5. [Voice Box: Spoken Calls](Setup-Voice-Box)
  6. [Diagnostics](Diagnostics)
- [Pricing and Costs](Pricing-and-Costs): the figures needed to price AcciSense as a business
- [Live Deployment Pricing](Live-Deployment-Pricing): running it for real on paid server plans, at 32, 64 and 256 cameras
- [Overall Deployment Cost](Overall-Deployment-Cost): up-front, monthly, 1-year and 3-year totals, against revenue
- [Back-End System](Back‐End-System): the detector-to-database data contract

## Repository

| Folder | Contents |
|---|---|
| `sjroad_v2/` | Scanner, training and evaluation tools, uploader, camera gateway (`gateway/`), Android app (`sms-gateway-app/`), Mac relay app (`gateway/mac-app/`), Rust side build (`rust_core/`) |
| `supabase/` | Database migrations and the `alerts` Edge Function |
| `frontend/` | The dashboard: plain HTML, CSS and JavaScript, no build step |

Builds: the Android APK ([AcciSense-Gateway.apk](https://github.com/accisenseagai/AcciSense/releases/download/sms-gateway-latest/AcciSense-Gateway.apk)) and the Mac relay ([AcciSense-Relay.dmg](https://github.com/accisenseagai/AcciSense/releases/download/mac-relay-latest/AcciSense-Relay.dmg)) are built by GitHub Actions on every change.
