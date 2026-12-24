The **Performance** panel, opened from the status bar, shows how the output is running: its frame rate, stutters, frame times, the Mac's load and its heat. Messages, at the right of the status bar, say what DropDeck did and what to do next.

<img src="images/performance.jpg" width="443" alt="The Performance panel: the frame rate and its chart, stutters, dropped frames, the audio delay and the frame time chart">

## Opening the Performance panel

Click the engine light, FPS, FRAME, CPU or HEAT in the status bar, or reach the engine light with Tab and press Space. The panel opens above them; press Esc or click anywhere else to close it. On the phone, the **Performance** tab shows the main numbers (see [Phone remote](Phone-remote)).

## What the Performance panel shows

From top to bottom:

| Readout | What it shows |
| --- | --- |
| Frame rate | The pictures a second the audience sees, green at or near the target and amber below it. Beside it: the target, the output's own rate and the slowest frame. When the frame rate is below the output's rate, the output is ready but the presets can't draw new pictures that fast. The chart under it follows the frame rate against a line at the target |
| Stutters | How many times the picture froze, in all and in the last minute. Five in a minute turn it amber and keep the engine light yellow |
| Dropped frames | Output frames that missed their turn on the display |
| Audio → output | The delay from sound in to picture out, inside the Mac. The display adds its own; **Sync offset** in the Audio tab makes up for it |
| Frame time | A chart of the slowest output frame, against a line at the time one frame has at the target rate. A peak above the line is a frame that came late, seen as a stutter |
| Frame times | A chart of the time the Live and Preview presets take together for each frame, against the same line; keep it under the line for smooth motion. Under it, a table: *Live* and *Preview* with their frame time, worst frame, frames a second and size at their render scale, and *Mixer*, the time to mix them with the layers and FX. Hover a time for its CPU and GPU parts |
| Output CPU / RAM, Controls CPU / RAM | What the output and the controls each use. 100% CPU is one core |
| Heat | *Normal*, *Warm*, *Hot* or *Too hot*: how hard the Mac works to stay cool. From *Hot* it slows itself down |
| Chip temperature | The average of the chip's sensors, then *Hottest sensor*, *Peak* (the hottest since DropDeck started) and *Battery*, where the Mac reports them, and a chart of the last five minutes |
| Render size | The size the output draws at, set by **Resolution** in Setup |
| Running for | How long the output has run, and how many times it restarted |
| Library | How many presets you have |
| Renderer | The graphics chip, its OpenGL version and the projectM version |
| Recent events | The last 40 entries of the log, newest first, coloured by how serious they are |

**Open logs** opens the log folder in Finder (see [Log files](Files-data-and-logs#log-files)). After several restarts in a row, a notice says the output is in safe mode (see [Crashes and recovery](Troubleshooting#crashes-and-recovery)).

## Status bar messages

Messages appear at the right of the status bar, one after another; a count shows how many are waiting. Each says what happened, then what to do: *Pad 3 is empty: load a picture in the Overlays tab.* Numbers and technical detail go to the logs instead.

Click the messages, or the list icon beside them, to see the recent ones, newest first, with repeats counted (×3). **Clear** empties the list. Esc or a click elsewhere closes it.
