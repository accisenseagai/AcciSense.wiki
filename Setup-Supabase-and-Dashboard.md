# Setup 1: Supabase and Dashboard

## Supabase (database, storage, alerts function)

1. Create a Supabase project.
2. Apply the migrations in `supabase/migrations/` in order: `supabase db push`, or paste each file into the SQL editor.
   - The emergency-alerts trigger (`20261127153633_emergency_alerts.sql`) names the project's URL. Change it to your project's.
3. Deploy the alerts function: `supabase functions deploy alerts --no-verify-jwt`. The function checks every request itself.
4. **Authentication › Sign In / Providers:** turn **off** public sign-ups. Staff accounts are made only from the dashboard.
5. Create the first admin with the `alerts` function's `bootstrap-admin` action. It needs the database trigger secret and refuses once an admin exists.
6. Optional email for staff invites: Edge Functions › Secrets › `GMAIL_USER` and `GMAIL_APP_PASSWORD` (a Google app password), or a Brevo key in Settings › Integrations.

Storage buckets `snapshots`, `clips` and `demo` are private. The dashboard shows files through signed links, and an SMS carries a 7-day link to the clip.

## Dashboard (Vercel)

1. Import the repo in Vercel: root directory `frontend`, framework preset **Other**, no build command.
2. `frontend/src/data/supabase-config.js` holds the Supabase URL and the **publishable** key. Both are meant to be public. **Never put a secret or service-role key there.**
3. Every push to `main` deploys automatically.

## Staff accounts

| Role | Can |
|---|---|
| Viewer | See incidents, the map, clips and responders |
| Operator | Also call responders, mark incidents checked, edit responders |
| Admin | Also manage staff, cameras, alert settings and integrations |

- **Add staff:** Settings › Users › name, email and role › "Create and email invite". The person sets their own password from a one-time link.
- **Remove access:** switch the person off. It takes effect at once, and their history stays.

## Dashboard tour

| Page | What it shows |
|---|---|
| Dashboard | Incident totals, live camera feeds, detection and relay activity chart, recent detector notes |
| Footage | Live video per camera (normal or AI view), recordings, camera setup (RTSP address, map position) |
| Maps | Incidents and cameras on the map, responders, road distance to the nearest one. OpenStreetMap, or Google styles with a key |
| Incident logs | Every incident with severity, status, clip, filters and a printable report |
| System status | CPU, RAM, GPU and VRAM of the camera gateway PC, updated every 10 s |
| Settings | Emergency alerts, notifications, users, integrations, appearance, hackathon demo |

**Appearance:** light, dark or system theme. **New interface** switches to the San Francisco font (Inter on Windows and Android), redesigned dropdowns, and a clearer activity chart; turn it off to go back.

**Hackathon demo** (Settings › Hackathon, admins only): upload a video. A temporary camera is set up, the AI scans the video with notifications in test mode, and then it switches itself off. The incidents it found stay in the logs.

## Emergency alerts

Settings › Emergency alerts:

- **Live / Test mode.** Test mode sends every text and call to the test numbers only. Keep it on until everything is checked.
- **Who gets what:** minor and moderate crashes get an SMS with operator buttons. Severe and critical crashes also get an automatic call to the nearest responder.
- Texts go through the **gateway phone** (see [Gateway Phone](Setup-Gateway-Phone)), or through Twilio if it is set up.
- Responders: imported from OpenStreetMap (hospitals, police, fire, ambulance) or added by hand. Each needs a hotline or SMS number to be called or texted.
