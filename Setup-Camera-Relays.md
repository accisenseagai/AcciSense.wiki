# Setup 3: Camera Relays (Mac and Windows)

For a camera that only a teammate's computer can reach, for example on another building's network. The relay pulls the camera and offers it to the gateway laptop over Tailscale only: not on the internet, and not on the local network.

```
far camera --RTSP--> relay (Mac or Windows) --RTSP over Tailscale--> camera gateway laptop
```

## Before you start

1. In the Tailscale admin page, invite the teammate's email: Users › Invite.
2. Send them the app:
   - **Mac:** [AcciSense-Relay.dmg](https://github.com/accisenseagai/AcciSense/releases/download/mac-relay-latest/AcciSense-Relay.dmg)
   - **Windows:** `AcciSense-Relay-Windows.zip`, from the dashboard: Settings › Integrations › Camera gateway

## Mac

1. Drag **AcciSense Relay** to Applications and open it. The first time: System Settings › Privacy & Security › **Open Anyway**, because the app isn't signed by Apple.
2. **Step 1:** install Tailscale with the button in the app.
3. **Step 2:** accept the Tailscale invite email, then sign in from the Tailscale menu-bar icon. If step 2 doesn't turn green, click **Refresh**. The app also counts Tailscale as connected when the Mac has a Tailscale address.
4. **Step 3:** type the camera's RTSP address and press **Start relay**. Allow "mediamtx" to accept incoming connections, and allow **Local Network** access if macOS asks.
5. When the camera connects, the address to send is copied for you, for example `rtsp://100.x.x.x:8554/camera-1a2b3c4d?loc=13.75650,121.05830`. The `?loc=` part is the camera's location, so the dashboard can place it on the map.
6. The admin pastes it as the camera's RTSP address in the dashboard.

**Keep it running:** leave the app open and the Mac on. The Mac stays awake while the relay runs, but closing the lid may still put it to sleep. Settings are in `~/Library/Application Support/AcciSense Relay`.

**If it fails:** open **Log** at the bottom of the window. Errors show in red. **Copy log** and **Send report** help the team.

- *"macOS is blocking this app from the local network":* turn on System Settings › Privacy & Security › Local Network › AcciSense Relay, then Stop and Start relay.
- *Port 8554 in use:* the old `.command` script or a second copy of the app is still running.

## Windows

1. Unzip and run **AcciSense Relay.exe**. If SmartScreen warns: More info › Run anyway.
2. Follow the same three steps: install Tailscale, sign in, type the camera's RTSP address, then **Start relay**.
3. Allow "mediamtx" through Windows Firewall, on private networks.
4. Send the address the window shows. Settings are in `%LOCALAPPDATA%\AcciSense Relay`.

## How the builds are made

The Mac app (`sjroad_v2/gateway/mac-app`, SwiftUI) can't be built on Windows. GitHub Actions builds, self-tests, launches and packs it into the DMG on every change, and publishes it as the release `mac-relay-latest`. A failed build publishes its log as `mac-relay-ci-log`. The Windows relay is built with the gateway: `cargo build --release`, then `gateway\make_zips.py`.
