DropDeck can drive a rig of LED tubes over Art-Net, from the Mac's network port to the lighting box, which sends to the tubes by radio. It is built for **RZ360** tubes: 24 **cells** of red, green and blue each, 72 channels a tube, four tubes to a universe. The tubes follow the show: each reads a strip of the picture, or shows the preset's colours. Eight **Light FX** buttons play effects on the tubes (strobes, colour bumps, a chase and more).

## The Lights tab

With no tubes it shows an empty state and **Open lights…**. With tubes it shows what the tubes are doing in words that roll (*Following picture* or *Following colours*, *Awaiting picture*, *Background state*, *Fading…*, *Faded · Background state* or *Faded · black*, *Light FX: Chase* or *Light FX: Chase and 2 more*, *Lights off*, *Test: Cell walk*, *Lights stopped*) with **Stop lights** at the right and, unless the lights are stopped, the box's state under them (*Box answering*, *Looking for the box…*), the **Rig** as upright columns of cells in the colour each is being told, **Fade lights** and **Background state** (toggles: lit while on), **Follows**, **Brightness** and **Open lights…**. Clicking the tubes opens the window too.

The status bar's **LIGHTS** chip is green while the box answers; dark with no tubes, no port chosen or the lights stopped; and amber otherwise. A click opens the window, a right-click (once there are tubes) has **Stop lights** (or **Start lights**), and the status bar says so once when the box starts answering.

**Stop lights** is the master switch: DropDeck sends the tubes black, then nothing at all, and draws no picture for them, so the lighting box (or another desk) has them to itself. Light FX that were on are cleared, and tests don't run. **Start lights** drives them again. It is in the Lights tab, the Lights window's header, the LIGHTS chip's right-click menu, the phone's Lights tab (which asks before stopping), and on MIDI (*Toggle lights*), and it is kept between launches: lights stopped when DropDeck quits are still stopped when it starts, and nothing at all is sent to them. **Lights off** is different: DropDeck keeps driving the tubes, dark. Lights off and Fade lights are not kept, so the tubes always start up lit; the Background state is kept.

## Opening the Lights window

The window covers the console, so DropDeck asks first, every time (*Open Lights*): **Stop output** (at the far left, in red), **Cancel**, or **Keep running**, the default (Return presses it). With the output off it opens at once. Behind it the output, Auto, MIDI and the phone keep working. Esc or **Done** shuts it, and ends any test.

Its header shows the box's light and words (*Box answering · sending 40 a second · Universe 1, 2*), **Stop lights** and × to close the window. Under it, always there, are a small PROGRAM picture, the tubes, and the controls that matter while you work: **Follows**, **Brightness**, **Fade lights**, **Background state** and **Lights off** (which puts every tube out until you switch it back; what was latched in Light FX does not come back with it), with a line that says what the window is doing to the lights. Click a tube to select it; while the window is open, the arrow keys nudge the selected tube. A list of pages is down the left: **Rig**, **Look**, **Light FX**, **Background & fade**, **Tuning**, **Test** and **Connection**. The small picture is what the tubes read, as the audience sees it but without the overlays, pads, logos, text or cameras; the thin lines over it are the strips the tubes read, each with its tube's ID.

![The Lights window on its Rig page: the small PROGRAM picture with the strips the tubes read, the tubes, and the room seen from above](images/lights-window.jpg)

## Rig

- **Tubes.** One row for each tube standing in the room: a tick that mutes it (a muted tube stays dark), its ID as set on the tube, a chip in the colour it shows, its name, which universe and channels it takes (*U1 · 1–72*), and × to remove it. **Add** takes the lowest ID that is free (0 to 63). Two tubes can't share an ID.
- **Tube ID n.** The selected tube's name, its **ID** (only free IDs are offered), its **Colour order** and **Cell 1**, each *Rig* or its own, **Brightness** (turns that tube down, 0% to 100%), its **Picture strip** (*Room*, or *By hand*, with a **Position** slider to set it yourself), **Identify** (flashes it white) and **Mute**.
- **Room.** The tubes seen from above, with the screen as a red line along the top. Drag a tube to move it; the arrow keys nudge the selected one (Shift for a bigger step). **Shape** (*Scatter*, *Row*, *Arc*, *Circle* and *Corners*) arranges them all, and they glide into place; while a Sweep or Ripple plays, a thin line or ring shows where it is.

