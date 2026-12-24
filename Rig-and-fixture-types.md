The Lights window's Rig page is where fixtures are added, addressed and placed, and its Whole rig holds the settings every fixture follows. The Fixture types page holds the library of fixture types, and RDM.

## Rig

On the left of the Rig page is the list: **Whole rig**, then the fixtures, then the groups. On the right is the **Room** or the **Picture**, and under it the form of whatever is selected.

### Adding fixtures

- **Add** puts in a fixture like the last one in the list, with the lowest free ID (0 to 63), on the first free channels, next in a row across the room, eight to a row, then between the rows. In an empty rig it is of the type last chosen, imported or made on Fixture types, else an RZ360.
- **Import…** reads a whole rig from an **MVR file**, as lighting desks and CAD programs export it, with each fixture's name, ID, GDTF file, mode, address and place. If the rig has fixtures, choose **Replace** or **Add**. A fixture whose GDTF file isn't in the MVR file is left out, and the log says how many.
- **Find**, under RDM on the Fixture types page, finds fixtures on the network (see [RDM](#rdm)).

Untick a fixture in the list to keep it dark. × takes it out of the rig (see [Undo](#undo)): it goes dark, and a moving head stays where it points. Its universe and channels (*U1 · 1–72*) turn red while wrong. ⌘-click, ⇧-click and ⌘A select more than one, and so does dragging across the Room's floor.

### Undo

After a fixture or a group is taken out with ×, or an MVR file replaces the rig, a line under the list says what went, with **Undo**.

- A fixture comes back with its address, place, Home, look and groups, and every Light FX button that played on it does again. If another fixture has its ID by then, it takes the lowest free one.
- A group comes back with its settings and its fixtures.
- After Replace, Undo brings the whole rig back and takes the file's fixtures out. The fixture types the file brought stay in the library.

Undo works back through everything taken out since the Lights window opened, the last first.

### Shared channels and Make room

Where fixtures share channels, a red line says so, with **Fix**. Fix moves all but one of them to the nearest free channels, with **Undo** until fixtures are added or taken out. Fixtures linked by RDM are set to their new channels over RDM; set any other on the fixture.

When a fixture type or mode takes more channels, on the Rig page or in the RDM list, **Make room** asks first. **Move** pushes the fixtures after it on as far as they overlap, those past channel 512 into a **Universe** you choose; **Leave** changes the mode alone; **Cancel** keeps things as they were.

### A fixture's form

![A moving head's form: name, fixture type, universe and channel, ID, Intensity, Area, Groups, the Home pad, Invert and limits; then its Levels, Look and Limits](images/lights-fixture.jpg)

**Identify**, at the top, flashes the fixture white and nods a moving head, so you can find it.

| Setting | What it does |
| --- | --- |
| Fixture type, Mode | What the fixture is. The mode must match the fixture's own. |
| Address | Only on a mode with By ID, such as the RZ360's: *By ID* lets the ID pick the channels, or set **Universe** and **Channel** by hand. Other modes show Universe (1 to 64) and Channel (1 to 512) directly. |
| Universe 2, Channel 2 | Where the rest of the channels start, for a mode that needs more than one address. |
| ID | 0 to 63; only free IDs are offered. By ID, a new ID moves the channels too. |
| Intensity | How bright it is against the others. 0 to 100%; default 100%. |
| Area, Turn | Where it reads the picture (see Room and Picture below). |
| Cell 1 | For a fixture with cells: *Bottom*, *Top*, or *Rig* to follow Whole rig. |
| Home, Invert, Pan limit, Tilt limit | For a moving head: where it points while nothing moves it, which way its pan and tilt turn, and the part of its range it is kept within. |
| Levels | What it sends on channels nothing drives, in place of its type's Default: which gobo or prism it shows, where its zoom rests. |
| Look | Its own [Look](#whole-rig-and-look), each row *Rig* until set. |
| Limits | **Move speed** (5 to 360° a second), **Colour fade** (up to 2 s) and **Wheel wait** (up to 4 s), for a fixture that can't keep up, or to calm it. Default no limit. |

Set Home on its pad, or as **Home pan** and **Home tilt** in degrees; a double-click centres the pad, and the arrow keys nudge it.

A line under the address warns of anything wrong: no type or address, channels past 512 or shared (with **Fix**), or a Shutter channel with no Open value, which may keep the fixture dark. On a fixture added by RDM, a new Channel or Mode is set on the fixture too; a new Channel isn't sent while it is on another universe than its cable.

### Several fixtures at once

Select more than one fixture and the form sets them all. A row where they differ reads *Mixed* and changes nothing until you set it. Intensity and Home move them together, each keeping its difference from the rest. With two or more moving heads, **Pan fan** and **Tilt fan** spread their Homes evenly from left to right. Fixtures of different types get a section for each type's own rows.

### Groups of fixtures

A group is a named set of fixtures, such as *Truss* or *Floor*. A Light FX button can play on a group, and the Picture can place one as a single area. Make one with **Add** under the list, or with **Make group** while fixtures are selected.

Putting fixtures in a group asks first. Where they are in another group already, **Move** takes them out of it and **Add** keeps them in both.

A group's form has its **Name**, **Area** and **Turn**, and settings that work on its fixtures on top of each one's own: its **Intensity** multiplies theirs, its **Home**, **Pan fan** and **Tilt fan** add to theirs, and the stricter of its limits and theirs wins.

### Room and Picture

![The Rig page's Picture view: the live picture, large, with each fixture's place on it](images/lights-picture.jpg)

**Room** is the room seen from above, the screen along the top. Drag a fixture to move it, or press a **Shape** (*Scatter*, *Row*, *Arc*, *Circle*, *Corners*) to arrange the selected fixtures, or all. Where a fixture stands decides when a Sweep or Ripple reaches it, its place in the Left/right, Front/back and In/out orders, and the strip it reads.

**Picture** shows where each fixture reads the live picture. One that isn't placed reads the upright strip the room gives it, drawn dashed. Drag a fixture or group to place it, its corner to size it and its knob to turn it; double-click it to give it back to the room. In either view, dragging one of several selected fixtures moves them all, and the arrow keys nudge the selection.

| Area | What it reads |
| --- | --- |
| *Strip* | An upright strip, cell 1 at the bottom. |
| *Line* | A line at any angle, cell 1 at its dotted end. |
| *Spot* | One colour for the whole area, on every cell. |
| *Grid* | Rows of cells, as many to a row as its type's **Columns**, from the bottom left. |

A group placed on the picture is one area its fixtures share: a Line is cut into a part for each fixture from left to right, a Grid into rows, and a Spot gives each the whole area.

## Whole rig and Look

<img src="images/lights-whole-rig.jpg" width="665" alt="Whole rig's form on the Rig page: Follows, Strips, Width, Cell 1 and Flash limit; Saturation, Darks, Floor, Smoothing and Colour pick under Picture; Spread and Live colours under Colours; Strobe master, Strobes off and Strobe limit under Strobes">

**Whole rig**, the first row of the Rig page's list, holds the rig's own settings. Every fixture follows them until it sets its own in its form's **Look** (**Follows**, **Saturation**, **Darks**, **Floor**, **Smoothing**, **Colour pick**), where each reads *Rig* until set. **Reset**, at the right of the Look heading, puts every one of these back to *Rig*; a double-click puts one slider back. So a pixel bar can read the picture while a moving head shows the colours.

**Follows** is what the fixtures show:

- *Picture*: each fixture reads its own part of the picture as the audience sees it, with the Display tab and the picture FX but not the overlays. With none arriving, a notice says to start the output and take a preset live.
- *Colours*: the live preset's main colours, shown in **Live colours**, held still and easing into the next preset's.

| Setting | What it does |
| --- | --- |
| Strips | How a fixture that isn't placed finds its strip: *Across*, by its place from left to right, or *Around*, by its angle round the room. Default *Across*. |
| Width | How wide a strip is. 2% to 50%; default 12%. |
| Cell 1 | Which end of a fixture is cell 1: *Bottom* or *Top*. Default *Bottom*. |
| Flash limit | The most flashes a second of fixtures that aren't strobes. 1 to 30; default 3. |
| Saturation | How colourful the picture is made; LEDs read pale. 0 to 300%; default 130%. |
| Darks | Pushes dim parts down, so colours stay rich. 0 to 100%; default 40%. |
| Floor | A faint glow in a fixture's recent colour when the picture goes black. 0 to 100%; default 15%. |
| Smoothing | How long a change takes to settle. 0 to 1000 ms; default 60 ms. |
| Colour pick | *Average* of what a cell reads, or its *Strongest* colour, so red beside green stays red or green, not brown. Default *Average*. |
| Spread, Edges | For Colours: one colour *Per fixture*, the colours *Along each* fixture, or *Across rig*; where they meet, *Hard* or *Soft*. Defaults *Per fixture* and *Hard*. |

With a strobe in the rig, Whole rig also has the **Strobe master**, **Strobes off** and the **Strobe limit** (see [Strobes](Light-FX-and-strobes#strobes)).

**Reset** puts Whole rig's settings back as they began, except Follows and the Strobe master. Each fixture keeps its own Look.

## Fixture types

![The Fixture types page: RDM at the top of the list, then the library's types; a type's form with its Kind, mode and channel table](images/lights-types.jpg)

The Fixture types page lists **RDM**, then each fixture type with where it came from (*GDTF* or *Made here*) and how many fixtures use it.

- **Import…** reads a maker's GDTF file, from the maker or GDTF Share, the online library of GDTF files, with all the type's modes and channels. A channel DropDeck doesn't drive, such as focus, comes in as Fixed. Importing a type's file again keeps everything you set on the type, and takes the rest from the file.
- **New** makes a type by hand, with one mode to set up.
- **Duplicate** copies a type to change.

Every type can be changed. × removes one no fixture uses, after asking, and **Undo** under the list brings it back. The RZ360 always stays.

### Kind

**Kind** decides which Light FX play on a type's fixtures. Until it is set, DropDeck works it out from the channels.

- *Pixels* (a tube, a pixel bar, a panel) takes every effect, including those that run along cells.
- *One-cell* (a PAR, a wash) takes the colour effects, but none that run along cells.
- *Moving head* takes the Movers and Zoom too.
- *Strobe* takes only the Flashes (see [Strobes](Light-FX-and-strobes#strobes)).

Zoom plays only on a mode with a Zoom channel, and UV on one with a UV channel.

### Modes and channels

**Mode** picks one of the type's channel layouts; + adds a copy of it, × removes one no fixture uses, and **Mode name** names it. A fixture keeps its mode by name, so a name that is empty or another mode's is not taken: the mode keeps its last name, and a note says why, until another is typed. A line under it sums the mode up (*17 channels · 1 cell · RGBW · dimmer · pan and tilt*).

| Setting | What it does |
| --- | --- |
| Cells, Repeat | Repeat copies cell 1's channels for every cell up to Cells. |
| Columns | For a panel: how many cells a row has. |
| By ID | On a mode that has it: how many fixtures their IDs place in each universe, or *Off*. |
| Colour order | Which colour each cell's channels carry (*RGB*, *GRB*…), on a type made here with cells or one set to another order. |

The **Channels** table has a row for each channel: its **Name**, as the manual gives it, **What** it does, the **Cell** it serves (*Whole* for every cell) and its **Default**. A **Fixed** channel's row is dimmed: it sends its Default, or the fixture's Level, whatever the show does. A What ending in *fine* is the second channel of a pair, for finer steps.

Extra LEDs (whites, an amber, an **Other colour**, whose light colour you pick under the Whats) are used without setting anything. A colour wheel turns to the nearest slot on the beat, dark while it turns. In a mode that mixes its colours the wheel stays open, and a light colour can be made with a slot instead. A UV channel lights only for the UV Light FX.

### Shutter, wheel and the other rows

Under the table, a mode has the rows its channels need:

| Setting | What it does |
| --- | --- |
| Curve | How the light follows the dimmer, or the colours without one: *Linear*, *Square*, *S-curve* or *From file*. |
| Pan range, Tilt range | How far the head pans and tilts, end to end, in degrees. |
| Open, Closed | The Shutter values that open and close it. Where Closed is known, the shutter cuts each flash (*Shutter cut*); otherwise the dimmer flashes. |
| Slow rate, Fast rate | A Strobe rate channel's slowest and fastest values, with the flashes a second of each. |
| Colour wheel, Colour macro | The wheel's slots, and the colours the fixture makes itself, each with its **Value**. |
| Warm at, Cool at | The values that make a Colour temperature channel warmest and coolest. |
| Block size, Colour threshold | For a type with cells: how many cells share one colour (1 to 12), and how far colours must differ before a fixture changes. |

With no **Open** value, the fixtures may stay dark, and the form warns of it. Switch on **Test** beside Open to light the type's fixtures white, and type values until they light.

### A type's colours

![A type's Colours: Balance, the light colours table with one colour's Test on, and its mix](images/lights-colours.jpg)

A type that makes colour has **Colours** under its tables. They change only what its fixtures are sent, never what the screens show.

- **Balance**: a slider for each colour the type mixes. Turn them down until its white matches the rest of the rig and the **White** calibration picture; a CMY flag's keeps it that far in at white. **Reset** clears them.
- **Warmth**: how warm its white is, shared between its warm and cool whites, or sent on its Colour temperature channel.
- **Light colours**: the twelve colours the Light FX and the Background state use, and White. Each is **Made with** *Mix*, *Macro* (a macro you pick) or *Slot* (*Nearest*, or a slot you pick). Click a mixed colour's name to light the fixtures in it and see its mix; change it and it reads *Tuned*, and **Reset** makes it *Plain* again. The tuning holds while the fixtures follow the picture too.
- **Test** lights the type's fixtures in one light colour, and every other fixture dark, to tune it by eye.

### A type's strobe

A type that strobes, because its Kind is Strobe or its mode has strobe LEDs, has a **Strobe** section: **Strobe level**, how bright its strobe flashes at most; **Show level**, how bright it follows the show between flashes (*Off*, the default, keeps it dark); and **Strobe effects**, which lets the strobe effects flash it. Its strobe channels have Whats of their own: **Strobe dimmer**, **Strobe rate** and **Flash length**.

## RDM

![RDM on the Fixture types page: the fixtures found on a node, each with its type, universe and channel, where Add moves it, and its mode](images/lights-rdm.jpg)

RDM (Remote Device Management) lets a node talk to the fixtures on its cable. DropDeck uses it to find the fixtures cabled to an Art-Net node that supports RDM, and to set their address and mode from the Mac. Select **RDM** at the top of the Fixture types list and press **Find**, with the fixtures cabled and switched on. For each fixture found:

- **Identify** flashes it.
- **Type** is the fixture type for every fixture of its model; **New type** makes one from what the fixture reports.
- Change its **Channel** or **Mode**, and it is set on the fixture itself.
- **→ 1·73** shows where **Add** moves it, clear of the rig's channels; **No room** means its universe has no free run for it.
- A warning such as *⚠ Type's mode has 12 channels; the fixture takes 16* means picking a mode with as many channels, or changing the type's.

Tick fixtures and press **Add**, or press **Add all**; **Undo** takes it all back. A fixture found at the address of one in the rig shows that fixture's name, and Add links the two. **Link** pairs a fixture found with one in the rig by hand (*Not linked* until then), and **Send** sets every linked fixture to its address and mode in the rig.

RDM sets a fixture's channel, never its universe: move the cable, or the fixture's Universe. It finds nothing on sACN, which has no RDM, before a node has answered, or when no node that answered does RDM.
