**Layers** put a picture, an animated GIF, text or a camera over the visuals, always on or now and then. **Pads** pop a picture on screen when fired and let the preset melt it away. Both are set up in the side panel's **Overlays** tab; pads fire from **PADS & FX**. Preview never shows layers or pads.

## Adding and ordering layers

**+ Add** adds a layer: **Image / GIF…** (a PNG or JPEG, transparency kept, or an animated GIF up to 8192 pixels a side), **Text** or **Camera**. **ON** / **OFF** beside it shows or hides every layer; pads still fire.

The **Layers** list numbers each layer and shows its kind (IMG, GIF, T or CAM). Its tick shows or hides a layer, the arrows move it, and × deletes it. The layer lowest in the list draws last, on top of the others.

The first 300 frames of a GIF play. All the GIFs on layers and pads share 768 MB of memory, with every pad's loaded ahead so it fires at once. While they fit, each is up to 1024 pixels a side; past that, the ones that take the most are made smaller until all of them do, and grow back when others are taken off. If a GIF looks soft, use a shorter one, or fewer.

Click a layer to edit it. While it is selected in the Overlays tab and the output is on, PROGRAM outlines it: drag it there to move it, and pinch to resize it.

## Firing and loading pads

Click one of the eight pads to fire it: its picture pops on screen, stays crisp for its **Hold**, then melts away. Click an empty pad to open it in the Overlays tab, with **Load image / GIF…**, **Use text** and **Use camera**. Right-click a pad for **Edit…**, **Image…**, **Text**, **Use camera**, **Repeat every …** or **Stop repeating**, and **Clear**.

A pad opens in the Overlays tab's editor, with **FIRE** to try it live, **Image…**, **Text** and **Camera** to change it, and **Clear**. A camera pad's tile shows what the camera sees.

## The overlay editor

The editor runs from **List colour** through what it shows, **Showing**, **Placement** and **Look** to **Motion**. A double-click puts a slider back to its default.

<img src="images/overlays-tab.jpg" width="372" alt="The Overlays tab with a text layer selected: the layers, List colour, the text and its settings, and Showing">

