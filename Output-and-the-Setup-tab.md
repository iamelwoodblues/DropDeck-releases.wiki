The output is the full-screen picture on your second display. DropDeck finds an HDMI or other external display by itself and goes full screen there; with one display, the output plays in a window. The side panel's **Setup** tab holds where the output goes, its quality, the monitors, the library, the app's own options and updates.

## Starting and stopping the output

- **STOP OUTPUT** (top right) turns the output off (it asks first while something is live). The audience sees black until you start it again. Meanwhile presets check at full speed, clicking a preset auditions it in Preview, and Auto pauses.
- **START OUTPUT** turns it back on.
- **Esc** on the output window turns full screen back into a window; pick a display in Setup to go full screen again.
- **Test pattern** shows colour bars and a grid for lining up a projector.

## Output display

A light and a word or two at the top say where the output is: *Output off*, *Starting…*, the display's name, or *Window*; its tooltip gives the size and frame rate. The dropdown picks:

| Choice | Output goes |
| --- | --- |
| Automatic | Full screen on an external display when one is plugged in; otherwise a window (default) |
| A display by name | Full screen on that display. The list marks the controls' own screen (*· this screen*), where the output can only be a window, and the built-in one (*· built-in*); the dropdown's tooltip gives the size and refresh rate |
| Window | Always a window |

When the output is in a window on the same screen as the controls, it sits behind them, also when the controls are full screen. Tick **On top** to put it in front.

## Quality

| Setting | What it does | Default |
| --- | --- | --- |
| Resolution | Match display, 540p, 720p, 1080p, 1440p or 4K. Lower runs cooler | 1080p |
| Render scale | 50% to 150%. Lower it if presets can't keep up; above 100% sharpens simple ones | 100% |
| Adaptive resolution | Heavy presets drop resolution instead of stuttering (only when the preset itself is slow: one held back by something else, such as a camera on the output, keeps its resolution). One that slows while the Mac is warm drops resolution all the same, but isn't marked heavy | On |
| FPS cap | 24, 30, 50, 60, 120 or Max. 30 halves the load | 60 |
| Warp detail | Light, Normal, Fine or Ultra: how finely presets warp the picture. Finer is smoother but uses more CPU | Normal |

## Monitors

| Setting | What it does | Default |
| --- | --- | --- |
| Half-rate Preview | Preview renders at half the output rate, to save power | On |
| Monitor fps | 15, 30 or 60: how often PREVIEW and PROGRAM refresh on the controls. The output isn't affected | 30 |
| Hover preview | Library thumbnails play live under the mouse | On |

## Library

- **Live checks**: keeps checking presets while something is live, giving way to the show (also in the **Check…** menu). Off gives the show the whole Mac (on for a new install).
- **Review N heavy presets…**: opens the heavy presets report (see [Checking presets](Checking-presets)).
- **Texture folders**: where presets find their pictures. Your library's packs and the texture pack inside the app are searched already. **+ Add texture folder…** adds another; × stops looking in one. A preset with a missing texture shows the slashed-picture mark, and its Info lists what's missing.

## App

| Setting | What it does | Default |
| --- | --- | --- |
| Animations | Smooth motion for buttons, menus and panels. The Mac's *Reduce motion* setting is followed too | On |
| Launch full screen | Opens the controls in full screen at launch. Leaving full screen later doesn't change it | Off |
| Typeface | Electrolize with Space Mono (DropDeck's own look), or System, the Mac's own fonts | Electrolize |
| Show welcome | Opens the welcome screen again |  |

## Updates

| Setting | What it does | Default |
| --- | --- | --- |
| Update alerts | Looks on GitHub for a newer DropDeck at start and every six hours. Off, DropDeck only looks when you press **Look now** | On |
| Look now | Looks at once |  |
| Update, Restart | **Update** downloads a newer version (as the pop-up's does); once it is ready, **Restart** installs it and opens DropDeck again |  |

Beside the version it says where things stand: *Not looked*, *Looking…*, *Latest version*, *0.9.1 available*, *Downloading 42%*, *Update ready*, *GitHub unreachable*, *Download failed* or *Download damaged*.

What an update does, step by step:

1. **Download.** The release's zip goes to `~/Library/Caches/DropDeck/Updates/`. Cancel stops it, even during the checks below (then nothing installs at quit), and quitting does too.
2. **Check.** It is kept only if its size and SHA-256 match what GitHub says, it holds just `DropDeck.app`, its signature checks out, and it says it is DropDeck and the version offered. Anything else is *Download damaged*, and nothing changes.
3. **Install, once DropDeck has quit.** A small helper, the new version's own, waits for DropDeck to close, keeps a copy of the old app in `Updates/previous/` (to go back, drag it to Applications), puts the new version inside the app, which stays where it is, and after **Restart** opens it. If it can't, the old app stays, and the next start says so.

## Full screen controls

The arrows at the right of the status bar, or **⌃⌘F**, fill the screen with the controls and back.

## Tips for a MacBook Air

The Air has no fan, so it slows down when it gets hot.

- Watch **HEAT** in the status bar. If it turns amber or red, lower the resolution (1080p or 720p) or set **FPS cap** to 30.
- Leave **Half-rate Preview**, **Adaptive resolution** and **Avoid heavy** on.
- Before a gig, stop the output and let DropDeck check the whole library, then set the speed filter to **Smooth only**, so nothing heavy or too slow plays.
