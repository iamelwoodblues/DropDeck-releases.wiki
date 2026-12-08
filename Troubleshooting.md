Most problems show up as a message in the status bar that says what happened and what to do; the log folder has the detail. These are the common ones.

## Installing and starting

| Problem | Fix |
| --- | --- |
| macOS won't open DropDeck the first time | It isn't notarised yet. System Settings › Privacy & Security › **Open Anyway** (or Control-click › Open on macOS 13 and 14) |
| *The output can't start: this Mac has no graphics DropDeck can use* | Usually a virtual machine. Run DropDeck on the Mac itself |
| The welcome screen keeps opening | Tick **Never show** |
| *Move DropDeck to Applications to update it here.* | DropDeck runs from Downloads, a disk image, a folder it can't change, or the copy an update kept in `Updates/previous/`. Drag it to Applications and open it from there, or use **Download** to replace it by hand |
| *GitHub unreachable* in Setup › Updates | The Mac is offline, or GitHub didn't answer. **Look now** tries again |
| *Download failed* or *Download damaged* | The download stopped, or didn't match the release. Nothing was installed: **Try again** in the pop-up, or **Update** in Setup › Updates |
| *The update to 0.9.1 couldn't be installed* | The old version stayed. Try the update again; `updater.log` in the log folder says what went wrong |
| macOS asks again for the microphone, camera or local network after an update | Each version is signed on its own, and macOS asks again for a new one. Click **Allow** once more |

## Sound and beat

| Problem | Fix |
| --- | --- |
| *Only silence is arriving* (microphone or input) | Allow microphone access in System Settings › Privacy & Security › Microphone |
| *Only silence is arriving* (Mac audio) | Allow DropDeck in System Settings › Privacy & Security › Screen & System Audio Recording |
| Mac audio is greyed out | It needs macOS 14.2 or later. Use a loopback driver such as BlackHole instead |
| *Audio input stopped; reconnecting…* | DropDeck reconnects by itself. Check the cable or interface if it keeps happening |
| The tempo is double or half | Press **½** or **×2**, or set **Range** (100–200 for drum & bass) |
| The bars start on the wrong beat | Press **Beat 1** (or 1) on the first beat of a bar |
| The music changed and the beat is lost | Press **⟳ Re-detect**; it locks again in about 6 seconds |
| Flashes land after the beat on the projector | Turn on **Sync test** and raise **Sync offset** until flash and click land together |

## Cameras

| Problem | Fix |
| --- | --- |
| *The camera isn't allowed* | Turn on DropDeck in System Settings › Privacy & Security › Camera, then quit and open DropDeck again if the picture doesn't come |
| The picture says *Allow camera* | macOS is asking: answer its question |
| *Camera "…" was unplugged* | Plug it in again; layers and pads using it come back by themselves |
| The picture says *No picture* | Another app may be using the camera. Close it there |
| The picture says *Output off* | Start the output; the cameras are opened by it |
| Nothing shows after ticking *Remove background* | Nobody is in view, so there is nothing to keep: step in front of the camera. It finds people, not objects |
| The edge of the person is rough | Better light helps, and a plain background behind you. **Soften** (under Remove background) fades the person's edge; **Shrink / grow** pulls it in or out |
| An iPhone isn't in the list | Check Continuity Camera is on for the iPhone and Mac (same Apple Account, Wi-Fi and Bluetooth on); it appears when the iPhone is near |

## Lights

