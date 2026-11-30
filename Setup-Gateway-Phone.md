# Setup 4: Gateway Phone (SMS and Calls)

An ordinary Android phone with a local SIM sends the alert texts and makes the alert calls, so there are no per-message fees: an unlimited text-and-call promo covers it. The app is **AcciSense Gateway**, a copy of [SMS Gateway for Android](https://github.com/capcom6/android-sms-gateway) (Apache 2.0) with calls, SIM choice, spoken alerts and diagnostics added.

## Install

1. Download [AcciSense-Gateway.apk](https://github.com/accisenseagai/AcciSense/releases/download/sms-gateway-latest/AcciSense-Gateway.apk) on the phone and install it. Allow installs from this source.
2. Open it and allow SMS, Phone ("make and manage phone calls") and notifications.
3. **Settings › This phone › Battery optimization:** turn it **off**, so Android doesn't pause the app.
4. Turn on **Cloud server** on the Home screen. It shows a **username and password**.
5. In the dashboard, go to Settings › Emergency alerts › **Texts through an Android phone**, enter that username and password, then press **Send test text** and **Test call**.

If the `GATEWAY_KEYSTORE_B64` repo secret isn't set, each build has its own signing key, so uninstall the old app before installing a newer APK.

## Settings

The app has a bottom bar: **Home**, **Messages**, **Settings**.

| Settings › | What |
|---|---|
| Texts and calls › SIM card | Which SIM sends: phone default, round robin, random, or always SIM 1, 2 or 3 (listed with carrier and number) |
| Texts and calls › Spoken calls | How the call reads the alert aloud, plus the voice box address and access code (see [Voice Box](Setup-Voice-Box)) |
| Texts and calls › History | Delete sent messages after N days |
| Texts and calls › Processing, Delays, Limits, Working hours | Upstream options: order, random delays, sending limits, quiet hours |
| Connection | Cloud server, local server, device keys |
| Incoming messages | Inbox and webhooks |
| This phone | Battery optimization, language |
| Advanced | Send diagnostics, encryption passphrase, online ping, logs |

## How a call alert works

1. The alerts function sends a message whose text starts with `[call]`.
2. The phone doesn't text it. It **calls** each recipient from the chosen SIM and reads the alert aloud for about 45 s, then hangs up.
3. Android lets no app put sound directly into a phone call, so the voice has to reach the call's microphone. The options are on the [Voice Box](Setup-Voice-Box) page.

## Tips

- Keep the phone charging, on Wi-Fi, and with load or an unlimited promo, for example an unlimited calls-and-texts plan.
- Watch the balance. The business plan budgets a second SIM and Twilio as backups.
