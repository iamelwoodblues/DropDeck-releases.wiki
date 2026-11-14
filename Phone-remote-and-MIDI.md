The side panel's **Control** tab connects two ways to run the show without the mouse: a **phone remote** in your phone's browser over Wi-Fi, and **MIDI** controllers over USB or Bluetooth.

## Phone remote

The remote is a web page DropDeck serves to phones on the same Wi-Fi. It is off until you switch it on, and it needs no app.

1. In **Control › Phone remote**, switch **Phone remote on**.
2. Scan the QR code with your phone's camera. The link carries an 8-letter **pairing code**, so the phone is paired at once.
3. Or open the address shown on the phone and type the code.
4. If macOS asks whether DropDeck can accept incoming connections, click **Allow**.

The tab shows how many phones are connected. **New code** makes a fresh pairing code; phones paired with the old one have to scan again. With no network, it asks you to connect the Mac to Wi-Fi. The remote works in portrait only, so nothing gets pressed by accident.

**What the phone can do**

| Phone tab | Controls |
| --- | --- |
| LIVE | The live preset with its tags, what's Next, **Take**, **Cut**, **Hold**, **Blackout**, **Tap**, **Beat 1**, **Master**, **Auto** on and off, and the audio level. Start output when it's off |
| SET | The preset browser: All, Faves, Cue list or Recent, in name order or shuffled (Shuffle again), with Preset Filters. Tap to cue, tap three times to take, hold for info and tags. If Auto plays from another list, it offers *Play this set* |
| FX | The eight FX buttons, with their set-up (effect, mode, amount) behind *Edit button*, and All off |
| PADS | The pads: tap one to fire it |
| STATS | Frame rate, frame time, stutters, CPU, heat, render size, audio to output delay, audio input, running time and what's connected |

Tap the **BPM** at the top for *Tempo & audio*: Tap, ½×, 2×, Beat 1, ⟳ Re-detect, Nudge ±10 ms, Detect BPM with manual ±1 and ±0.1 steps, and the Mac's audio **Gain**. The phone can also skip the live preset in Auto and stop the output, each after asking.

On the phone, the waiting preset is called **Next** (Preview on the Mac), and Favourites are **Faves**.

## MIDI

DropDeck listens to every MIDI controller connected over USB or Bluetooth; one appears in a few seconds. You map controls to actions with **MIDI learn**.

- **Use MIDI controllers** turns MIDI on or off.
- **Soft takeover**: a fader takes over only once it reaches the current value, so nothing jumps.
- **Controllers** lists what's connected, with the last message received.

**Mapping a control**

1. In **Mappings**, click **Learn** beside an action.
2. Touch a control: press a button or pad for an action, or move a knob or fader for a slider.
3. It's mapped (MIDI: TAKE → your controller). Click × to remove one, or **Clear all mappings**.

Shortcut: right-click TAKE, CUT, HOLD or FAVOURITE on the console and choose **Learn MIDI shortcut…**. Its mapped control then shows on the button.

**What can be mapped**

| Group | Actions |
| --- | --- |
| Transport | TAKE, CUT, T-bar, Cancel take, Hold what's live, Cue next, Cue previous, Cue random, Auto: cue another, Manual / Auto, Next transition, Previous transition, Transition length |
| Output | Master, Blackout, Blackout fade, Freeze, Render scale, Stop / start output |
| Tempo | Tap tempo, Beat 1, Halve tempo, Double tempo, Re-detect |
| Display | Speed, Brightness, Contrast, Saturation, Hue shift, Hue cycle, Zoom, Beat pulse, Downbeat flash, Next mirror, Audio reaction, Input gain |
| Library | Favourite what's live, Skip what's live in Auto, Quick tag 1 to 4, Saved look 1 to 4 |
| Pads | Pad 1 to Pad 8 |
| FX | FX button 1 to 8, All FX off |
| Overlays | All overlays, and Overlay 1 to 4 on and off and their opacity |

The status bar's MIDI light flashes when messages arrive; its tip names the last one.
