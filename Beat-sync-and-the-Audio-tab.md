DropDeck listens to the music, finds its tempo and Beat 1 of each bar, and times takes, Auto, beat effects, overlay motion and FX to them. The side panel's **Audio** tab sets up the input and the tempo; the top bar steers the beat during the show.

## Spectrum and levels

The tab opens with the **Spectrum** of the input; the status bar's AUDIO readout shows it in stereo, left channel above right. Under it, **Level** shows how loud the input is, **Hits** flashes on each drum hit, and **Bass**, **Mid** and **Treble** show each part of the sound. If they stay still while music plays, DropDeck isn't hearing it: look at the **Input**.

## Audio input

| Input | Use it for |
| --- | --- |
| *Default input* | The Mac's current input, named beside it: the built-in microphone, a USB interface, a mixer feed |
| A device by name | Any other input the Mac has |
| *Mac audio* | Whatever plays on this Mac, such as a DJ app |
| *Test beat* | A built-in beat for trying DropDeck without music, at **Test BPM**: 70 to 180; default 124 |
| *Off* | No sound |

If only silence arrives, DropDeck says which permission to turn on in **System Settings › Privacy & Security**: *Microphone* for an input, *Screen & System Audio Recording* for Mac audio. An input that stops reconnects by itself. If an input chosen by name is unplugged, the Mac's default input stands in, with a warning in the Audio tab, the status bar and on the phone, until the chosen one is back; DropDeck then switches back to it within a few seconds.

| Setting | What it does |
| --- | --- |
| Gain | Boosts or cuts the input before DropDeck listens to it. −24 to +24 dB; default 0. |
| Audio reaction | How strongly presets react to the music. 0 to 4; default 1. |

## Tempo settings

The tempo is counted in BPM, beats per minute. The **Tempo** section shows it large, with *manual*, *detecting…* or how confident the detection is.

| Setting | What it does |
| --- | --- |
| Detect BPM | On: the tempo comes from the music. Off: the tempo stays where it is, or where you set or tap it. Default on. |
| BPM | The tempo by hand, while Detect BPM is off. 40 to 250; default 120. |
| Range | The tempos to expect, so 87 BPM never reads as 174; use 100–200 for drum and bass. Default 85–170. |
| Beats / bar | 3, 4 or 6; default 4. |
| Bars / phrase | How many bars make a phrase. 4, 8, 16 or 32; default 8. |

## Sync with the projector

Projectors and TVs add a delay of their own, so a flash can land after the beat you hear. Switch on **Sync test**, which flashes the output and clicks on every beat, and raise **Sync offset** until the two land together. Sync offset fires beat effects earlier: −150 to +250 ms; default 0.

## Steering the beat from the top bar

The top bar shows the BPM and its state (*listening*, *detecting*, *locked*, *tapped*, *manual*, or *silent* after about three seconds without sound), the beat lights for the bar, and *bar 3/8* for the phrase.

- **TAP** (or **T**): tap on the beat. The tempo follows your last few taps, and a pause of over 2 seconds starts afresh.
- **½** and **×2**: halve or double the tempo when detection finds half or double the real tempo.
- **Beat 1** (**1**): press on the first beat of a bar. Until you do, DropDeck guesses it from the bass.
- **⟳** (Re-detect): forgets the tempo and listens afresh when the music changes. It locks again about 6 seconds later, and switches Detect BPM back on.

A tapped, halved or doubled tempo holds for 20 seconds before detection may change it. Fills and off-beat hits don't move the beat.
