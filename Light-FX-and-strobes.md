The sixteen Light FX buttons, Default moves and the strobes play on top of the show. The buttons are in the side panel; their settings are on the Lights window's Light FX page. The Background state and the fade are under [Background & fade](Lights#background--fade).

## Light FX

<img src="images/lights-fx-buttons.jpg" width="372" alt="The Light FX tab in the side panel: sixteen buttons, two of them lit in the colours they send">

### Playing Light FX

The buttons are on the **Light FX** page of the side panel's top half, beside Pads & FX. With a button's default Mode, tap it to switch it on, or hold it to play it while held; right-click it for its menu. A button lights in the colour it sends now. Every button that is on plays, the last pressed on top, and **Stop all** switches them all off.

A dimmed button suits none of its fixtures: change its effect or its Fixtures. Effects follow the beat and glide into a new tempo; anything random in them is new on every press.

### The families

Any button can play any effect, from seven families:

| Family | Effects | What they do |
| --- | --- | --- |
| **Flashes** | Random strobe, Colour bump, Kill, Stutter, Strobe chase, Strobe build, Beat strobe, Blinder hit | Hits on the beat: flashes, a colour change, everything dark. |
| **Runs** | Chase, Sweep, Ripple, Bounce, Rise, Rain, Build | Light running along the fixtures, or across the room. |
| **Washes** | Flood, Pulse, Breathe, Colour pulse, Split, UV | Whole fixtures in colour, steady or swelling. |
| **Textures** | Sparkle, Twinkle, Scatter, Stripes | Points, blocks or bands of light. |
| **Music** | Level meter, Analyser, Bass pulse | Meters that follow the music, lifting quiet music by themselves. |
| **Movers** | Circle, Figure 8, Pan wave, Tilt wave, Fan, Jump | Moving heads moving round their Home. |
| **Zoom** | Zoom pulse, Zoom wave, Zoom jump | Beams opening and closing. |

An effect plays only on the fixtures it suits, by their type's [Kind](Rig-and-fixture-types#fixture-types). **UV** lights the UV channels alone; its **Others** setting keeps every other colour as the show has it (*Keep*) or puts it out (*Dark*).

### Setting a button up

