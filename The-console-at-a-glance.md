The console is DropDeck's one window, in five areas. This page is a map; the pages after it explain each area.

![The DropDeck console, its five areas numbered](images/console-areas.jpg)

1. **Top bar**: MANUAL | AUTO, the tempo, Auto's status, STOP OUTPUT, QUIT and help.
2. **Live controls**: PREVIEW, the take column, PROGRAM and MASTER.
3. **Library**: the list that picks what to show, the toolbar and the preset tiles.
4. **Side panel**: the pads and FX buttons (with a rig, the Light FX too) above eight tabs.
5. **Status bar**: the output's health, the sound, MIDI, the lights, the check and messages.

Behind the console lies a faint pattern of lines and points, and the Lights, help and welcome windows each have one of their own. The library and side panel show it blurred, as through frosted glass. The top bar and the status bar are open over it: the status bar's readouts sit on small panes of the same glass, and towards the bottom edge the pattern blurs so they read clearly. Behind a dialog or a window the console dims and blurs. The Lights, help and welcome windows open from a line of light across their middle, as an old television switches on, and fold back to it as they close. On the beat its points swell and its lines brighten, as strongly as **Pattern beat** in [Setup](Output-and-the-Setup-tab#app-settings) says. It lies still with no tempo, with Animations off, or with the Mac's *Reduce motion* on.

## Top bar

![The top bar](images/console-top-bar.jpg)

From left to right:

| Control | What it does |
| --- | --- |
| Logo | Hover for the version and build |
| **MANUAL \| AUTO** | Manual: you choose and take every preset. Auto: DropDeck does it on the beat · A |
| BPM | The tempo in beats per minute, and its state; see [Steering the beat](Beat-sync-and-the-Audio-tab#steering-the-beat-from-the-top-bar) |
| Beat lights, bar n/N | The beat of the bar (the big light is Beat 1), and the bar within the phrase, a group of bars set in Audio |
| **TAP**, **½**, **×2**, **Beat 1**, ⟳ | Tap the tempo (T), halve or double it, mark the first beat of a bar (1), Re-detect. See [Beat sync and the Audio tab](Beat-sync-and-the-Audio-tab) |
| Auto status | While Auto is on, *Next in 12 beats* or what it waits for. See [Auto](Auto) |
| **STOP OUTPUT** / **START OUTPUT** | Turn the output off and on. It asks first while something is live |
| **QUIT** | Close DropDeck. It asks first; while something is live, **Keep running** is the default · ⌘Q |
| **?** | Help and the main shortcuts |

## Live controls

![The live controls: PREVIEW, the take column, PROGRAM and MASTER](images/console-live-controls.jpg)

From left to right: **PREVIEW**, the preset waiting to go live; the take column, with BREAKDOWN and DROP above TAKE, CUT, HOLD, FAVOURITE and the T-bar; **PROGRAM**, what the audience sees; and **MASTER**, the output's level, with **FADE**. Under each monitor, a caption gives the preset's name and icons for its tags. See [Preview and PROGRAM](Preview-and-PROGRAM).

## The library area

![The library: the list, the toolbar and the tiles](images/console-library.jpg)

The library fills the window under the live controls. The list on its left picks what the tiles show; the toolbar above them searches, sorts and filters. See [The preset library](The-preset-library).

## Side panel

<img src="images/console-side-panel.jpg" width="372" alt="The side panel: Pads & FX above the Auto tab">

**PADS & FX** at the top holds eight pads and eight FX buttons, and **Stop all** while an FX is on. Once the rig has a fixture, the tabs at its top left switch between **Pads & FX** and **Light FX**, the sixteen Light FX buttons.

Below are eight tabs: **Auto**, **Display**, **Overlays**, **Lights**, **Audio**, **Control**, **Setup** and **Info**. The » button folds the panel to a narrow rail of buttons, giving the monitors and the library more room; « unfolds it.

## Status bar

![The status bar](images/console-status-bar.jpg)

From left to right:

| Readout | What it shows |
| --- | --- |
| Engine light | Green while the output runs, red while it restarts, dark with it off; yellow when the picture stutters, and after five stutters in a minute it stays yellow |
| FPS, FRAME, CPU, HEAT | Pictures per second the audience sees; time per frame; CPU (100% is one core) and memory; how hard the Mac works to stay cool, where amber or red means lower the resolution |
| AUDIO | The sound from low to high, left channel above, right below |
| MIDI | Lights when MIDI arrives. With an X-Touch Mini connected and its layout on, its page letter (A, B or C) shows instead |
| LIGHTS | Green while a node answers, red when the connection is lost, dark with no fixtures, no network port or the lights stopped, amber otherwise. Click for the Lights window; right-click to **Stop lights** or **Start lights** |
| UPDATE | Only while there is an update: purple while it is out or downloading, green when ready, amber if the download failed. Click to open it |
| Check status | The check's progress, with pause, and **Stop** for a check you asked for. See [Checking presets](Checking-presets) |
| Messages | The latest messages in turn; click them, or the list icon, for recent ones |
| Uptime, Full screen | How long DropDeck has run; fill the screen with the controls, and back · ⌃⌘F |

Click the engine light, FPS, FRAME, CPU or HEAT for the [Performance panel](Performance-panel-and-messages).