| Problem | Fix |
| --- | --- |
| *No port* | Choose the port the box is plugged into on the Lights window's Connection page |
| *Looking for the box…* stays | The box may not answer ArtPoll: type its address. Check the cable, and that the box's network matches the Mac's port (box menu › Network) |
| *No answer* and the fixtures stay dark | The box may not answer polls even though it works: run **Colours**. If the fixtures stay dark, try the other **Universe 1**, and check each tube's ID |
| *Wrong network* | Set the box's network to match the Mac's port (box menu › Network) |
| The fixtures show the wrong colours | Change **Colour order** in the Rig page until **Colours** is right |
| The cell climbs from the top | Set **Cell 1** to Top |
| The cell walk stutters | Lower **Update rate** in the Connection page |
| macOS asked about the local network | Allow it: DropDeck needs it to send to the box |
| RDM finds nothing | Choose Art-Net (sACN has no RDM), and check the box answers and does RDM, the fixtures do RDM and are switched on, and the cable runs from the box's output through them to a terminator; then press **Find** again |
| A fixture RDM found has **Add…**, not Add | No fixture type in the library has its RDM ids: import its GDTF file on the Fixture types page, or pick its type from the menu |
| A moving head turns the wrong way | Set **Invert** for its Pan or Tilt on the Rig page |
| A head swings too fast, or a fixture's colours flicker | Set its **Limits** on the Rig page: Move speed, Colour fade, Wheel wait or its own Flash limit |
| A Light FX doesn't play on some fixtures | Check the button's **Fixtures** and **Kinds**, and the fixture type's **Kind** on the Fixture types page |

## Picture and performance

| Problem | Fix |
| --- | --- |
| The picture stutters; the status light is yellow | Lower **Resolution** or **Render scale**, set **FPS cap** to 30, leave **Adaptive resolution** on, and check HEAT |
| HEAT is amber or red | The Mac is slowing to stay cool. Lower the resolution (1080p or 720p) or the FPS cap |
| A preset is marked heavy or too slow | Expected on a busy preset. One found slow while HEAT is amber or red is only skipped until you quit, not marked. Review them in *Needs attention › Heavy* or Setup › Library › Review heavy presets (**Check N again** times them afresh with the output off), or use the *Smooth only* filter |
| A preset shows a missing-texture mark | Add the folder with its pictures in **Setup › Texture folders** |
| A preset stays black | With *Blackouts* kept out of Auto, Auto skips it, and on a second cue it moves to *Needs attention › Stays black*. Cue it by hand: a picture clears it. Otherwise it may simply be dark: check its Info |
| The output is in a window on the controls' screen | Esc on the output turned it into a window, or there's only one display. Pick a display in Setup, or tick **On top** |

## Crashes and recovery

- If a preset crashes or freezes the output, the output restarts within about a second (or after a 4-second hang). DropDeck names the preset and won't use it again.
- Three crashes in a minute put the output in **safe mode**: black, with nothing loaded. Cue another preset to carry on.
- If the controls themselves hit an internal error, they recover and keep going; details go to the log.
- Every helper process quits if the controls go away, so nothing is left running.

## Library and import

| Problem | Fix |
| --- | --- |
| *Files only stored online* | Download them in Finder (iCloud Drive, OneDrive), then import again |
| An import skipped presets you deleted before | Tick **Restore** |
| *Find similar* says the preset isn't checked | Check it first (right-click › Check again), then try again |
| *Auto has nothing to play* | Pick another list in the library or Auto's *From*, or allow skipped presets |
| A preset vanished from Auto | It may be skipped, heavy or flagged: look in **Needs attention** |

## Phone and MIDI

| Problem | Fix |
| --- | --- |
| The phone can't connect | Put both on the same Wi-Fi, click Allow if macOS asks about incoming connections, and scan the QR code again |
| *That code didn't work* | Type the 8-character code shown in Control › Phone remote, or make a **Reset code** |
| *Too many wrong codes: wait a moment.* | Wait half a minute: with the right code the phone connects by itself; otherwise type the code again |
| The phone can't connect through a VPN or from another network | It isn't meant to: put the phone on the Mac's own Wi-Fi |
| A MIDI controller doesn't appear | Plug it in over USB or Bluetooth and wait a few seconds; check **Enabled** is on |
| A fader does nothing at first | Soft takeover is on: move it past the current value |
| The X-Touch Mini's lights don't follow | Tick **X-Touch Mini** and **Enabled** in Control › MIDI; its MC MODE light should then be on |
