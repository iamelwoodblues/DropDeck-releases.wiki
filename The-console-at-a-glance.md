![The DropDeck console, its five areas numbered](images/console-areas.jpg)

The console is one window in five areas:

1. **Top bar**: MANUAL | AUTO, the tempo and the beat, Auto's status, help, STOP OUTPUT and QUIT.
2. **Live controls**: PREVIEW, the take column (BREAKDOWN, DROP, TAKE, CUT, HOLD, FAVOURITE and the T-bar), PROGRAM and MASTER.
3. **Library**: the list on the left that picks what to show, the toolbar, and the preset tiles.
4. **Side panel**: PADS & FX (the pads and the FX buttons; with a rig, two pages, **Pads & FX** and **Light FX**) above the eight tabs.
5. **Status bar**: how the output is running, the audio, MIDI and LIGHTS, the check, the messages and full screen.

PROGRAM, the live picture, is the one box the audience sees; everything else is yours.

## Top bar

![The top bar](images/console-top-bar.jpg)

From left to right:

| Control | What it does |
| --- | --- |
| Logo | Animated DROPDECK logo. Hover for the version and build |
| **MANUAL \| AUTO** | Manual: you choose and take every preset. Auto: DropDeck picks and takes presets on the beat · A |
| BPM readout | The tempo, with its state underneath: listening, detecting, locked, tapped, manual or silent |
| Beat lights | One light per beat of the bar; the big one is Beat 1 |
| bar n/N | Where you are in the current phrase |
| **TAP** | Tap along to set the tempo · T |
| **½** and **×2** | Halve or double the tempo |
| **Beat 1** | Press on the first beat of a bar to line the bars up · 1 |
| ⟳ | Re-detect the tempo (takes a few seconds) |
| Auto status | Shown while Auto is on, saying what it is doing: Next in 12 beats (Next in 0:12, in minutes and seconds, without a tempo), Preparing next…, Checking next…, Mixing…, Held, Breakdown, Drop, or Paused (output off) |
| **?** | Help and shortcuts |
| **STOP OUTPUT** / **START OUTPUT** | Turn the output off (it asks first while something is live; presets then check at full speed) and back on |
| **QUIT** | Close DropDeck. It always asks first (only an update's **Restart** quits without asking); while something is live, **Keep running** is the default · ⌘Q |

## Live controls

![The live controls: PREVIEW, the take column, PROGRAM and MASTER](images/console-live-controls.jpg)

The row under the top bar holds the two monitors with the take column between them and the master strip on the right. See [Preview and PROGRAM](Preview-and-PROGRAM).

- **PREVIEW** (left): the preset waiting to go live. Only you see it.
- **Take column** (centre): BREAKDOWN and DROP at the top; TAKE, CUT, HOLD and FAVOURITE at the bottom; the T-bar beside them. How a take happens (Transition, Length, Start) is set in the Auto tab.
- **PROGRAM** (right): what the audience sees.
- **MASTER** strip: the master fader with its level and the FADE (blackout) button.

Under each monitor, a caption gives the preset's name and a row of icons for what it is like. Rest the mouse on the icons and they spread apart, each with its words: everything its tags hold. See [The caption](Checking-presets#the-caption).

## Library

![The library: the list, the toolbar and the tiles](images/console-library.jpg)

The library fills the rest of the window under the live controls. A list on its left picks what to show (All presets, Favourites, Cue list, playlists, Recently played, Needs attention, Unchecked and Folders); the tiles show those presets. A toolbar above holds search, Preset Filters, sort, detail, thumbnail size and the speed filter. See [The preset library](The-preset-library).

## Side panel

<img src="images/console-side-panel.jpg" width="372" alt="The side panel: Pads & FX above the Auto tab">

The panel on the right opens with **PADS & FX** at the top: the eight pads, the eight FX buttons and, while an FX is on, **Stop all**. With a rig set up, its top half has two pages, picked with the tabs at its top left: **Pads & FX** (the pads and the FX buttons) and **Light FX** (the sixteen Light FX buttons, four by four, in the same height, so the settings below stay where they are; while a Light FX is on, **Stop all** there switches every Light FX off). Below are eight tabs: **Auto**, **Display**, **Overlays**, **Lights**, **Audio**, **Control**, **Setup** and **Info**. Picking a tab, or a page, slides it in from that tab's side as the old one slides out the other way (with *Reduce motion* on it fades in instead). The » button folds the panel to a narrow rail of every button, the pads, the FX and, with a rig, the sixteen Light FX (32 in all), which gives the monitors and library more room; « unfolds it.

## Status bar

![The status bar](images/console-status-bar.jpg)

From left to right:

| Readout | What it shows |
| --- | --- |
| Engine light | Green while the output runs, red while it restarts, dark with the output off. It swells yellow when the picture stutters, and stays yellow after five stutters in a minute |
| FPS | Pictures per second the audience sees, against the target |
| FRAME | Frame times against the frame budget |
| CPU | CPU and memory (100% = one core) |
| HEAT | How hard the Mac works to stay cool: amber or red means lower the resolution |
| AUDIO | A stereo spectrum, 20 Hz to 20 kHz, left channel above and right below |
| MIDI | Lights up when MIDI arrives |
| LIGHTS | Green while a node answers; red when the connection is lost (the cable out, the port with no address, or sending fails); dark with no fixtures, no port chosen or the lights stopped; amber otherwise. Click it to open the Lights window; right-click it to stop or start the lights |
| UPDATE | Only while there is an update: purple while a newer DropDeck is out or downloading, green once it is ready to install, amber if its download failed. Click it to open the update pop-up |
| Check status | Checking 1,204 of 9,800 · about 3 min left, with a pause button, and **Stop** for a check you asked for. Paused, it reads Checking paused · 1,204 of 9,800; waiting for the Mac to cool, Cooling · 1,204 of 9,800. On a narrow window it shows the count alone (Cooling while it waits), and the LIGHTS and UPDATE chips fold to their icon and light to make room for it |
| Messages | The latest messages take turns; click them, or the list icon, to see recent ones |
| Uptime and helm | How long DropDeck has run, beside a slowly turning helm |
| Full screen | Fills the screen with the controls and back · ⌃⌘F |

Clicking the engine light, FPS, FRAME, CPU or HEAT opens the Performance panel (see Performance panel and messages, below).