![The Lights window's Light FX page: a button's form beside the sixteen buttons, with its Effects, Colour, Fixtures and Motion sections, and BREAKDOWN's, DROP's and Default moves' lists under the buttons](images/lights-light-fx.jpg)

Click a button on the Lights window's **Light FX** page to set it up, and hold **Try** to play it. The form's header has **Copy**, **Paste**, **Reset**, and arrows that move the button to another place; its MIDI stays with the place. While a button is selected, the rig bar marks each fixture with its part (*0·A*, *1·B*).

**Effects** is the button's list (**Add**, ×). With more than one, each press plays one at random.

| Setting | What it does |
| --- | --- |
| Colour | *Preset colours*, *Rainbow* (stepping round the twelve light colours), a light colour, or White. **Second colour** is the other half of Split and Stripes, and a meter's loud top. |
| Blend | *Absolute* (default) owns its fixtures: they show the effect exactly, dark moments included. *Relative* lies over the picture, which plays on between its lights. |
| Level, Dim show | How strongly it plays; how far it darkens the show around it. |
| Fixtures | *All*, groups or single fixtures (*Truss + 2*). *None* once all of them have been taken out of the rig: it plays on nothing until you tick others. |
| Order | How its fixtures split into parts: *At once*, *One at a time*, *Odd/even*, *Left/right* and more. One at a time plays each fixture on its own, the next once the one before has played its cycle. |
| Parts, Stagger | Whether the parts *Take turns*, *Cascade* or play *Together*; and each fixture starting a little after its neighbour. |
| Rate | How fast it cycles: 1 every 8 beats to 32 a beat. Movers, Zoom wave and Zoom jump count in seconds whatever the tempo, so a head never has to move faster than it can: 1 every 2 s to 1 every 4 min; default 8 s (Figure 8 12 s, Jump and Zoom jump 4 s). Changed while it plays, a head or a zoom goes on from where it is. |
| Ramp | Eases its speed up and down over each cycle. |
| Size | How big its band, line, drops or blocks are; for Movers, how far the heads turn from Home; for Zoom, how far the beams open from their Level. |
| Direction | Which way it travels, as the effect allows; for Zoom, *Wider* or *Narrower*. |
| Edge, Density | How hard its edges are; how many fixtures, cells or drops light at once. **Spacing** and **Variation** shape Rain's drops. |
| Layout | For a meter: *Vertical*, or *Horizontal* *From left*, *From right* or *From middle*. |
| Mode | *Tap/hold* (default), *Toggle*, *Hold* (only while held) or *One shot*. |
| Length | *Until off*, or a number of beats, bars, phrases or seconds. A button with a Length, or a One shot, plays to its end; a double press stops it sooner. |
| Start | *Now*, on the next *Beat* or the next *Bar*. A press a moment late counts as on time. |
| Fade in, Fade out | Up to 4 s each. A Mover or Zoom effect started over another eases from that one's move, and back to it. |

An effect that flashes (Random strobe, Stutter and the strobe effects) shows a warning under its Rate: strobing can affect people with photosensitive epilepsy. The warning names the **Flash limit**; when that limit slows the button, the rate it plays at (a beat at the tempo now, or flashes a second for a Rate in Seconds and for Strobe build's Top speed); and, with strobes in the rig, the **Strobe limit**. **Set limit** opens Whole rig, where both are set.

**Moving heads**, on an effect that isn't one of the Movers or Zoom, plays a move on the moving heads while the button plays: **Move** is *None* or one of the Movers, and **Fixtures** is *Same* (the heads among the button's fixtures), *All*, or the heads ticked. The move has its own Rate, Ramp, Size, Stagger and Direction.

**MIDI**, at the foot of the form, has **Learn** for the button and for its Level.

### A button's right-click menu

<img src="images/lights-fx-menu.jpg" width="684" alt="A Light FX button's right-click menu: the families and their effects, Colour and Second colour, Blend, Level, Fixtures, Order, Stagger, Rate and Mode">

A button's right-click menu in the side panel has the settings you change most during a show. **More settings…** opens the button on the Lights window's Light FX page.

### Default moves

**Default moves** are what the moving heads play while no Light FX moves them: a list of Movers and Zoom effects under the buttons on the Light FX page, all playing at once, each on its own fixtures. **Add** and × change the list, and **On** switches them on. The list starts with a slow Circle, one every 20 s. They ease in and out, and stop for the Sync test and the calibration pictures.

### BREAKDOWN's and DROP's light effects

**BREAKDOWN** and **DROP** each have a list of light effects under the buttons, one picked at random each time the moment comes. **With BREAKDOWN** and **With DROP** switch them on. See [BREAKDOWN and DROP](Preview-and-PROGRAM#breakdown-and-drop).

## Strobes

A strobe is a fixture whose type's Kind is Strobe, or whose mode has strobe LEDs, such as a pixel bar with a strobe down its middle. It stays dark until something flashes it, and between flashes shows the show at its type's **Show level** (*Off* to begin with).

### What flashes the strobes

- **Random strobe** and the strobe effects: **Strobe chase**, **Strobe build**, **Beat strobe** and **Blinder hit**.
- **Colour bump** and **Stutter**, once their **Strobes** switch is on; it starts on only for the effects above.
- The **Strobe** in Pads & FX (see [FX](FX)), and DROP's light effects.
- An accent: **Accent** (**V**, or MIDI) flashes every strobe once, no sooner than 8 s after the last.

These effects' **Cells** setting says what a fixture's colour cells do while its strobe LEDs flash: *Keep*, *Dark* or *White*.

| Setting | What it does |
| --- | --- |
| Rate | In *Beats*, or in *Seconds*: 0.5 to 25 flashes a second; default 4. |
| Top speed | The fastest Strobe build climbs to from its Rate; default 16 a second. Strobe build begins as a One shot of 8 bars. |
| Flash length | How long each flash lasts, from a snap to a fade; for Blinder hit, how slowly it fades. |

Past 10 flashes a second, a strobe with a Strobe rate channel flashes on its own strobe, between its type's Slow rate and Fast rate.

### Strobe master, Strobes off and Strobe limit

The **Strobe master** turns every strobe down, under Brightness. **Strobes off** stops every strobe flash on every fixture, R. strobe included, until you switch it back, and stays on after a restart. The Lights tab, Whole rig, MIDI and the phone have both.

The **Strobe limit**, in Whole rig, caps the flashes a second of every fixture that strobes, counted over them all: 1 to 24, or *Off* at the top; default 10. Fixed limits hold as well: the strobes flash for 8 s at most, then pause for 4 s, and for no more than 30 s in a minute. While they pause, the window's header says *Strobes paused*. Fixtures that aren't strobes keep to the **Flash limit**.

Both limits hold for each fixture, whatever flashes it: several effects at once, a Rate in flashes a second, and a tempo that changes under them. A flash that would come too soon waits until the limit allows it.
