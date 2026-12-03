The side panel's **Control** tab connects two ways to run the show without the mouse: a **phone remote** in your phone's browser over Wi-Fi, and **MIDI** controllers over USB or Bluetooth.

## Phone remote

The remote is a web page DropDeck serves to phones on the same Wi-Fi. It is off until you switch it on, and it needs no app.

1. In **Control › Phone remote**, switch **On**.
2. Scan the QR code with your phone's camera. The link carries the 8-character **pairing code** (letters and numbers, shown as XXXX-XXXX), so the phone is paired at once.
3. Or open the address shown on the phone and type the code.
4. If macOS asks whether DropDeck can accept incoming connections, click **Allow**.

The tab shows how many phones are connected. **Reset code** makes a fresh pairing code; phones paired with the old one have to scan again. With no network, it asks you to connect the Mac to Wi-Fi. The remote works in portrait only, so nothing gets pressed by accident.

Only a phone on one of the Mac's own networks gets an answer, never one reaching it through a VPN or from the internet. After five different wrong codes a phone is turned away for half a minute, and says *Too many wrong codes: wait a moment.*; if the code it has is right, it connects by itself afterwards. What passes between the phone and the Mac isn't encrypted, so on Wi-Fi you share with strangers, make a **Reset code** before the show and switch the remote off when you don't need it.

| Live | Set | FX |
| --- | --- | --- |
| <img src="images/phone-live.jpg" width="230" alt="The phone's Live tab"> | <img src="images/phone-set.jpg" width="230" alt="The phone's Set tab"> | <img src="images/phone-fx.jpg" width="230" alt="The phone's FX tab"> |
| **Pads** | **Lights** | **Stats** |
| <img src="images/phone-pads.jpg" width="230" alt="The phone's Pads tab"> | <img src="images/phone-lights.jpg" width="230" alt="The phone's Lights tab"> | <img src="images/phone-stats.jpg" width="230" alt="The phone's Stats tab"> |

**What the phone can do**

