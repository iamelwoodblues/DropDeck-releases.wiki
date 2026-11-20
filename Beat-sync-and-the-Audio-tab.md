DropDeck listens to the music, finds the tempo and Beat 1 of every bar, and times takes, Auto, beat effects, overlay motion and FX to that grid. You set up the input and the tempo in the side panel's **Audio** tab, and steer the beat live from the top bar. The tab runs from the top: the **Spectrum**, the levels, the **Input**, **Tempo** and **Sync**.

## Choosing the input

| Input | Use it for |
| --- | --- |
| Default input (named) | The Mac's current input: the built-in microphone, a USB interface, a mixer feed |
| A named device | Any other input device the Mac has |
| Mac audio | Whatever is playing on this Mac (Spotify, a DJ app, a browser), with no extra driver. Needs macOS 14.2 or later; macOS asks once for permission. On older macOS use a loopback driver such as BlackHole |
| Test beat | A built-in beat at **Test BPM** (70 to 180, default 124), for trying things without music |
| Off | No audio |

Above the input, under the spectrum, are the levels: **Level** (dBFS), an **Onsets** light that flashes on each hit, and **Bass**, **Mid** and **Treble** meters. Below the input, **Gain** boosts or cuts it before analysis and visuals (−24 to +24 dB). **Audio reaction** sets how strongly presets react to the music (0 to 4, default 1).

If only silence arrives, DropDeck says where to grant permission: *Microphone* for an input, *Screen & System Audio Recording* for Mac audio (both under System Settings › Privacy & Security). If an input stops, it reconnects by itself.

## Tempo

| Control | What it does | Default |
| --- | --- | --- |
| Detect BPM | On: the tempo comes from the music. Off: use the tempo you set or tap | On |
| BPM | The tempo, with the detection's confidence; set it by hand when Detect BPM is off (60 to 200) | 120 |
| Range | The expected tempo range: 70–140, 85–170 or 100–200. Stops 87 BPM reading as 174; use 100–200 for drum & bass | 85–170 |
| Beats / bar | 3, 4 or 6 | 4 |
| Bars / phrase | 4, 8, 16 or 32 | 8 |

## Steering the beat live

The top bar shows the BPM and its state: *listening*, *detecting*, *locked*, *tapped*, *manual* or *silent* (shown after about three seconds without sound, so the gaps between hits don't count). Beside it, the beat lights count the bar and *bar 3/8* counts the phrase.

- **TAP** (or **T**): tap along on the beat. Each tap marks a beat; the tempo is the middle of your last few taps, and a pause over 2 seconds starts afresh. A tapped tempo holds for 20 seconds before detection may move it.
- **½** and **×2**: halve or double the tempo when detection lands an octave off.
- **Beat 1** (or **1**): press on the first beat of a bar. Until you do, DropDeck guesses Beat 1 from bass accents.
- **⟳ Re-detect**: forgets the tempo and listens afresh, after the music changes. It locks again about 6 seconds later. It turns Detect BPM back on if it was off.

## Sync with the projector

Projectors and TVs add their own delay, so a flash can land after the beat you hear.

- **Sync test** makes the output flash and the Mac click on every beat. Raise **Sync offset** until they land together.
- **Sync offset** fires beat effects earlier (−150 to +250 ms) to make up for display delay.
- **Nudge** (−10 ms / +10 ms) moves the beat grid earlier or later when the detected beat sits slightly off.

## Spectrum

The Audio tab opens with a spectrum of the input. The status bar's AUDIO readout shows the same in stereo: 56 bands per channel from 20 Hz to 20 kHz, left above and right below.

## How the beat tracker works

The tracker finds onsets (sudden rises in the spectrum), scores candidate tempos against them, and follows the winner with a phase-locked loop. The beat moves to other onsets only on several beats of evidence or for new music, so fills and syncopation can't throw it. *Drop cuts* and *Match music* in Auto also use it to notice breakdowns and when the bass returns.
