DropDeck takes MIDI controllers over USB or Bluetooth: map their controls with MIDI learn, or run a Behringer X-Touch Mini on DropDeck's three pages with no mapping. Both are in the side panel's **Control** tab, under **MIDI**.

## MIDI settings

| Setting | What it does |
| --- | --- |
| Enabled | Listens to every MIDI controller. Default on. |
| Soft takeover | A fader takes over only once it reaches the value, so nothing jumps. Default on. |
| X-Touch Mini | Runs an X-Touch Mini on DropDeck's three pages; see [X-Touch Mini pages](#x-touch-mini-pages). Default off. |

**Controllers** lists what is connected; a controller appears a few seconds after it is plugged in. Its dot, and the status bar's MIDI light, flash as messages arrive, and its tooltip gives the last one.

A controller whose cable drops out, even for a moment, is connected again by itself, and an X-Touch Mini gets its lights back within a few seconds. A button held on it at the time is let go.

## Mapping a control

1. In **Mappings**, open a group and click **Learn** beside an action. A notice says what is being learnt, with **Cancel**.
2. Press a button or pad for an action, or move a knob or fader for a setting. A fader that sends pitch bend, as the motor faders of many desks do, is one too.
3. The row shows the control (*Note 36 · ch 1*), with a mark that lights when it arrives. × removes it; **Clear all** removes every mapping.

Right-click HOLD or FAVOURITE for **Learn MIDI shortcut…**, then press a control; the menu then has **Unmap**. Light FX buttons learn theirs on the Lights window's Light FX page.

A fader mapped to the **T-bar** moves nothing until it reaches the end the T-bar rests at, which changes with every take. From there it mixes. During a take it picks up the mix where the two meet.

**Stop output** switches the output off and on. While something is live it takes two presses within 4 seconds, so a knock can't stop the show.

Learn waits 10 seconds for a control, and ends sooner if its row goes out of sight: another side tab, or the Light FX form closed. While it waits, a control that can't be mapped to it works as usual, such as a button while a setting learns.

An endless knob set to *relative* sends steps, not where it is, so it can't be mapped: a message says so, and Learn waits on. Set the knob to *absolute* in the controller's own settings. A 14-bit control is read in the 128 steps of its coarse half; pitch bend is read in full.

## What can be mapped

| Group | Actions |
| --- | --- |
| Transport | TAKE, CUT, BREAKDOWN, DROP, T-bar, Cancel take, Hold live, Cue next, Cue previous, Cue random, Cue another, Manual / Auto, Next transition, Previous transition, Transition length |
| Output | Master, Blackout, Blackout fade, Freeze, Render scale, Stop output |
| Tempo | Tap tempo, Beat 1, Halve tempo, Double tempo, Re-detect |
| Display | Speed, Brightness, Contrast, Saturation, Hue shift, Hue cycle, Zoom, Beat pulse, Downbeat flash, Next mirror, Audio reaction, Input gain |
| Library | Favourite live, Skip live, Quick tag 1 to 4, each saved look |
| Lights | Stop lights, Fade lights, Background state, Lights off, Strobes off, Accent; Brightness, Strobe master, Saturation, Darks, Floor, Smoothing, Delay, Width, Flash limit; Light FX 1 to 16 and their levels |
| Pads | Pad 1 to 8 |
| FX | FX button 1 to 8, Stop all |
| Overlays | All overlays; each layer and its opacity |

A layer or a saved look keeps its mapping when its list changes, and takes it along when it is deleted. A quick tag's mapping belongs to its field, whichever word is in it.

## X-Touch Mini pages

Ticking **X-Touch Mini** switches the X-Touch to MC mode, in which the computer, not the X-Touch, lights its buttons and knob rings; its MC MODE light comes on. DropDeck then runs it on three pages:

| | Page A: visuals | Page B: Light FX 1 to 8 | Page C: Light FX 9 to 16 |
| --- | --- | --- | --- |
| Knobs | Speed, Brightness, Contrast, Saturation, Hue shift, Zoom, Beat pulse, Audio reaction | Each Light FX's level | Each Light FX's level |
| Top row | FX buttons 1 to 8 | Light FX 1 to 8 | Light FX 9 to 16 |
| Bottom row | TAKE, BREAKDOWN, DROP, Cue next, Cue previous, CUT, Favourite live, Blackout | The same | The same |
| Fader | Master | The lights' Brightness | Strobe master |

While DropDeck's pages drive the X-Touch, MIDI learn passes it by. Untick X-Touch Mini and DropDeck puts its lights out and returns it to standard mode, where your own mappings work. Quitting puts its lights out and leaves it in MC mode.

### Pages

The **A** button (▲) goes up a page and **B** (▼) down. A lit alone means page A, both page B, B alone page C; the X-Touch's row in Controllers and the status bar, in place of the MIDI light, show the letter.

### Knobs, buttons and the fader

- **Knobs** turn endlessly, so they never jump; two turns go end to end. Push a knob to reset it. Its ring shows the value.
- **Buttons** play as on the Mac, by their Mode, and light while what they do is on. TAKE blinks while Preview is ready. Letting go ends what a press began, even after a page change.
- **The fader** can't move by itself. With Soft takeover on, it waits until it reaches the value, also after a page change.

### Party lights

Left alone for its **Wait** (5 to 120 s; default 15 s), the X-Touch plays to the music: its rings show the sound, low on the left, and its buttons dance one of the Light FX's effects. The first touch only wakes it. Untick **Party lights**, under X-Touch Mini, to keep it still.