| Phone tab | Controls |
| --- | --- |
| Live | The live picture and its name, with the marks the Mac's PROGRAM caption shows under it (its colours, movement, beat and any warnings, as icons without words; tap them for the preset's card with everything), and beside the name buttons to stop the output, skip the preset in Auto and favourite it. Under that the **Audio** level (tap the row for *Tempo & audio*) and **Master**, what's **Next** with a button to cue another, and **Manual \| Auto** with Auto's countdown to its next take, its number shown large. The buttons stand together at the bottom: **Take** and **Cut**, **Breakdown** and **Drop** (filling and glowing as they do on the Mac, Drop counting its bars down), **Hold**, **Fade**, **TAP** and **Beat 1** in a row of four, and the eight **Light FX** buttons (the Lights tab's own, for quick reach; only with a rig). The big buttons grow with a taller phone, and any room beyond that opens above them; on a short phone the picture takes it. **Start output** when it's off |
| Set | The preset browser: All, Faves, Cue list or Recent, with your saved looks as chips above **Preset Filters**, in name order or shuffled (Shuffle again). Tap to cue, tap three times to take, hold for info and tags. If Auto plays from another list, it offers *Play this set* |
| FX | The set-up sits above the buttons, always shown: **Edit** is a row of 1 to 8 that picks the button to set up (pressing a button picks it too), then its effect, amount and mode. Under it the eight FX buttons, and **Stop all** |
| Pads | The pads: tap one to fire it |
| Lights | What the tubes are doing and the box's state, with **Stop lights** / **Start lights** (stopping asks first); the tubes as they are now; **Lights off**, **Fade lights** and **Background state**; **Follows** (Picture or Colours); **Brightness**, **Saturation**, **Darks** and **Smoothing**; the sixteen **Light FX** buttons, eight at a time (**1–8** or **9–16**, beside **Stop all**), four across as in the Mac's side panel, which tap and hold as they do on the Mac and glow in the colour they send. Set the buttons up on the Mac. With no rig it says how to set one up |
| Stats | Frame rate, frame time, stutters, CPU, heat, render size, audio to output delay, audio input, running time and what's connected, with the Mac's warnings listed under them; the tab gets an amber mark while there are any |

Tap the **BPM** at the top, or the Audio row on the Live tab, for *Tempo & audio*: **TAP**, ½×, 2×, Beat 1, ⟳ Re-detect, Nudge ±10 ms, Detect BPM with manual ±1 and ±0.1 steps, and the Mac's audio **Gain**. Skipping the live preset and stopping the output ask first.

<img src="images/phone-tempo.jpg" width="230" alt="Tempo & audio on the phone">

Every button, choice and slider on the phone is the Mac's, with the same look, words, glow and motion (a new tab or Light FX page slides in from its side, as on the Mac); only where things sit differs, to fit a phone. On the phone, the waiting preset is called **Next** (Preview on the Mac), and Favourites are **Faves**.

## MIDI

DropDeck listens to every MIDI controller connected over USB or Bluetooth; one appears in a few seconds, plugged in before DropDeck starts or while it runs. You map controls to actions with **MIDI learn**.

- **Enabled** turns MIDI on or off (on at first).
- **Soft takeover**: a fader takes over only once it reaches the current value, so nothing jumps (on at first).
- **X-Touch Mini** runs a Behringer X-Touch Mini with DropDeck's own layout, no mapping needed (off at first; see [X-Touch Mini](#x-touch-mini)).
- **Controllers** lists what's connected. A controller's dot lights while messages arrive, and its name's tooltip gives the last one.

**Mapping a control**

1. In **Mappings**, which fold open group by group (Transport and Output are open at first), click **Learn** beside an action. A notice says *Learning "TAKE": press a button or pad*, with **Cancel**.
2. Touch a control: press a button or pad for an action, or move a knob or fader for a slider.
3. It's mapped (MIDI: TAKE → your controller), and the row shows its control (*Note 36 · ch 1*) with a mark that lights when it arrives. Click × to remove one, or **Clear all**.

Shortcut: right-click HOLD or FAVOURITE and choose **Learn MIDI shortcut…**, then press a control (the button pulses while it waits). The button lights up when its control is pressed, and the same menu then has **Unmap**. The Light FX buttons learn theirs on their own page in the Lights window.

**What can be mapped**

| Group | Actions |
| --- | --- |
| Transport | TAKE, CUT, BREAKDOWN, DROP, T-bar, Cancel take, Hold live, Cue next, Cue previous, Cue random, Cue another, Manual / Auto, Next transition, Previous transition, Transition length |
| Output | Master, Blackout, Blackout fade, Freeze, Render scale, Toggle output |
| Tempo | Tap tempo, Beat 1, Halve tempo, Double tempo, Re-detect |
| Display | Speed, Brightness, Contrast, Saturation, Hue shift, Hue cycle, Zoom, Beat pulse, Downbeat flash, Next mirror, Audio reaction, Input gain |
| Library | Favourite live, Skip live, Quick tag 1 to 4, Saved look 1 to 4 |
| Lights | Toggle lights, Fade lights, Background state, Lights off, the tuning knobs (Brightness, Saturation, Darks, Floor, Smoothing, Delay, Red, Green, Blue, Width, Flash limit, Block size, Colour threshold), Light FX 1 to 16, and Light FX 1 to 16 level |
| Pads | Pad 1 to Pad 8 |
| FX | FX button 1 to 8, Stop all |
| Overlays | All overlays, Overlay 1 to 4, and Overlay 1 to 4 opacity |

The status bar's MIDI light flashes when messages arrive; its tip names the last one. While the X-Touch Mini preset drives an X-Touch, the X-Touch's page letter (A, B or C) takes the light's place, rolling as the page changes, and brightens the same way.

## X-Touch Mini

Tick **X-Touch Mini** in Control › MIDI and a Behringer X-Touch Mini needs no mapping. DropDeck switches it into MC mode (its MC MODE light comes on, and it keeps that mode until it is switched back) and runs it on three **pages** of its own: A for the visuals, B for Light FX 1 to 8 and C for Light FX 9 to 16. Each knob sits over a column of two buttons. The bottom row is the show's transport on every page.

| | Page A: visuals | Page B: Light FX 1 to 8 | Page C: Light FX 9 to 16 |
| --- | --- | --- | --- |
| Knobs 1 to 8 | Speed, Brightness, Contrast, Saturation, Hue shift, Zoom, Beat pulse, Audio reaction | The Level of Light FX 1 to 8, each over its button | The Level of Light FX 9 to 16, each over its button |
| Top row | FX buttons 1 to 8 | Light FX 1 to 8 | Light FX 9 to 16 |
| Bottom row | TAKE, BREAKDOWN, DROP, Cue next, Cue previous, CUT, Favourite live, FADE | the same | the same |
| Fader | Master | The lights' Brightness | The lights' Brightness |

- **Pages.** Its **A** button (▲) goes up a page and **B** (▼) down one, stopping at A and at C. As a page comes on, its own column lights on its own for a moment, ring and both buttons: the first column for A, the second for B, the third for C. After that, A and B show the page: A lit on page A, both on page B, B on page C. The X-Touch's row in Controllers says it too (*Page B*), and so does the status bar, where the X-Touch's page letter takes the MIDI light's place while the preset drives it.
- **Knobs** turn endlessly, so they never jump: a step moves the value 1/48 of its range (two turns from one end to the other), and a fast turn moves it further. Push a knob to put its value back to the default. Its ring shows the value, lit from the left.
- **Buttons** play as they do on the Mac (an FX or Light FX button plays by its Mode). Each one lights while what it does is on: an FX or Light FX while it plays (a Light FX waiting for its beat blinks), BREAKDOWN or DROP while it plays, Favourite live while the live preset is a favourite, and FADE while the output is faded to black. TAKE blinks while Preview has a preset to take and lights while it mixes. The cue buttons and CUT light while held. Letting go of a button ends what it began, even after a page change.
- **The fader** has no motor, so it can't follow the value. With Soft takeover on (as at first) it does nothing until it reaches the value it controls, and after a page change it picks up the new one the same way.
- **Party lights.** Left alone for 15 seconds, the X-Touch plays to the music: each ring shows a band of the analyser, lowest on the left, and the buttons dance one of the Light FX's effects (Chase, Rise, Sweep, Ripple, Pulse, Bounce, Rain, Build, Scatter, Sparkle, Twinkle or Bass pulse), a new one picked at random every 16 beats. The first touch only wakes it (a button pressed, a knob turned or the fader moved does nothing that time), and its lights show what is on again; left alone again, it goes back to its party lights. Untick **Party lights** under X-Touch Mini to keep it still, or set how long it waits with **Wait** (5 to 120 seconds).
- While the preset is on, the X-Touch is the preset's, and MIDI learn passes it by. Untick **X-Touch Mini** and DropDeck puts its lights out and switches it back to standard mode, where your own mappings work again. Quitting DropDeck puts its lights out and leaves it in MC mode.
