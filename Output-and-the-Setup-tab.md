The output is the full-screen picture the audience sees. DropDeck finds a projector or screen on HDMI by itself and goes full screen there; with one display, the output plays in a window. The side panel's **Setup** tab holds the output, its quality, the monitors, the library, the app's options and updates.

## Starting and stopping the output

**STOP OUTPUT**, at the top right, turns the output black until **START OUTPUT**; it asks first while something is live. While the output is off, presets check at full speed, clicking a preset plays it in Preview, and Auto pauses. **Esc** on the output turns full screen into a window; pick a display in Setup to go full screen again.

## Output display

At the top, a light and a word say where the output is (*Output off*, *Starting…*, a display's name or *Windowed*); the tooltip gives its size and frame rate.

| Setting | What it does |
| --- | --- |
| Output display | *Automatic* goes full screen on an external display when there is one, else a window. A display by name goes full screen there; the controls' own screen (*· this screen*) takes only a window. *Window* is always a window. Default *Automatic*. |
| On top | Keeps the output window in front of the controls, even when they are full screen. Default off. |
| Test pattern | Shows colour bars and a grid for lining up a projector. |

## Quality settings

| Setting | What it does |
| --- | --- |
| Resolution | 540p to 4K, or *Match display*. Lower runs cooler. Default 1080p. |
| Render scale | Lower it if presets can't keep up; above 100% sharpens simple ones. 50% to 150%; default 100%. |
| Adaptive resolution | Heavy presets play at a lower resolution instead of stuttering. Default on. |
| FPS cap | 24, 30, 50, 60, 120 or *Max*; 30 halves the load. Default 60. |
| Warp detail | How finely presets warp the picture, *Light* to *Ultra*. Finer is smoother and works the Mac harder. Default *Normal*. |

## Monitor settings

| Setting | What it does |
| --- | --- |
| Half-rate Preview | Plays Preview at half the output's rate, to save power. Default on. |
| Monitor fps | How often PREVIEW and PROGRAM refresh: 15, 30 or 60. The output isn't affected. Default 30. |
| Hover preview | Plays a preset on its tile while the pointer rests there. Default on. |

## Library settings

| Setting | What it does |
| --- | --- |
| Live checks | Keeps checking presets while something is live, giving way to the show. Off gives the show the whole Mac. Default on. |
| Review *n* heavy presets… | Opens the heavy presets; see [Checking presets](Checking-presets). |
| Texture folders | Where presets find their pictures, besides your packs and DropDeck's own. **+ Add texture folder…** adds one; × removes it. A preset missing a texture shows the slashed-picture mark. |

## App settings

| Setting | What it does |
| --- | --- |
| Animations | Moves buttons, menus and panels smoothly, and rolls numbers and words that change into place; the Mac's *Reduce motion* is followed. Default on. |
| Pattern beat | How strongly the pattern behind the console swells on the beat, on the Mac and the phone. 0% keeps it still. Double-click the slider for the default, 25%. |
| Launch full screen | Opens the controls in full screen. Leaving full screen doesn't change it. Default off. |
| Typeface | *Electrolize*, DropDeck's own, or *System*. Default *Electrolize*. |
| Show welcome | Opens the welcome window. |

## Updates

DropDeck updates itself from its releases on GitHub, looking for a newer version at start and every six hours.

- At start, if one is out, a pop-up says what is new. **Update** downloads it, **Later** closes the pop-up, **Skip version** stops offering that version, and **Release notes ↗** opens its page.
- Later looks don't interrupt the show: the status bar's **UPDATE** chip lights, and a click opens the pop-up.
- While it downloads, **Hide** closes the pop-up and **Cancel** stops the download.
- DropDeck verifies the download before installing it. A damaged one says *Download damaged*, and nothing changes.
- Once it is ready, **Restart** quits at once, without the quit question, installs the update and opens DropDeck again. **Later** installs it when you next quit.

The app stays where it is, so its Dock icon and aliases go on working, and your presets, favourites and settings are kept. The version it replaced stays in `~/Library/Caches/DropDeck/Updates/previous/`: drag it to Applications to go back. The next start says the update is installed, or that it couldn't be.

DropDeck updates itself only from Applications or another folder you can change. Opened from Downloads, a disk image or the kept copy, the pop-up says *Move DropDeck to Applications to update it here.*, and **Download ↗** opens the release's page instead.

In **Setup › Updates**, **Update alerts** (default on) switches the looking off, **Look now** looks at once, and a word beside the version says where things stand. **Update** and **Restart** appear there too, as in the pop-up.