## Look

**Follows** decides what the tubes show.

- **Picture.** Each tube reads a vertical strip of the picture, its cells from the floor up: the bottom of the picture is the bottom of the tube. **Strips** says which strip: *Across* by the tube's place from the left of the room to the right, or *Around* by its angle round the middle of the room, from the screen's end and clockwise, so the picture wraps round it. A tube's strip can be set by hand on the Rig page. **Width** (on the Tuning page) is how wide a strip is (2% to 50% of the picture). **Blend** says how a tube turns its strip into colours: **Block size**, **Colour threshold** and **Colour pick** (see Tuning for what each does). The picture is the program mix with your Display settings and picture FX (mirror, hue, invert, prism) and the downbeat flash, without the overlays, pads, logos, text and cameras. It is not the master: the tubes have their own fade.
- **Colours.** The live preset's main colours (the pooled colour tags), each at full brightness, held still: when the next preset goes live the tubes ease into its colours over a second. **Spread** says how they lie: *Per tube* (each tube one colour, the next tube the next), *Along tubes* (every tube shows all of them, from the floor up) or *Across rig* (they run on from tube to tube, each tube a stretch of them). **Edges** (not for Per tube) is *Hard*, a clean line where two colours meet, or *Soft*, a blend from one into the next. **Order** (not for Along tubes) is the way they go round the room: *Across* or *Around*, as the strips are. While no preset is live the tubes keep the last colours known; with none ever known they are dark. To step through the colours on the beat, as this look once did, play **Colour pulse** from Light FX.

The picture's **Strobe** FX also strobes the tubes, from the beat clock rather than the picture, which at a few dozen frames a second would miss flashes; it never goes past the **Flash limit**.

## Light FX

Sixteen buttons that play effects on the tubes, on the **Light FX** page of the side panel's top half (shown once a rig is set up; folded, the rail shows them under the pads and FX), in a cold white look with a face of LED cells that lights in the colour the button sends. They play like the FX buttons: **tap** to latch, **hold** for a moment, **right-click** to set one up (a right-click never switches one on). This page shows the eight as they are in Pads and FX; click one to set it up in the form beside it. Each button is **Absolute** or **Relative** (*Blend*). Absolute, to begin with, owns the tubes it plays on: they show the effect exactly as it is set, its colours and its dark moments, whatever the picture is doing (so a chase is a light running across dark tubes); its Level fades between the picture and the effect. Relative plays over the picture: the effects that light part of the rig (Sparkle, Twinkle, Scatter, the strobes, Chase, Rise, Fall, Bounce, Build, Sweep, Ripple, Stripes, Riser and the meters) lie over it, their lights at their own colour and Level whatever is under them (a white sparkle is white over dark blue, not a brighter blue), and between them the picture plays on. The ones that colour every tube at once (Colour bump, Split, Flood, Pulse, Colour pulse) tint the picture's own light instead (white brightens it, up to twice as bright), and so does Breathe wherever it reaches. **Dim show** darkens the picture around the effect. Kill and Stutter darken whatever is under them either way. With *Preset colours*, every colour is lit at full brightness, so a dark preset still gives a strong colour and Level alone sets how bright it is (a preset colour too dark to have a colour of its own is white). A sparkle glints at full for half a step, or an update if that is longer, before it fades.

