Most problems show up as a message in the status bar that says what happened and what to do; the log folder has the detail. These are the common ones.

## Installing and starting

| Problem | Fix |
| --- | --- |
| macOS won't open DropDeck the first time | It isn't notarised yet. System Settings › Privacy & Security › **Open Anyway** (or Control-click › Open on macOS 13 and 14) |
| *The output can't start: this Mac has no graphics DropDeck can use* | Usually a virtual machine. Run DropDeck on the Mac itself |
| The welcome screen keeps opening | Tick **Don't show this again** |

## Sound and beat

| Problem | Fix |
| --- | --- |
| *Only silence is arriving* (microphone or input) | Allow microphone access in System Settings › Privacy & Security › Microphone |
| *Only silence is arriving* (This Mac's audio) | Allow DropDeck in System Settings › Privacy & Security › Screen & System Audio Recording |
| This Mac's audio is greyed out | It needs macOS 14.2 or later. Use a loopback driver such as BlackHole instead |
| *Audio input stopped; reconnecting…* | DropDeck reconnects by itself. Check the cable or interface if it keeps happening |
| The tempo is double or half | Press **½** or **×2**, or set **Range** (100–200 for drum & bass) |
| The bars start on the wrong beat | Press **Beat 1** (or 1) on the first beat of a bar |
| The music changed and the beat is lost | Press **⟳ Re-detect**; it locks again in about 6 seconds |
| Flashes land after the beat on the projector | Turn on **Sync test** and raise **Sync offset** until flash and click land together |

## Picture and performance

| Problem | Fix |
| --- | --- |
| The picture stutters; the status light is yellow | Lower **Resolution** or **Render scale**, set **FPS cap** to 30, leave **Adaptive resolution** on, and check HEAT |
| HEAT is amber or red | The Mac is slowing to stay cool. Lower the resolution (1080p or 720p) or the FPS cap |
| A preset is marked heavy or too slow | Expected on a busy preset. Review them in Setup › Library › Review heavy presets, or use the *Smooth only* filter |
| A preset shows a missing-texture mark | Add the folder with its pictures in **Setup › Texture folders** |
| A preset stays black | With *Blackouts* kept out of Auto, Auto skips it. Otherwise it may simply be dark: check its Info |
| The output is in a window on the controls' screen | Esc on the output turned it into a window, or there's only one display. Pick a display in Setup, or tick **Keep output on top** |

## Crashes and recovery

- If a preset crashes or freezes the output, the output restarts within about a second (or after a 4-second hang). DropDeck names the preset and won't use it again.
- Three crashes in a minute put the output in **safe mode**: black, with nothing loaded. Cue another preset to carry on.
- If the controls themselves hit an internal error, they recover and keep going; details go to the log.
- Every helper process quits if the controls go away, so nothing is left running.

## Library and import

| Problem | Fix |
| --- | --- |
| *Files only stored online* | Download them in Finder (iCloud Drive, OneDrive), then import again |
| An import skipped presets you deleted before | Tick **Bring them back** |
| *Find similar looks* says the preset isn't checked | Check it first (right-click › Check again), then try again |
| *Auto has nothing to play* | Pick another list in the library or Auto's *From*, or allow skipped presets |
| A preset vanished from Auto | It may be skipped, heavy or flagged: look in **Needs attention** |

## Phone and MIDI

| Problem | Fix |
| --- | --- |
| The phone can't connect | Put both on the same Wi-Fi, click Allow if macOS asks about incoming connections, and scan the QR code again |
| *That code didn't work* | Type the 8-character code shown in Control › Phone remote, or make a **New code** |
| A MIDI controller doesn't appear | Plug it in over USB or Bluetooth and wait a few seconds; check **Use MIDI controllers** is on |
| A fader does nothing at first | Soft takeover is on: move it past the current value |
