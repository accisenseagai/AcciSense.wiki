# Setup 6: Diagnostics

The gateway phone app and the Mac relay app send what they do to the Supabase table `public.debug_events`. That way, problems can be checked without the device in hand.

- **Apps can only add rows.** They use the public key. Only signed-in staff can read the table.
- **Never sent:** passwords, access codes, camera addresses, or full phone numbers (only the last 3 digits).
- **To turn it off:**
  - phone: Settings › Advanced › **Send diagnostics**;
  - Mac: the **Send diagnostics** switch under Log.

## What is recorded

| Source | Events |
|---|---|
| Phone | `call_placed`, `call_audio` (the audio route when the voice starts: mode, speakerphone, mute, volumes, every input and output device, `wired_headset_mic`), `voicebox_request` (address, OK or why not, ms), `voicebox_fallback`, `voicebox_test`, `call_ended`, `call_error`, `report` |
| Mac | `voicebox_listener`, `voicebox_request` (result code), `voicebox_speak` (sound output device and volume), `tailscale`, `relay_start`, `relay_connected`, `relay_waiting` (reason), `relay_stopped`, `hf_*` (Bluetooth hands-free steps), `report` (state plus the last 80 log lines) |

## Send a report

- **Phone:** Settings › Advanced › **Send diagnostics report now**.
- **Mac:** Log › **Send report**.

## Read it

In the Supabase SQL editor:

```sql
select at at time zone 'Asia/Manila' as at, source, device, kind, detail
from public.debug_events
order by at desc
limit 50;
```

## Reading a voice box problem

| You see | It means |
|---|---|
| Phone `voicebox_request` `ok: false` | The phone can't reach the Mac: wrong address, different Wi-Fi, or wrong code |
| Mac `voicebox_speak` with `output_device: External Headphones`, but silence in the call | The cable path: check the microphone socket and the attenuator |
| Phone `call_audio` `wired_headset_mic: false` with a cable plugged in | The phone sees no microphone on the cable |
| Phone `call_audio` `call_device: earpiece` and Mac on its speakers | Way A: the phone's own microphone picks up the Mac |
