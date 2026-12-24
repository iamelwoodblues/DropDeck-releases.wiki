DropDeck drives a lighting rig over the network, so the fixtures follow the show. Each fixture reads its own part of the picture, or shows the live preset's colours, and sixteen **Light FX** buttons play effects over that: flashes, chases, washes, meters, and Movers for moving heads. You set the rig up in the Lights window, and play it from the side panel, MIDI and the phone.

Fixtures are controlled with DMX. A DMX universe is 512 channels, each a level from 0 to 255. A fixture takes a run of channels in one universe, starting at its address, and its mode says what each channel does: its red, its dimmer, its pan. DropDeck sends the universes from the Mac's network port as Art-Net or sACN, and a node turns them into DMX on the cables to the fixtures. A fixture with a network port is its own node.

Each fixture has a fixture type, which holds its modes and channels. The library starts with the RZ360 LED tube; any other fixture type comes from its maker's GDTF file, from [RDM](Rig-and-fixture-types#rdm), or is made in DropDeck (*Made here*).

## Setting up the lights

1. Plug the node into the Mac's Ethernet port, or a USB or Thunderbolt adapter, and set it to Art-Net or sACN on its own menu.
2. In the side panel's **Lights** tab, press **Open lights…**. With no fixtures yet, the Rig page lists these steps.
3. On the [Connection](#connection) page, check the **Network port**. DropDeck picks the cable's port itself, and the light turns green once a node answers.
4. For a fixture that isn't an RZ360, add its type on [Fixture types](Rig-and-fixture-types#fixture-types): import its GDTF file, make it with **New**, or find it with [RDM](Rig-and-fixture-types#rdm).
5. On the [Rig](Rig-and-fixture-types#rig) page, add the fixtures and give each its fixture type, mode and address.
6. Set the same mode and address on each fixture's own menu. A fixture with a network port takes Art-Net or sACN as its input. An RZ360 goes in slave mode, its menu's setting for taking DMX, with its ID.
7. Run the [tests](#test-and-calibration): **Colours**, **Cell walk** and **Sync test**.
8. Set up the [Light FX](Light-FX-and-strobes#light-fx) buttons.

## The Lights tab

<img src="images/lights-tab.jpg" width="372" alt="The Lights tab: Following picture, the rig bar in the picture's colours, Fade lights, Background state, Lights off, Follows, Brightness, the Strobe master with Strobes off, and Open lights">

The side panel's Lights tab is where you play the rig. Its top line says what the fixtures are doing (*Following picture*, *Light FX: Chase*, *Faded · black*, *Lights off*…), with **Stop lights** at its right. *Awaiting picture* means they follow the picture but none is arriving: start the output and take a preset live. Under that line is the connection status (see [Connection](#connection)).

- The **rig bar** has a block for each fixture, with its ID, in the colours it shows now. A bar holds eight fixtures, and one of Kind Pixels takes twice the room. A fixture kept dark is a dashed outline, and UV shows as a deep violet. Click the bar to open the Lights window.
- **Fade lights**, **Background state** and **Lights off**: see [Background & fade](#background--fade).
- **Follows** is *Picture* or *Colours*, for every fixture that follows [Whole rig](Rig-and-fixture-types#whole-rig-and-look).
- **Brightness** turns every fixture down: 0 to 100%; default 100%.
- **Strobe master** and **Strobes off** show while the rig has a [strobe](Light-FX-and-strobes#strobes).

**Stop lights** and **Lights off** differ:

| | Stop lights | Lights off |
| --- | --- | --- |
| What happens | DropDeck sends black, then nothing, so a lighting desk can take over. | DropDeck keeps driving the fixtures, dark. |
| After a restart | Still stopped. | Lit again. |

While stopped, the tab says *Lights stopped* and the button reads **Start lights**. Quitting DropDeck sends black too, as Stop lights does, with the moving heads held where they point; on sACN it then tells the nodes the show has ended.

The status bar's **LIGHTS** chip shows the connection light (see [Connection](#connection)). Click it to open the Lights window; right-click it for **Stop lights** or **Start lights**.

## The Lights window

![The Lights window on its Rig page: the header with the rig bar, the list of fixtures with one selected, the room seen from above, and the selected fixture's form](images/lights-window.jpg)

**Open lights…**, the rig bar or the LIGHTS chip opens the window over the console. The show keeps playing behind it, so the fixtures follow along while you work.

The header, on every page, shows the connection status, what is in charge (*Lights off*, *Strobes paused*, *testing: Colours*), and how many updates a second go to which universes, or to how many when there are more than four. Beside it are the rig bar, **Brightness**, **Lights off** and **Stop lights**. Click a fixture in the rig bar to select it; when the rig needs more than two bars, arrows show the rest.

The pages are down the left, in two groups: *Set up* has [Fixture types](Rig-and-fixture-types#fixture-types), [Rig](Rig-and-fixture-types#rig), [Connection](#connection) and [Test](#test-and-calibration); *Show* has [Light FX](Light-FX-and-strobes#light-fx) and [Background & fade](#background--fade).

Esc, **Done** or the pink × at the end of the header closes the window and ends any test. A double-click on a slider puts it back as it began.

## Connection

![The Connection page: the node card with Find again, Protocol, Node address, Network port, Universe 1 and Update rate, and the Universes table](images/lights-connection.jpg)

The card at the top shows the connection light and status, with what to do about it. With Art-Net, **Find again** asks the nodes to answer again, and each node that answered is listed with the universes it takes.

| Setting | What it does |
| --- | --- |
| Protocol | *Art-Net* nodes answer, so DropDeck sees them and the universes they take; *sACN* nodes don't, so check them with a test. RDM needs Art-Net. Default *Art-Net*. |
| Node address | Empty, each node gets the universes it takes (every node does, until one answers); on sACN, each universe goes to its own multicast address, which any node set to that universe hears. Typed, every universe goes to that node alone: use it for a node that doesn't answer. Add a port after a colon if it needs one. Something that isn't an address is marked red and not used. |
| Network port | The port the nodes are cabled to; nothing goes out on the others. DropDeck picks it, never Wi-Fi, Bluetooth or a phone: the only cable's port, or the one a node answered on. |
| Universe 1 | Nodes count universes from 0 or from 1: choose whether your manual's Universe 1 is *Art-Net 0* or *Art-Net 1*. When every node that answers is one off, DropDeck changes it and says so. Art-Net only. |
| Update rate | How often the fixtures are sent their colours. Lower it if Cell walk stutters. 10 to 60 a second; default 40. |

The **Universes** table lists each universe in use, with its fixtures' IDs and how many of its 512 channels they take. Only these universes are sent. **Send to** sends one universe to an address you type; its hint shows where it goes otherwise. Something typed there that isn't an address is marked red and not used. A red line under the table names fixtures that share channels, with **Fix** (see [Rig](Rig-and-fixture-types#rig)).

The first time DropDeck sends to the network, macOS asks whether it may use the local network: allow it.

### Connection statuses

The card shows one of these, and the LIGHTS chip its light:

| Status | Light | What to do |
| --- | --- | --- |
| *Answering* | green | Nothing: a node hears DropDeck. |
| *Looking for nodes…* | amber | No node has answered, so DropDeck sends to every node. Check the nodes take Art-Net and are on the Mac's network. |
| *No answer* | amber | The node doesn't answer, though DropDeck still sends to it. Run a test. |
| *Wrong network* | amber | The node isn't on the port's network. Change its address on its menu, or the Mac's. |
| *Wrong universe* | amber | No node that answered takes the universe named. Set its fixtures to a universe the nodes list, on their menus and on the Rig page. |
| *Sending sACN* | amber | sACN nodes never answer. Run **Colours** to see the fixtures respond. |
| *No fixtures* | dark | Add fixtures on the Rig page. |
| *Lights stopped* | dark | Press **Start lights**. |
| *No port* | dark | Choose the **Network port**. With several cables in and no node answering, nothing is sent until you do. |
| *‹port› unplugged* | red | Plug the cable in, or choose another port. |
| *No address* | red | In System Settings, give the Mac's port an address on the nodes' network, without leading zeros: 2.96.128.87, not 002.096.128.087. macOS never applies one with leading zeros. |
| *Send failed* | red | Check the cable, and the Mac's address on that port. DropDeck keeps trying by itself. |
| *Restarting* | red | The lights stopped after a fault and are starting again. If they stay dark, quit DropDeck and open it again. |

## Test and calibration

![The Test page while Colours runs: the three tests, the line saying every fixture should be green, Delay, and the calibration pictures](images/lights-test.jpg)

### The tests

Click a test to run it, and again to stop it; closing the window stops it too. While one runs, a line says what to look for.

| Test | What you should see | If not |
| --- | --- | --- |
| **Colours** | Every fixture red, then green, then blue. | One stays dark: check its mode, address and input, on the Rig page and on the fixture. Colours swapped: set its type's **Colour order**. |
| **Cell walk** | One cell climbing every fixture from the floor. | It climbs from the top: set **Cell 1** to *Top*. It stutters: lower the **Update rate**. |
| **Sync test** | The screen and the fixtures flashing together on the beat, the first beat of the bar brighter. | The fixtures flash first: raise **Delay**. |

**Delay** holds the fixtures back so they land with the projector: 0 to 500 ms; default 0. Set it while the Sync test runs. The Audio tab's **Sync offset** times the picture to the music; Delay times the fixtures to the picture.

To find one fixture, select it on the Rig page and press **Identify**.

### Calibration

The **Calibration** pictures show live and on the fixtures at once, so you can match the fixtures to the projector. Click one to show it and again to stop; while one shows, nothing else plays on the fixtures.

1. In [Whole rig](Rig-and-fixture-types#whole-rig-and-look), set **Smoothing** low.
2. Show **White**, and on Fixture types turn each type's **Balance** down until its white matches the screen. The picture stays while you change page.
3. Show the colours, **Red** to **Warm white**. Set **Saturation**, and tune a type's poor mix with its **Test**.
4. Show the greys and **Black**, and set **Brightness**, **Darks** and **Floor**.
5. Show **Colour bands** or **Grey bands**, eight upright bands. With the fixtures in a Row across the room and a narrow **Width**, each reads one band; one that stands out needs its own **Intensity**.

## Background & fade

![The Background & fade page: Background state on with Breathe, its colour, Level and Speed; Fade to, Fade time and Link Fade; and the Priority list](images/lights-background.jpg)

### The Background state

The **Background state** is what the fixtures fall back to. You switch it on; DropDeck never does. While it is on, the fixtures hold the **Background look** in place of the show, and the Light FX and Default moves still play over it.

| Setting | What it does |
| --- | --- |
| Background look | *Drift*: the last preset's colours, moving very slowly. *Breathe*: one colour, swelling and fading. *Warm white*. *Colour*: one steady colour. Default *Drift*. |
| Colour | For Breathe and Colour: one of the twelve light colours. |
| Level | How bright it is. 0 to 100%; default 35%. |
| Speed | How fast Drift and Breathe move, *Slow* to *Fast*: Drift goes round in 2 min to 15 s, Breathe takes 12 s to 3 s a breath. |

### Fade lights

**Fade lights**, here and in the Lights tab, fades the fixtures out, and switched off fades them back. **Fade to** is the *Background state* or *Black*; **Fade time** is 0.2 to 10 s, default 2 s. With **Link Fade** on (default), the picture's **FADE** (B) fades the lights too; off, B fades only the picture.

### What covers what

The **Priority** list says what the fixtures show, built from the bottom up, each covering the one before:

1. **Show**: the picture, or the preset's colours.
2. **Strobe & Sync test**: white hits from the Pads & FX Strobe, and the Sync test's flashes.
3. **Background state**, while on.
4. **Default moves**, while on.
5. **Light FX**: every button that is on, the last pressed on top.
6. **Strobes**: whatever flashes them, under the Strobe master, Strobes off and the strobe limits.
7. **Fade lights**, which takes the Light FX down with it.
8. **Lights off**.
9. **Tests**, over everything.

Brightness turns all of it down, then each fixture's Intensity and its groups'. **Delay** holds back the show, its Strobe, Default moves and the Light FX, so they land with the projector; the Background state, the fade and Lights off act at once.

## Lights from MIDI and the phone

Every Light FX button and the lights' main controls can be mapped to MIDI, and the X-Touch Mini plays the Light FX on its pages B and C: see [MIDI and the X-Touch Mini](MIDI-and-the-X-Touch-Mini). The phone's Lights tab has the same controls: see [Phone remote](Phone-remote).