![The Light FX page: Bounce and Pulse playing, and Bounce's settings beside them](images/lights-light-fx.jpg)

**Every button that is on plays**, laid over one another in the order they went on, the last pressed on top: a Random strobe pressed over a latched Colour bump flashes over its colour, and a Kill pressed last darkens everything under it. They play over the live look and the Background state; a fade to black takes them down with everything else, and **Lights off** covers them and clears what was latched (a button pressed while Lights off is on is not kept for later).

A button's face lights in the colour it is sending now, and glows in it; a dark effect (Kill, Stutter) goes black with a bright edge; a button set to start on the beat or the bar pulses its edge while it waits.

The starting set: **Random strobe** (random tubes flash on the beat), **Colour bump** (every tube takes a colour, the next each time it goes on), **Kill** (everything dark while it is on), **Sparkle**, **Chase** (a light runs from tube to tube, in the order the tubes read the picture: across the room, or round it with *Around*), **Rise** (a band climbs every tube from the floor), **Split** (two halves of the room in two colours, trading places on every step at its rate; with the preset's colours the pair moves on through them, a one-colour preset gets a second that stands apart from it, and when the same colour is chosen for both one half is dark) and **Riser** (flashes that speed up while it is held; let go on the drop). The second eight start as **Pulse**, **Breathe**, **Bounce**, **Sweep**, **Ripple**, **Twinkle**, **Level meter** and **Analyser** (a settings file from before there were sixteen gives its new buttons effects not on a button yet). Every effect is a choice for **Effect**, so any of the sixteen buttons can play any of them; the fifteen not in the first eight: **Twinkle** (cells glow and fade softly at random: a gentle sparkle), **Level meter** (every tube lit from the floor as loud as the music is, in the console's meter colours: a mint body and an orange top, both changeable) and **Analyser** (each tube shows its own band of the music, the lowest on the first tube in the order the tubes read the picture); both have a Rise time, a Fall time and Auto gain, and **Sweep** (a line across the room), **Ripple** (a ring from the middle), **Flood** (every tube takes one colour and holds it), **Pulse** (every tube swells on the beat and falls away), **Breathe** (every tube swells gently in and out, a breath every two bars to begin with and eased at both ends: the *Whole tube* together, or reaching *From floor*, *From top* or *From middle* out to both ends, or *Alternating*, every other tube from the opposite end; with the preset's colours each breath brings the next, changing at the bottom of the breath where it is dark; with *Tubes* split into groups and *Groups* set to *Cascade* the breath travels round the room, from the middle of the room out with *In/out*), **Colour pulse** (every tube steps to the next colour on the beat, each a step round the colours from its neighbour in the order the tubes read the picture, easing in and pulsing as it changes; with the preset's colours this is what the Colours look used to do), **Stutter** (the look is chopped dark and back on the beat), **Bounce** (a band bounces up and down every tube), **Fall** (a band falls from the top), **Build** (every tube fills from the floor to the top, then starts again), **Stripes** (bands of two colours run along the tubes) and **Scatter** (solid blocks of light pop up at random).

Everything random in an effect (which tubes flash, where the sparkles and blocks are, which half is chosen) has a **new seed every time the button goes on**, so no two presses play the same.

Each button's form, from the top:

- **Effect** and **Colour**: one row of chips, the *preset's colours* (the chip with the rainbow dot), the *Rainbow* (the chip of bands), the twelve light colours, or white; Split, Stripes and the meters also have a **Second colour** (a meter's loud top).
  - **Preset colours** step through the live preset's colours, each taken once: a colour the tubes would show as one already there (red beside orange, two blues) is left out, so every step is a different colour.
  - Wherever a second or third colour shows beside the first (the *Second colour* on *Preset colours*, and groups playing *Together*, or a Flood's groups), it is never like the first. A preset with too few colours has the rest made up: the light colour furthest round the colour wheel from those already showing. A Split on a one-colour preset has its other half in a colour of its own (only the same colour chosen for both leaves it dark). With a colour of your own first and *Preset colours* second, the second skips the preset's colours that are like yours.
  - **Rainbow** steps round the twelve light colours, a colour on from the last wherever the preset's colours would step: each press of a Colour bump, each beat of a Pulse, each lap of a Chase. Groups playing *Together* start a third or a quarter of the way round from one another, a Split's halves are across the wheel from each other, and a sparkle or a scatter picks colours from all of it. On the meters it grades the tube from the floor up: pink at the floor through blue and green to red at the top (as the body, it runs up to the loud top; as both colours, the whole rainbow).
- **Tubes**: *All*, *Odd/even*, *Left/right*, *Front/back* (the screen is the front), *In/out*, *Thirds*, *Quarters*, *Every third*, *Every fourth*, *Pairs*, *Random half* (a different half every step) or *Chosen* (a chip for each tube). **Groups** says how the groups play: *Take turns* (one group a step), *Cascade* (all of them, each a share of a cycle behind the one before) or *Together* (all at once, each group in a colour of its own).
- **Motion** (only what the effect has): **Rate** (from one every eight beats to 32 a beat, a slider that stops at each; a strobe still never goes past the Flash limit, and a Riser's rate is how fast it builds), **Flash limit** (on a strobe's page and in its menu: the same Flash limit as on the Tuning page, here because it decides how fast a strobe can go), **Size** (how wide the band, line, ring, tail or blocks are), **Direction** (*Forward*, *Reverse*, *Back/forth*, and for the effects that move along the tubes *Alternating*: every other tube the opposite way, one climbing while its neighbour falls; for the effects that fill a tube from a place, the meters and Breathe, *From floor*, *From top* or *From middle*, and for Breathe also *Whole tube* and *Alternating*), **Edge** and **Density** (how much of the rig flashes at once, or how many cells sparkle). The meters have **Rise time** (0 to 1000 ms: how slowly the levels climb when the music gets louder), **Fall time** (0 to 3000 ms: how slowly they fall when it gets quieter; in either time they come 95% of the way, and 0 follows the music as the console's meters do) and **Auto gain** (lifts quiet music so the levels still fill the tubes: the loudest the music has been lately reaches 90% of a tube, never lifted more than three times so the hum of a quiet room stays low; it forgets over some seconds, so a quiet part of a song is lifted in its turn, and it never turns loud music down; the Analyser lifts all its bands together by its loudest, so their shape stays). **Edge** is how hard the edges are. Soft fades the effect into the show, which can look grey or brown over a colourful picture; hard is all or nothing, so a colour stays a colour and covers more of the cells. Bands, lines, rings and stripes begin hard; flashes and swells begin as they fall away. On a Chase, Edge is how far its tail fades: hard lights the whole tail, as long as Size makes it. With the tubes split into groups, a Chase runs along each group's own tubes (and on *Chosen* tubes it steps from one chosen tube to the next).
- **Cover**: **Blend** (*Absolute* or *Relative*; for the effects with a colour, so not Kill or Stutter), **Level** (how strongly the effect covers the show; also a MIDI fader), **Dim show** (darkens the show wherever the effect doesn't cover it, so the effect stands out; with *Relative*, or on Kill and Stutter; 0% to begin with), **Fade in** and **Fade out** (up to 4 seconds each).
- **Play**: **Mode** (*Tap/hold*, *Toggle*, *Hold*, or *One shot*: every press plays it for its Length, from the start again if it is already playing, and letting go does nothing), **Length** (*Until off*, or a number of *Beats*, *Bars*, *Phrases* or *Seconds* on a slider that stops at each, after which the button switches itself off; a phrase is as many bars as Bars / phrase in the Audio tab; a One shot has no *Until off*, and plays a bar to begin with) and **Start** (*Now*, *Beat* or *Bar*: the button waits for the next one, and takes its beat from there; pressed a moment late, up to 0.12 s or a quarter of a beat after one, it starts on the one just gone).
- **MIDI**: a **Button** row and a **Level fader** row, each with **Learn** and what it is mapped to (*Mapped to …*, or *Unmapped*). The same actions are in the Control tab under *Lights*.

**BREAKDOWN and DROP** each have a light effect of their own, under the eight on the Light FX page: click one to set it up with the same form (with **With BREAKDOWN** or **With DROP** to switch it on, and no *Mode*, *Length* or MIDI: its moment decides when it plays). They play only with their moment, never from the buttons, and the buttons never play them; a switched-off one is drawn dim and reads *None*. They start as a Twinkle for BREAKDOWN and a Random strobe for DROP, switched off. See [BREAKDOWN and DROP](Preview-and-PROGRAM#breakdown-and-drop).

The Light FX effects always play cell by cell: **Block size** (on the Look page) only changes how the picture is read.

**Right-click** a Light FX button, in Pads and FX or here, for a short menu: the effects as a list, the colour row, Rate (and the Flash limit, for a strobe), Level, Absolute or Relative, how it plays (with the Length, for a One shot) and **More settings…**, which opens the button's page. An effect that flashes (Random strobe, Riser, Stutter) carries the strobe warning and never goes past the **Flash limit**; Pulse and Breathe never go past it either. A strobe that would go past it plays at the fastest rate under the limit that still lands on the beat (4 a beat at 120 BPM with a limit of 10 is 4; 24 a beat is 4 too, never slower than a slower rate), and the warning says what it plays at at the tempo now. The Riser, which speeds up as it is held, is held just under it. A strobe also never goes faster than the tubes can show, one update lit and one dark: 20 flashes a second at 40 updates a second. A fast strobe is cut crisp, at full for an update and dark before the next; a slower one holds for 45 ms and falls away. Every flash of a Random strobe lights at least one tube.

A button is held for as long as the mouse button stays down, however long and wherever the pointer drifts.

**Groups** is offered only when *Tubes* splits them into groups, and only for the effects it changes (not Split, which always has its two sides, Flood, which plays every group at once, or the meters, which follow the music).

The Delay (Tuning) holds the Light FX back with the picture, so they land with the projector too.

## Background & fade

- **Background state.** What the tubes fall back to, switched on by you and never by DropDeck (the toggle here, the Lights tab, or MIDI). It comes in over 0.6 s. **Background look**: *Drift* (the last preset's colours, each at full brightness, going round very slowly, a little further on for each tube; warm white until a preset's colours are known), *Breathe* (a slow pulse of a **Colour**), *Warm white*, or *Colour*. **Level** is how bright (0% to 100%) and **Speed** how fast the look moves (*Slow*, *Medium*, *Fast*). The tubes as they are now are shown under it.
- **Fade lights.** Fades the tubes to **Fade to** (*Background state* or *Black*) over **Fade time**, and back. With **Link Fade** on, the picture's FADE (B) fades the lights with it, in the picture's own fade time; off, B takes only the picture and the lights fade from here. Fade lights works either way.

**Priority**, bottom to top (the page lists it):

1. **Show**: the picture's strips, or the preset's colours.
2. **Strobe & Sync test**: the picture's Strobe FX and the sync test's white hits on the beat.
3. **Background state**, when it is on (it covers the show and its strobe).
4. **Light FX**, every one that is on, the last pressed on top.
5. **Fade lights** (or the picture's Fade with it): to the Background state or to black, taking the Light FX with it.
6. **Lights off**: every tube dark.
7. **Tests**: a test from the Test page shows the tubes as they are, over everything, Lights off included.

Brightness and the colour balance turn all of it down; each tube's own brightness and mute come last. The Delay holds back stages 1, 2 and 4 together (they are what follows the music and the picture); the Background state, the fade and Lights off are yours and act at once.

## Tuning

Everything is live, and every knob can be mapped to MIDI (Control tab, *Lights*; so can Fade lights and Background state). A double-click puts a slider back as it begins. **Reset** puts them all back except Delay and Width.

| Knob | What it does |
| --- | --- |
| Brightness | How bright the tubes are, whatever they show; up to 200% lifts a dim picture. The only level past 100%: a colour already at full can be no brighter, so the colour balance, the Background state's Level and a tube's own brightness stop at 100% |
| Saturation | How colourful the picture is made, up to 300% (130% to begin with, since LEDs read pale). Picture only |
| Darks | Pushes the picture's dim parts down so colours stay rich. Picture only |
| Floor | A faint glow in a tube's recent colour when the picture goes black. Picture only |
| Smoothing | How long a change takes to settle, in milliseconds. Picture only |
| Delay | Holds the tubes back, in milliseconds, so they land with the projector |
| Width | How wide a strip is |
| Flash limit | The most flashes a second a strobe makes (3 to begin with, up to 30; never more than half the Update rate) |
| Block size | How many cells share one colour (1 to 12 cells; 1 to begin with). A bigger block spreads a colour over more cells with hard edges between them. Picture only: Light FX always play cell by cell |
| Colour threshold | How different two neighbouring colours must be before the tube changes colour (0% to begin with, which leaves every cell as it is). Blue and a lighter blue stay one colour at 30%; the greener blue after them is another. Picture only |
| Red, Green, Blue | Turn a colour down on every tube (0% to 100%) |

Saturation, Darks, Floor and Smoothing touch only the picture-following look, so a white hit (a strobe, the sync test) stays crisp. The page has two columns: **Picture** (Saturation, Darks, Floor, Smoothing, Width) and **Timing** (Delay with the **Sync test** beside it, Update rate, Flash limit) on the left; **Colour** (Brightness, Red, Green, Blue, the rig's **Colour order** and **Cell 1**) on the right. Block size, Colour threshold and **Colour pick** (*Average* of what a block reads, or the *Strongest* colour in it, so red beside green is one or the other instead of a murky brown) are on the Look page, under **Blend**.

## Matching the tubes to the projector

The **Calibration** pictures at the top of the Tuning page's right column are for matching the tubes' colours to the projector. Click one and the output and the tubes show it at once: the projector exactly, with nothing of the Display tab, the FX, the master or the overlays over it, and the tubes through their tuning, as they read the show. Click it again to stop; closing the Lights window stops it too. With Freeze on, a calibration picture still shows, and when it stops the show comes back and freezes there. While it shows, nothing else plays on the tubes (Light FX, the Background state, the fade and Lights off wait), the PROGRAM monitor shows it, Preview doesn't, and the live preset isn't tagged from it.

| Picture | What to match |
| --- | --- |
| White | White balance: Red, Green and Blue |
| Red, Green, Blue | Each colour on its own; Saturation if the tubes look pale or too strong |
| Cyan, Magenta, Yellow | Two colours mixed: shows which of Red, Green and Blue is too strong |
| Orange, Warm white | Uneven mixes, for the finest Red, Green and Blue changes |
| Grey 75%, Grey 50%, Grey 25%, Grey 10% | How the tubes dim: Brightness and Darks |
| Black | Floor, the faint glow left in black |
| Colour bands, Grey bands | Eight bands across the picture, one for each tube when they stand in a Row across the room (Rig › Shape › Row, a narrow Width): the whole rig at once |

1. Press **Reset**, and set **Smoothing** low: the pictures are still, so it only slows the matching down.
2. Click **White** and set **Red**, **Green** and **Blue** until the tubes' white matches the projector's.
3. Click the colours in turn, then Orange and Warm white, and adjust Saturation and the three colours.
4. Click the greys and Black, and adjust Brightness, Darks and Floor until each step matches.
5. Click the bands to check every tube at once. A tube that stands out has its own **Brightness** in **Rig**.

## Test

The tests find out what the manual leaves open, on the real tubes. Each is a card, lit while it runs; one runs at a time, until you stop it or close the window. A notice says what to look for and what to change if it isn't so.

- **Identify** flashes one tube white (pick it in the **Identify** list under the cards), even if it is muted.
- **Colours** shows every tube red, green and blue in turn: *Every tube should be red now.* If one isn't, change its **Colour order**.
- **Cell walk** climbs one cell from the floor, twenty cells a second, on every tube. If it climbs from the top, set **Cell 1** to Top. If it stutters, lower **Update rate**.
- **Sync test** flashes the screen and the tubes together on the beat (the first beat of the bar brighter), with the Audio tab's click. If the tubes flash before the screen, raise **Delay** on the Tuning page, which has its own Sync test switch beside it: it holds the tubes back. The Sync offset on the Audio tab times the screen itself.
- **All white** and **Blackout**.

The page ends with a **New tubes** checklist of three steps: Colours, Cell walk and Sync test.

## Connection

- **Network port.** The port the box is plugged into, named as System Settings names it. Nothing is sent until one is chosen, and nothing goes out over any other port: DropDeck sends and listens through this one only.
- **Box.** A card says where the box stands (*Box found at 2.0.0.10 · Answering · now*, or what to do about it) with **Find again**. **Box address**: leave it empty and DropDeck finds the box with ArtPoll every second until one answers (the first found is used; only a box on the chosen port's network counts). If more than one answers they are listed, each with **Use**. Type an address (with a port after a colon if it isn't 6454) to send to a box that doesn't answer polls.
- **Universe 1.** What the manual's *Universe 1* is called on the network, *Art-Net 0* or *Art-Net 1*. If the tubes stay dark, try the other.
- **Update rate.** 10 to 60, 40 to begin with; the header shows what is really going out.
- **Universes.** A table of the universes in use (as the manual numbers them), which tubes are in each and how many of its 512 channels they take. **Tube type** is the kind of light the tubes are.
- **First time.** The manual's steps as five cards: plug the box into the Ethernet port, set its address by hand if it doesn't find the Mac's (box menu › Network › DHCP › Manual), set it to ARTNET, set each tube to slave mode with its ID, and run the tests.

The light and words say where it stands: *No tubes*, *No port*, *Looking for the box…*, *Box answering* (green), *No answer* (amber: the box didn't answer ArtPoll but is still being sent to), *Wrong network* (amber), *‹port› unplugged* or *Send failed* (amber), or *Lights stopped*. A notice under it says what to do.

Each tube's channels follow its ID: ID *n* is in the manual's universe n ÷ 4 + 1 from channel n mod 4 × 72 + 1, and cell c is that channel + 3c for red, +1 green, +2 blue (reordered by the colour order). Only the universes that have a tube in them are sent, whole, every frame. The first time a bundled app sends to the network, macOS asks whether DropDeck may use the local network; allow it.
