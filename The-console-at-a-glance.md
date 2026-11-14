The console is one window in five areas: the top bar, the live controls (PREVIEW, the take column, PROGRAM and MASTER), the library underneath, the side panel on the right, and the status bar along the bottom.

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ TOP BAR   MANUAL | AUTO · BPM · TAP · Beat 1 · Auto status                 │
│           help · STOP OUTPUT · QUIT                                        │
├─────────────┬────────────┬─────────────┬────────┬──────────────────────────┤
│ PREVIEW     │ Take       │ PROGRAM     │ MASTER │ SIDE PANEL               │
│ cued preset │ Transition │ live preset │ Level  │ ┌──────────────────────┐ │
│ only you    │ TAKE  CUT  │ what the    │ FADE   │ │ PADS & FX            │ │
│ see it      │ HOLD  FAV  │ audience    │        │ │ 8 pads, 8 FX buttons │ │
│             │ T-bar      │ sees        │        │ └──────────────────────┘ │
├─────────────┴────────────┴─────────────┴────────┤ ┌──────────────────────┐ │
│ LIBRARY                                         │ │ Tabs                 │ │
│ ┌───────────┐ ┌──────────────────────────────┐  │ │ Auto     Display     │ │
│ │ List      │ │ Search · Filters · Sort · …  │  │ │ Overlays Audio       │ │
│ │ All       │ └──────────────────────────────┘  │ │ Control  Setup       │ │
│ │ Faves     │ ┌──────────────────────────────┐  │ │ Info                 │ │
│ │ Cue list  │ │ Preset tiles                 │  │ └──────────────────────┘ │
│ │ Playlists │ │ click to cue                 │  │                          │
│ │ Folders   │ │ double-click to take         │  │                          │
│ └───────────┘ └──────────────────────────────┘  │                          │
├─────────────────────────────────────────────────┴──────────────────────────┤
│ STATUS BAR  Engine · FPS · FRAME · CPU · HEAT · AUDIO · MIDI · check       │
│             messages · full screen                                         │
└────────────────────────────────────────────────────────────────────────────┘
```

PROGRAM, the live picture, is the one box the audience sees; everything else is yours.

## Top bar

From left to right:

| Control | What it does |
| --- | --- |
| Logo | Animated DROPDECK logo. Hover for the version and build |
| **MANUAL \| AUTO** | Manual: you choose and take every preset. Auto: DropDeck picks and takes presets on the beat · A |
| BPM readout | The tempo, with its state underneath: listening, detecting, locked, tapped, manual or no audio |
| Beat lights | One light per beat of the bar; the big one is Beat 1 |
| bar n/N | Where you are in the current phrase |
| **TAP** | Tap along to set the tempo · T |
| **½** and **×2** | Halve or double the tempo |
| **Beat 1** | Press on the first beat of a bar to line the bars up · 1 |
| ⟳ | Re-detect the tempo (takes a few seconds) |
| Auto status | What Auto is doing: Next in 12 beats, Preparing next…, Checking next…, Mixing…, Held or Paused |
| **?** | Help and shortcuts |
| **STOP OUTPUT** / **START OUTPUT** | Turn the output off (presets then check at full speed) and back on |
| **QUIT** | Close DropDeck. It asks first while the output is live · ⌘Q |

## Live controls

The row under the top bar holds the two monitors with the take column between them and the master strip on the right. See [Preview and PROGRAM](Preview-and-PROGRAM).

- **PREVIEW** (left): what's cued. Only you see it.
- **Take column** (centre): TRANSITION, LENGTH and ON at the top; TAKE, CUT, HOLD and FAVOURITE at the bottom; the T-bar beside them.
- **PROGRAM** (right): what the audience sees.
- **MASTER** strip: the master fader with its level and the FADE (blackout) button.

Under each monitor, a caption gives the preset's name and a row of icons for what it is like. Rest the mouse on the icons and they unfurl into a card of everything its tags hold.

## Library

The library fills the rest of the window under the live controls. A list on its left picks what to show (All presets, Favourites, Cue list, playlists, Recently played, Needs attention, Not checked yet and Folders); the tiles show those presets. A toolbar above holds search, Preset Filters, sort, detail, thumbnail size and the speed filter. See [The preset library](The-preset-library).

## Side panel

The panel on the right opens with **PADS & FX** at the top: the eight pads, the eight FX buttons and **All FX off**. Below them are seven tabs: **Auto**, **Display**, **Overlays**, **Audio**, **Control**, **Setup** and **Info**. The » button folds the panel to a narrow rail of just the pads and FX, which gives the monitors and library more room; « unfolds it.

## Status bar

From left to right:

| Readout | What it shows |
| --- | --- |
| Engine light | Green while the output runs. It swells yellow when the picture stutters, and stays yellow after five stutters in a minute |
| FPS | Pictures per second the audience sees, against the target |
| FRAME | Time per frame against the frame budget |
| CPU | CPU and memory (100% = one core) |
| HEAT | How hard the Mac works to stay cool: amber or red means lower the resolution |
| AUDIO | A stereo spectrum, 20 Hz to 20 kHz, left channel above and right below |
| MIDI | Lights up when MIDI arrives |
| Check status | Checking 1,204 of 9,800 · about 3 min left, with pause and stop |
| Messages | The latest messages take turns; click them, or the list icon, to see recent ones |
| Uptime and helm | How long DropDeck has run, beside a slowly turning helm |
| Full screen | Fills the screen with the controls and back · ⌃⌘F |

Clicking the engine light, FPS, FRAME, CPU or HEAT opens the [Performance panel](Performance-panel-and-messages).