- **List colour** marks it in the lists with one of eight colours, or **None**. The picture doesn't change.
- A picture has a **Name**; on a layer, **Replace image…** swaps it. The old picture, or the text as it was, stays on the output until the new one is ready.
- A picture whose file is missing, damaged or not a picture shows a warning sign on its pad or its row in the list, and a message names the file. Put the file back, or plug in the drive it is on, and it shows within a few seconds.
- Text has its words, a font, **Colour**, **Outline**, **Shadow**, **Outline width** (0 to 24 px) and **Left**, **Centre** or **Right**. Any script can be typed: letters the font lacks come from another font on the Mac, and emoji keep their colours. A line longer than about 70 letters wraps.
- A camera has the settings in [Cameras](#cameras).

**Duplicate** copies a layer (*Logo copy*).

## Showing and Repeat

A layer is **Always on** or **Repeating**, shown for a moment every so often. A pad shows when fired, and every so often if **Repeating** is ticked under **Repeat**.

| Setting | What it does |
| --- | --- |
| Hold | How long it stays crisp before it melts. 0 to 20 s; default 0.25 s on a pad, 3 s on a layer. |
| On top | With *On top + melt*: the share of the hold the crisp copy shows. |
| Fade | How long the crisp copy takes to fade. 0.1 to 4 s; default 0.7 s. |
| Grow | Zooms it up a little while it shows. 0 to 1; default 0.3. |
| Every | How often it repeats. 10 s to 1 hour; default 5 min. |

Type a time in **Every** too: *5* is five minutes, and *90 s* and *2:30* work. The line under it says when it shows next, or *Waiting* while the output is off; a pad shows the countdown on its tile. **Show now** shows a repeating layer at once, and firing a pad by hand does the same: both restart the count.

## Placement and Motion

| Setting | What it does |
| --- | --- |
| Across, Down, Size, Rotation | Where it sits, its height as a share of the screen's, and its turn (±180°). |
| Quick spots | The centre, a corner, or **Fill screen**. |
| Motion | How it moves; default *Still*. **Amount** sets how far, for motions that stay in place. |
| Rate | Cycles per bar, so it follows the tempo. ⅛ to 4; default 1. |
| Motion area | For motions that travel (Float, Bounce, Orbit, Wander, Ricochet): **Area width** and **Area height**, 0 to 200%, default 20%; or **Whole screen**, **Half screen**, **Small**. Drag the dashed outline's corners on PROGRAM. |
| Beat bump | Punches its size on every beat. 0 to 1; default 0. |

## Look and blends

| Setting | What it does |
| --- | --- |
| Opacity | How solid it is. A layer with *Melt only* reads **Melt** here. |
| Blend | How it mixes with the preset (below). |
| Melt | How strongly it melts in; 0 keeps it on top. Default 0.7 on a pad, 0 on a layer. |
| Preset colours | Melts it in with the live preset's colours, so a white logo doesn't whiten the picture. |
| Corners, Feather | Round the corners and soften the edge of a picture or camera. |
| Outline, Outline colour | A line round a picture's shape, so it stands out from busy colours. |

A melting layer is drawn into the preset's own picture, so the preset's motion carries and smears it.

![One logo over the same preset in each of the ten blends, labelled](images/blends.jpg)

| Blend | What it does |
| --- | --- |
| Normal | On top, as it is |
| Add | Brightens: black disappears, colours glow |
| Screen | Like Add, without blowing out to white |
| Multiply | Tints and darkens; white changes nothing |
| Overlay | Boosts contrast |
| Difference | White inverts, black changes nothing |
| Invert | Inverts the colours inside the shape |
| Cut-out | Black outside the shape, the preset inside |
| Melt only | Melted in, warped and smeared by the preset |
| On top + melt | On top and melting in at once |

Overlay, Difference and Cut-out work on top only, and melt in as Normal.

## Cameras

A camera layer or pad shows a camera built into the Mac or plugged in, an iPhone through Continuity Camera, or a capture card. Placement, Look, Motion, dragging on PROGRAM, MIDI and the phone's Pads tab work on it as on any picture.

### Adding a camera

**+ Add › Camera** adds a camera layer, and **Use camera** puts one on a pad. Both start on the Mac's default camera; the editor's dropdown picks another. A new camera layer starts hidden, with a small live picture in the editor for framing it: tick it in the list to put it live.

### Mirror, Flip and Square

**Mirror** flips the picture left to right, and **Flip** turns it upside down. **Square** crops it to its middle; with **Corners** all the way up, it is a circle.

### Colour and Effects

- **Brightness**, **Contrast**, **Saturation** and **Hue** (turns every colour round the colour wheel, ±180°).
- **Invert**, **Black and white** and **Sepia**, which wins over Black and white.
- **Threshold** makes every pixel black or white at its **Level**; **Preset colours** gives the white the live preset's colour. With Invert as well, the picture is black marks on white.
- **Posterise** flattens it to a few colours (**Steps**, 2 to 8). **Pixelate** and **Edges** are sliders, off at 0.
- **Reset picture** puts the colours and effects back. Mirror, Flip and Square stay.

Effects belong to the layer or pad, so two layers can show one camera two ways.

### Remove background

**Remove background** keeps the people and cuts out what is behind them; with nobody in view, the layer is empty. While it is on, the picture runs a frame or two behind the camera. **Shrink / grow** pulls the person's edge in or pushes it out, and **Soften** fades it.

### When a camera is on

A camera is on while a visible layer or any pad uses it, so a pad fires with no delay, and while the editor shows it; otherwise its light is off. The output opens the cameras, so with the output off the picture says *Output off*. For *Not allowed* or *Not connected*, see [Troubleshooting](Troubleshooting).
