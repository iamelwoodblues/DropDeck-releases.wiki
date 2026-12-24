This page lists common problems and what to do about them, by area. Most problems also show as a message in the status bar that says what happened and what to do; the [logs](Files-data-and-logs#log-files) have the detail.

## Installing and updating

| What you see | What to do |
| --- | --- |
| macOS won't open DropDeck the first time | DropDeck isn't notarised. In System Settings › Privacy & Security, click **Open Anyway** |
| macOS says DropDeck can't be used with this version of macOS | DropDeck needs macOS 26 or later: update macOS. If an update to DropDeck brought it, the version it replaced can go back; see [Updates](Output-and-the-Setup-tab#updates) |
| *The output can't start: this Mac has no graphics DropDeck can use.* | This is usually a virtual machine. Run DropDeck on the Mac itself |
| The welcome screen opens at every start | Tick **Never show** in it |
| *Move DropDeck to Applications to update it here.* | DropDeck is running from Downloads, a disk image, a folder it can't change, or the copy an update kept. Drag it to Applications and open it from there, or use **Download ↗** to replace it by hand |
| *GitHub unreachable* in **Setup › Updates** | The Mac is offline, or GitHub didn't answer. **Look now** tries again |
| *Download failed* or *Download damaged* | The download stopped, or didn't match the release. Nothing was installed: press **Try again** in the pop-up, or **Update** in Setup › Updates |
| *The update to … couldn't be installed: try again in Setup.* | The old version stayed. Try again in **Setup › Updates**. If it fails again, send `updater.log` with your report (see [Getting help](#getting-help)) |
| *Some settings couldn't be read…* or *The settings couldn't be read…* | The settings file is damaged, or a newer DropDeck wrote it. What couldn't be read is back at its default: set it again. `settings.broken.json`, beside the settings file, is the file as it was |
| macOS asks again for the microphone, camera or local network after an update | Each version is signed on its own, so macOS asks once more. Click **Allow** |

## Sound and beat problems

| What you see | What to do |
| --- | --- |
| *Only silence is arriving* with a microphone or audio input | Allow microphone access in **System Settings › Privacy & Security › Microphone** |
| *Only silence is arriving* with Mac audio | Allow DropDeck in **System Settings › Privacy & Security › Screen & System Audio Recording** |
| *Audio input stopped; reconnecting…* | DropDeck reconnects by itself. If it keeps happening, check the cable or the audio interface |
| *‹input› is missing: ‹other› stands in until it is back.* | The chosen input was unplugged, and the Mac's default input is heard meanwhile. Plug it in again: DropDeck switches back to it by itself |
| The tempo is double or half | Press **½** or **×2**, or set **Range** in the Audio tab (100 to 200 for drum and bass) |
| The bars start on the wrong beat | Press **Beat 1** (or 1) on the first beat of a bar |
| The music changed and the beat is lost | Press **⟳** to re-detect it; it locks again in a few seconds |
| Flashes land after the beat on the projector | Turn on **Sync test** in the Audio tab and raise **Sync offset** until flash and click land together |

## Camera problems

A camera opens while a visible layer, a pad or the Overlays tab's editor uses it, and only while the output runs. See [Cameras](Overlays-and-pads#cameras).

| What you see | What to do |
| --- | --- |
| macOS asks whether DropDeck may use the camera | It asks the first time a camera is used: click **Allow**. Until you answer, the picture says *Allow camera* |
| The picture says *Not allowed*, and *The camera isn't allowed* appears | Access was refused. Turn on DropDeck in **System Settings › Privacy & Security › Camera**. If the picture doesn't come, quit DropDeck and open it again |
| *Camera "…" was unplugged.* | Layers and pads that use it show nothing, and the editor says *Not connected*. Plug it in again: it comes back by itself, and *Camera "…" is back.* appears |
| *Camera "…" isn't connected.* | A layer or pad uses a camera that isn't plugged in. Plug it in, or pick another camera in the editor |
| *No camera found.* | Plug in a camera, or bring an iPhone with Continuity Camera near the Mac |
| The picture says *No picture*, and *Camera "…" sends no picture.* appears | Another app may be using the camera, or its connection dropped for a moment. Close it in the other app. DropDeck opens it again every few seconds without saying so again, and *Camera "…" is back.* appears when it opens |
| The editor's picture says *Output off* | Cameras open through the output: start the output |
| Nothing shows after ticking **Remove background** | Nobody is in view, so there is nothing to keep. Step in front of the camera; it finds people, not objects |
| The edge of the person is rough | More light and a plain wall behind you help. **Soften** fades the edge; **Shrink / grow** pulls it in or pushes it out |
| An iPhone isn't in the list | Turn on Continuity Camera on the iPhone and the Mac (the same Apple Account, Wi-Fi and Bluetooth on). It appears when the iPhone is near |

## Lighting problems

The lights' state shows on the Lights window's Connection page and in the status bar's LIGHTS chip. See [Lights](Lights).

| What you see | What to do |
| --- | --- |
| LIGHTS is dark and the fixtures don't follow the show | The lights may be stopped: right-click LIGHTS › **Start lights** |
| *No port* | Choose the network port the node is plugged into, on the Connection page |
| *Looking for nodes…* stays | Check the cable, that each node takes Art-Net on its own menu, and that its network matches the Mac's port (the node's menu › Network). For a node that never answers, type its address in **Node address** |
| *No address* | Give the Mac an address on the nodes' network (**System Settings › Network ›** the port **› Details › TCP/IP › Manually**), typed without leading zeros |
| *Wrong universe* | Set the fixtures, on their own menus and on the Rig page, to a universe a node lists on the Connection page |
| *Wrong network* | Set the node's network to match the Mac's port (the node's menu › Network) |
| *No answer*, and the fixtures stay dark | Some nodes work without answering. Run the **Colours** test on the Test page. If the fixtures stay dark, try the other **Universe 1**, and check each fixture's address (for a tube set *By ID*, its ID) |
| Nodes answer and RDM finds the fixtures, but they ignore the show | On each fixture's own menu, set its input to Art-Net or sACN, and the same address and mode as on the Rig page |
| The fixtures show the wrong colours | Check each one's mode and address, on the Rig page and on the fixture, until the **Colours** test is right. For a fixture type made in DropDeck, such as the RZ360, set its **Colour order** on Fixture types |
| The cell walk climbs from the top | Set **Cell 1** to *Top*, in Whole rig or on the fixture's form |
| The cell walk stutters | Lower **Update rate** on the Connection page |
| A warm white, cool white, lime or other added colour stays dark | Its fixture type lacks those channels: import its GDTF file again (**Import…** on Fixture types) |
| A UV fixture stays dark | Only the **UV** Light FX lights UV: put it on a button and press it |
| A strobe stays dark | A strobe is dark until something flashes it: a strobe effect, the Strobe FX, DROP or an accent. Check **Strobes off**, the **Strobe master**, and that the Lights window's header doesn't say *Strobes paused*. For a glow between flashes, raise its type's **Show level** |
| A pixel bar's strobe LEDs follow the picture | Its type marks them as **Dimmer**: set those channels' What to **Strobe dimmer** on Fixture types |
| macOS asks about the local network | Allow it: DropDeck needs it to send to the nodes |
| RDM finds nothing | Choose Art-Net (sACN has no RDM). Check that the node answers and does RDM, that the fixtures do RDM and are switched on, and that the cable runs from the node's output through them to a terminator, the plug that ends a DMX line. Then press **Find** again (see [RDM](Rig-and-fixture-types#rdm)) |
| The fixtures stay lit after DropDeck closed unexpectedly | A node keeps the last frame it was sent, unless set to do otherwise when the signal stops. Set its signal-loss option (on its own menu) to black or to a fade. Quitting the usual way sends black |
| A fixture type RDM made has every channel *Fixed* | The fixture doesn't describe its channels, or wasn't in that mode. Set each channel's What on the Fixture types page, or import its GDTF file and use that type instead |
| RDM added fixtures that shouldn't be there, or moved some | Press **Undo** under the list. It takes out the fixtures and fixture types that Add made, and moves the fixtures back, until the next Find or Add or until the window closes |
| A moving head turns the wrong way | Set **Invert** for its Pan or Tilt on the Rig page |
| A head swings too fast, or a fixture's colours flicker | Set its **Limits** on the Rig page: **Move speed**, **Colour fade** or **Wheel wait**. Whole rig's **Flash limit** holds the flashes of fixtures that aren't strobes |
| A Light FX doesn't play on some fixtures | Check the button's **Fixtures**, and the fixture type's **Kind** on Fixture types: an effect plays only on fixtures it suits |
| A Light FX button is dimmed, with *No fixture in this rig suits it* | Its effect suits none of its fixtures (Sparkle, Rise and *Vertical* meters need fixtures with more than one cell). Change its effect or its **Fixtures**; a meter laid *Horizontal* suits any fixture. It still plays when pressed |

## Picture and performance problems

| What you see | What to do |
| --- | --- |
| The picture stutters; the engine light is yellow | Lower **Resolution** or **Render scale** in Setup, set **FPS cap** to 30, leave **Adaptive resolution** on, and watch HEAT. The [Performance panel](Performance-panel-and-messages) shows which part is slow |
| HEAT is amber or red | The Mac is slowing down to stay cool. Lower the resolution (1080p or 720p) or the FPS cap |
| A preset is marked heavy or too slow | This is expected on a busy preset. One found slow while HEAT is amber or red is only skipped until you quit. Review them in *Needs attention › Heavy* or the **Heavy presets** window (Setup › Library › **Review *n* heavy presets…**): **Check again** times them afresh with the output off, and **Clear** clears their marks. Or use the *Smooth only* filter |
| A preset shows a missing-texture mark | Add the folder with its pictures in **Setup › Library › Texture folders** |
| A preset stays black | With **Blackouts** on in the Auto tab, Auto skips it, and after a second cue it moves to *Needs attention › Stays black*. Cue it by hand: a picture clears it. Otherwise it may be a dark preset: look at its Info tab |
| *Breakdown found no calm preset* or *Drop found no lively preset on the beat* | Too few presets are checked or allowed. Check more presets, or exclude less under **Exclude** in the Auto tab |
| The output is in a window on the controls' screen | Esc on the output made it a window, or there is only one display. Pick a display in Setup, or tick **On top** to keep it above the controls |

### On a MacBook Air

A MacBook Air has no fan, so it slows down when it gets hot.

- Watch HEAT in the status bar. If it turns amber or red, lower the resolution (1080p or 720p) or set **FPS cap** to 30.
- Leave **Half-rate Preview**, **Adaptive resolution** and **Avoid heavy** on.
- Before a gig, stop the output and let DropDeck check the whole library, then set the speed filter to *Smooth only*, so nothing heavy or too slow plays.

## Crashes and recovery

- If a preset crashes or freezes the output, the output restarts within about a second. DropDeck names the preset and won't use it again. What was live comes back, unless it is the preset that broke; then a message says so. A TAKE pressed before it is back waits for it, and the T-bar stays still until then.
- Three crashes in a minute put the output in safe mode: black, with nothing loaded. Cue another preset to carry on; Auto, if it is on, cues one itself.
- If the Mac's graphics refuse the output's picture size, the output restarts too. When that happens three times in a minute it goes off: set a lower **Resolution** in the Setup tab, then press **START OUTPUT**.
- If a part of DropDeck hits an internal error (the controls, the beat, Auto, saving, the lights), it starts again within a second and the status bar names it. The rest carries on, and the details go to the log.
- If DropDeck itself closes, open it again. Your settings, library and cue list are kept, up to the last few seconds.

## Library problems

| What you see | What to do |
| --- | --- |
| *… files only stored online: download them in Finder, then import again.* | Download them in Finder (iCloud Drive, OneDrive), then import again |
| An import skips presets you deleted before | Tick **Restore** in the import window |
| *… is unchecked: check it, then find similar presets.* | Right-click the preset › **Check again**, then **Find similar** once it is checked |
| *Auto has nothing to play: pick another list or allow skipped presets.* | Pick another list in the library or in Auto's *From*, or allow skipped presets |
| *The preset library couldn't be opened…* | Another program, such as a backup or sync app, held `library.sqlite` as DropDeck started, or the disk is full. DropDeck waited, then read what it could and saves nothing until it starts again. Quit, close that program or free some space, and open DropDeck again. The file is left as it was |
| *The preset library was damaged…* | DropDeck kept the damaged file as `library.broken-` and the date, beside `library.sqlite`, and started a new one. Presets are checked again; favourites, tags and plays come back only from a backup of `library.sqlite` |
| A preset no longer comes up in Auto | It may be skipped, heavy or staying black: look in **Needs attention** |

## Phone and MIDI problems

| What you see | What to do |
| --- | --- |
| The phone can't connect | Put the phone and the Mac on the same Wi-Fi, click **Allow** if macOS asks about incoming connections, and scan the QR code again |
| The phone can't connect through a VPN or from another network | The phone remote works only on the Mac's own network. Join its Wi-Fi |
| *No connection to the Mac. Check the phone's Wi-Fi.* | Bring the phone back into Wi-Fi range, or join the Mac's network again. The page connects by itself |
| *The Mac didn't answer…* or *That press reached the Mac too late…* | The Wi-Fi is weak or busy. Look at what's live, then press again |
| *That code didn't work. Check it in DropDeck.* | Type the 8-character code shown in Control › Phone remote, or make a new one with **Reset code** |
| *Too many wrong codes: wait a moment.* | Wait half a minute. With the right code the phone then connects by itself; otherwise type the code again |
| A MIDI controller doesn't appear | Plug it in over USB or Bluetooth and wait a few seconds. Check **Enabled** is on in Control › MIDI |
| A fader does nothing at first | **Soft takeover** is on: move the fader past the current value. One mapped to the T-bar always waits: move it to the end the T-bar rests at |
| The X-Touch Mini's lights don't follow | Tick **X-Touch Mini** and **Enabled** in **Control › MIDI**. Its MC MODE light should then be on |

## Getting help

If this page doesn't solve it, report the problem on DropDeck's [issues page](https://github.com/iamelwoodblues/DropDeck-releases/issues). Include:

1. DropDeck's version. The **Help** window (**?**) shows it, as do the tooltip on the logo at the top left and Setup › Updates.
2. Your Mac's model and macOS version (**Apple menu › About This Mac**).
3. What you did, what you expected and what happened, with any message word for word.
4. The logs: **Open logs** in the Performance panel opens their folder. Attach `console.log` and `engine.log` (and `updater.log` for an update problem), with their `.old.log` copies if the problem was a while ago.
5. For a lighting problem, the fixture's make and mode, and the node.

Issues are public. The logs name your presets, folders and network ports, so read them first and take out anything you want to keep private.
