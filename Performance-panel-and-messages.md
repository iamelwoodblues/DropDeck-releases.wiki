The **Performance** panel has the live numbers behind the status bar: frame rate, stutters, frame times, CPU, memory, heat and the chip's temperature. Open it by clicking the engine light, FPS, FRAME, CPU or HEAT in the status bar; click again, press Esc or click elsewhere to close it.

## What it shows

| Readout | Meaning |
| --- | --- |
| Frame rate | Pictures per second the audience sees, against the target, with the output rate and the worst frame. Below the output rate, the preset itself is too slow |
| Stutters | Times the picture froze, in total and in the last minute. Five in a minute turn the status light yellow |
| Dropped frames | Output frames that missed their slot |
| Audio → output | The delay from sound in to picture out, inside the Mac. Your display adds its own |
| Frame times | Live, Preview and Mixer rows with frame time, worst, fps and size, against a budget line. Hover a row for its CPU and GPU parts |
| Output CPU / RAM, Controls CPU / RAM | What the output and the controls each use (100% = one core) |
| Heat | How hard the Mac works to stay cool. Hot means it slows down |
| Chip temperature | The average of the chip's sensors, the hottest now, the hottest since start, and the battery, with a graph of the last 5 minutes |
| Render size | The live preset's render size |
| Running for | How long the output has run, and how many restarts |
| Library | How many presets you have |
| Renderer | The graphics renderer, OpenGL and projectM versions |
| Recent events | Restarts and other events, newest first |

**Open logs** opens `~/Library/Logs/DropDeck/` in Finder. If the output restarted several times, the panel says it is in safe mode.

## Messages

Messages appear at the right of the status bar, taking turns and sliding in from below; a count shows how many are waiting. Each says what happened, then what to do: *Pad 3 is empty: load a picture in the Overlays tab.* Click the messages, or the list icon at the right, to see recent ones newest first, with repeats counted (×3). **Clear** empties the list; Esc or a click elsewhere closes it.

## Rolling numbers and words

Numbers, words and icons that change while you watch roll into place like a departures board or an old roller counter. Going up, digits roll downward; going down, they roll upward; higher digits lag a beat behind; and a number that changes all the time just keeps rolling, read a few times a second so you can follow it. Turn the console's animations off in **Setup › App › Animations**.
