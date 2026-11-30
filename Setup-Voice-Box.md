# Setup 5: Voice Box (Spoken Calls)

Phones filter their own speaker out of a call (echo cancellation), so a phone reading the alert to itself is not heard by the person called. The **voice box** fixes this. The gateway phone sends the alert text over Wi-Fi to the Mac relay app, and the Mac reads it aloud into the call.

Three ways to get the Mac's voice into the call:

| Way | Sound quality | Hardware | Status |
|---|---|---|---|
| **A. Mac speakers next to the phone** | Voice plus some room noise | None | Works (tested) |
| **B. Cable with a line-to-microphone attenuator** | Voice only | TRRS splitter + attenuator | Recommended for real use |
| **C. Bluetooth hands-free** | Voice only | None | Did not connect in testing (macOS 27 + OPPO Reno8 Z 5G) |

## Common setup (all three)

**On the Mac (AcciSense Relay app):**

1. Turn on **Voice box for spoken calls**. It shows the **address** (use the **Wi-Fi** one, for example `http://192.168.1.20:8766`) and the **access code**.
2. Keep the app open and the Mac awake.

**On the gateway phone (AcciSense Gateway app):**

1. Go to Settings › Texts and calls › Spoken calls.
2. Set **How calls play the spoken alert** to **Audio cable from a computer (voice box)**. Despite the name, this mode means "the Mac speaks", for all three ways.
3. Enter the **voice box address** and **access code**.
4. Tap **Test voice box**. The Mac should read a sentence, and the phone says whether it worked or why not.
5. The phone and the Mac must be on the **same Wi-Fi**.

## A. Speakers (no hardware)

1. **Unplug** any cable from the Mac's headphone jack and from the phone.
2. On the Mac, set System Settings › Sound › Output to **MacBook speakers**, at about 60–70%.
3. Put the phone's **bottom microphone** right next to the Mac's speaker, with the phone's speakerphone **off**.
4. To reduce room noise: use a quiet spot, or cover the phone and the speaker together.

## B. Cable (voice only)

```
Mac headphone jack -> line-to-mic attenuator (-25 to -40 dB) -> splitter MICROPHONE socket -> TRRS headset splitter -> phone (or USB-C adapter with mic support)
```

- The Mac cable must go into the splitter's **microphone** socket. The headphone socket gives silence.
- **The attenuator is required.** Without it, the phone doesn't recognise a microphone (it treats the plug as headphones only), or it reads the loud signal as headset button presses: volume jumps, Gemini or Alexa opening, Spotify starting, or the call hanging up.
- Plug the Mac side in first, then the splitter into the phone: the phone checks for a microphone at the moment of plugging in.
- A USB-C to 3.5 mm adapter must support a microphone. On OPPO (ColorOS) phones, turn on Settings › Additional settings › **OTG connection**.
- Check with **Send diagnostics report now**: the phone's call audio must show `wired_headset` with `wired_headset_mic: true`.

## C. Bluetooth hands-free (experimental)

The Mac becomes the phone's Bluetooth headset, using Apple's `IOBluetoothHandsFreeDevice`. During a call, the Mac switches its sound output to the call's Bluetooth link and reads the alert into it. The text still comes over Wi-Fi.

1. Pair the phone with the Mac (System Settings › Bluetooth).
2. In the relay app's **Voice box over Bluetooth** card, pick the phone, then turn it on. It should say "Connected as the phone's headset".
3. Unplug any cable from the phone, then make a test call.

Some Mac and phone combinations connect but never open the call's audio link. The diagnostics show which step stopped. If it doesn't work, use A or B.

**Tested 30 Nov 2026 (macOS 27 MacBook + OPPO Reno8 Z 5G): it did not connect.**

- The phone offers the hands-free service ("Handsfree Gateway"), and the basic Bluetooth link opened.
- But macOS never reported the hands-free connection as done or failed in more than 20 attempts. Later attempts timed out opening the link.
- The open-source projects that make this work bypass macOS's Bluetooth stack with private interfaces, which isn't viable for AcciSense.
- Turn the switch off, because it retries every minute.

## Why not other ways

- **Phone reads it itself:** removed by echo cancellation (tested in alarm, media and speakerphone modes).
- **USB-C cable between the Mac and the phone:** carries data and power, not call audio.
- **Bluetooth adapters with an AUX input:** they use their own built-in microphone for calls.
- **Twilio:** plays speech inside the call with no hardware. The alerts function supports it, but it needs a paid account and number.
