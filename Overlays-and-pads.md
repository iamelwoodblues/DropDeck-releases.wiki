**Layers** put a logo, image, animated GIF, text or a live camera over the visuals, always on or repeating now and then. **Pads** pop a picture on screen when you fire them and let the preset melt it away. Both are set up in the side panel's **Overlays** tab; pads are fired from **PADS & FX** at the top of the panel.

## Layers

- **+ Add** opens a menu: **Image / GIF…** adds a PNG or JPEG (transparency works) or an animated GIF (one larger than 8192 pixels a side isn't loaded), **Text** adds a text layer (it starts as DROPDECK) and **Camera** adds a live camera (see [Cameras](#cameras)).
- **ON / OFF** at the top of the Overlays tab shows or hides every layer at once. Pads still work.

The **Layers** list shows each layer with its kind (IMG, GIF, T or CAM), a tick box that shows or hides it, move up and down, and delete. The top of the list draws last, so it sits on top. Click a layer to edit it. On PROGRAM, drag a layer to move it and pinch to resize it.

## Editing a layer or a pad

The editor runs in the order you think of it: its colour in the lists, what it is, when it shows, where it sits, how it looks, how it moves.

| Part | Settings |
| --- | --- |
| List colour | At the top: one of eight colours, or **None**. It marks the layer or pad in the lists and doesn't change the picture |
| What it is | **Name**, for pictures and cameras (a text layer is named by its words). For text: the words, the font (**System font** or any font on the Mac), **Colour**, **Outline**, **Shadow**, **Outline width**, and **Left**, **Centre** or **Right**. For a picture: **Replace image…**. For a camera: the camera, a small live picture of it (with its effects), **Mirror**, **Flip**, the colour sliders and the effects (see [Cameras](#cameras)) |
| Showing | A layer is **Always on** or **Repeating** (shown for a moment every so often). A repeating layer has **Hold**, **Fade**, **Grow** and **Every**, and **Show now** to show it once and restart the count. A pad has **Hold**, **Fade** and **Grow** (and **On top**, with *On top + melt*), then its **Repeat** |
| Placement | **Across**, **Down**, **Size** (height as a share of the screen) and **Rotation**, with quick spots: Centre, Top left, Top right, Bottom left, Bottom right, Fill screen |
| Look | **Opacity** (it reads **Melt** with *Melt only*), **Blend**, **Melt** strength, **Preset colours** (for what melts in), then for pictures only **Corners**, **Feather**, **Outline** and **Outline colour** |
| Motion | A motion and its **Rate** (cycles per bar, so it follows the BPM). Motions that stay put have an **Amount**; the travelling ones (Float, Bounce, Orbit, Wander, Ricochet) have a **Motion area** instead: **Area width**, **Area height**, **Whole screen**, **Half screen**, **Small**, or drag the dashed box's corners on PROGRAM. Then **Beat bump**, a size punch on every beat |

**Duplicate** (layers only) makes a copy ("Logo copy").

## Blends

The pictures show the same logo over a preset on PROGRAM, in each blend.

| Blend | Effect | On PROGRAM |
| --- | --- | --- |
| Normal | Drawn on top, as is | <img src="images/blend-normal.jpg" width="200" alt="The logo with Normal"> |
| Add | Brightens: black disappears and colours glow | <img src="images/blend-add.jpg" width="200" alt="The logo with Add"> |
| Screen | Like Add, but never blows out to white | <img src="images/blend-screen.jpg" width="200" alt="The logo with Screen"> |
| Multiply | Tints and darkens; white has no effect | <img src="images/blend-multiply.jpg" width="200" alt="The logo with Multiply"> |
| Overlay | Boosts contrast: light parts lighten, dark parts darken | <img src="images/blend-overlay.jpg" width="200" alt="The logo with Overlay"> |
| Difference | Subtracts colours: white inverts, black changes nothing | <img src="images/blend-difference.jpg" width="200" alt="The logo with Difference"> |
| Invert | Inverts the colours inside the layer's shape | <img src="images/blend-invert.jpg" width="200" alt="The logo with Invert"> |
| Cut-out | Black outside the layer's shape; the preset plays inside it | <img src="images/blend-cutout.jpg" width="200" alt="The logo with Cut-out"> |
| Melt only | Melted into the preset, whose motion warps and smears it | <img src="images/blend-feed.jpg" width="200" alt="The logo with Melt only"> |
| On top + melt | On top and melting in at once | <img src="images/blend-normalfeed.jpg" width="200" alt="The logo with On top + melt"> |

**Melt** is DropDeck's own trick: the layer is drawn into the preset's feedback picture, so the preset's own motion carries and smears it. **Preset colours** melts the layer in using the live preset's colours, so a white logo doesn't white out the picture. Some blends work on top only and melt in as Normal; the editor says so. **Outline** draws a line around the shape so it stands out from busy or matching colours.

## Motions

Still, Pulse, Spin, Float, Bounce, Wobble, Orbit, Beat blink, Wander and Ricochet.

## Pads

There are eight pads. Click a pad to fire it: its picture pops on screen, stays crisp for its **Hold** (up to 20 seconds), then the preset melts it away as it lets go. Click an empty pad to load a picture, text or a camera.

| Pad setting | What it does |
| --- | --- |
| Hold | How long it stays crisp on top before it starts to melt |
| On top | With *On top + melt*: the share of the hold the crisp top copy shows, while it melts in for the whole hold |
| Fade | How long the crisp copy takes to fade away |
| Grow | Zooms it up a little while it shows |
| Melt (in Look) | How strongly it melts into the preset; 0 = on top only |

The pad editor has **FIRE** to try it on the output, **Image…**, **Text** and **Camera** to change what it shows (new text pads start as DROP!), and **Clear** to empty it. A camera pad's tile shows what the camera sees now.

**Repeat.** Tick **Repeating** and set **Every** to fire a pad on a timer: a slider from 10 seconds to an hour, or one of 30 s, 1, 2, 5, 10, 15 and 30 min. Type a time too: 5 means five minutes, 90 s, or 2:30; double-click the slider to put it back to 5 min. The line under it says *Every 5 min · next in 1:20*; *Waiting* while the output is off, when repeats wait; or *Load an image, text or a camera first.* on an empty pad. A countdown shows on the pad (⟳ 1:20), and firing it by hand restarts the count. A repeating layer's **Every** works the same way.

Right-click a pad in PADS & FX for **Edit…**, **Image…**, **Text**, **Use camera**, **Repeat every …** / **Stop repeating**, and **Clear**.

## Cameras

A camera can be the picture of a layer or a pad: a webcam, an iPhone (Continuity Camera) or a capture card. It is drawn like any other picture, so Placement, Look (Blend, Melt, Preset colours, Outline), Motion, colour, dragging and pinching on PROGRAM, the MIDI actions for overlays and pads, and the phone's Pads tab all work on it. A pad on the phone shows the camera's name.

- **Adding one.** **+ Add › Camera** adds a layer, and **Camera** (or **Use camera**) on a pad puts one on the pad. They start on the Mac's default camera; the dropdown in the editor picks another.
- **A new camera layer starts hidden.** The editor shows a small live picture of it, so you can frame it (Placement) before you tick it in the list to put it live. Preview never shows layers.
- **Mirror** flips the picture left to right and **Flip** turns it upside down.
- **Colour.** **Brightness**, **Contrast**, **Saturation** (all the way down is grey) and **Hue** (turns every colour round the colour wheel, in degrees). Double-click a slider to put it back.
- **Effects.** Tick boxes for **Invert** (light for dark, every colour for its opposite), **Black and white** and **Sepia** (brown, like an old photograph; it wins if both are on), then **Threshold** (every pixel black or white, with a **Level** slider for how bright a pixel must be to turn white, and a **Preset colours** tick that makes the white take the live preset's main colour instead, so the picture follows the preset as it changes; with no colour known it stays white) and **Posterise** (a few flat steps of colour, with **Steps** for how many, 2 to 8). **Pixelate** breaks the picture into blocks and **Edges** draws the outlines in it; both are sliders, and 0 is off. **Reset picture** puts the colour sliders and every effect back to none (Mirror and Flip stay).
- **The order they apply in.** Mirror, Flip and Pixelate decide where each pixel looks; Edges blends towards an outline drawing; then Brightness, Contrast, Saturation and Hue; then Black and white or Sepia; then Threshold, Posterise and, last, Invert. So Threshold then Invert gives a bright picture black marks on white. The threshold's colour is the very last step: it multiplies the black and white result, so the light side (the dark side, when Invert is on) takes the colour and the other side stays black.
- **Square** crops the picture to its middle square. With **Corners** all the way up (in Look) that makes a circle.
- **Remove background** keeps just the person and cuts out what is behind them, using the Mac's own person finder (Vision). The picture and its mask are always shown together, so nothing trails behind you; the cost is that the layer runs a moment (about a frame or two) behind the camera while it is on. With nobody in view there is nothing to show, so the layer is empty. It finds people, not objects. It works only while something asks for it: a visible layer with it ticked, the editor looking at that layer, or any pad with it ticked (a pad keeps it running so it can fire at once). The first picture after ticking it takes about a second while the Mac loads its model; after that it takes about 10 to 15 milliseconds a picture. Two sliders appear under the tick: **Shrink / grow** pulls the edge of the person in (below the middle) or pushes it out (above it), by up to about 4% of the picture's height, and **Soften** fades the edge over up to about 6% of it. Both are per layer or pad, so two layers on one camera can cut it differently.
- **Everywhere it is drawn.** The effects belong to the layer or pad, so a pad that melts into the preset melts the effect version, and two layers can use the same camera with different looks. The editor's small picture and a pad's tile show the effects too.
- **When it runs.** A camera is open while a visible layer uses it (with the Overlays tab's ON), while any pad uses it (so a pad fires with no start-up delay), and while the editor is looking at it. Otherwise it is closed and its light goes off.
- **Allowing it.** The first time you use one, macOS asks to let DropDeck use the camera. If it was refused, the picture says *Not allowed* and the status bar says *The camera isn't allowed: turn on DropDeck in System Settings › Privacy & Security › Camera.*
- **Unplugging.** A camera that is unplugged shows nothing, in the layer, the pad and the editor (*Not connected*), and DropDeck says so. Plug it back in and it comes back by itself (the layer remembers which camera it wants, by the id the Mac gives it).
- **The output has to be on.** The cameras are opened by the output, so the editor's picture says *Output off* while the output is stopped.

## Pad and layer colours

Each pad or layer can be marked with a **List colour** of its own so you can find it quickly. Pads use Violet, Magenta, Cyan, Mint, Acid, Amber, Ember and Blue; layers use Orchid, Rose, Ice, Teal, Jade, Gold, Coral and Steel; **None** takes it off. The colour marks it in the lists only.

## What the audience doesn't see

Preview never shows overlays, pads, strobe or blackout: only PROGRAM does.
