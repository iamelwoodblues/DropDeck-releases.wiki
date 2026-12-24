The phone remote runs the show from a phone's browser over Wi-Fi, with no app to install. It is set up in the side panel's **Control** tab, under **Phone remote**.

## Pairing a phone

<img src="images/control-tab.jpg" width="372" alt="The Control tab: Phone remote with its switch, and MIDI below">

1. In **Control › Phone remote**, switch it **On**.
2. Point the phone's camera at the QR code and open the link. It carries the **pairing code**, so the phone pairs within a second or two. Or open the address the tab shows in the phone's browser, and type the code.
3. If macOS asks whether DropDeck can accept incoming connections, click **Allow**.

The tab counts the phones connected. **Reset code** makes a new code, and asks first while phones are connected; phones paired with the old one ask for it, at the same address, and the page keeps the one that works in its own address, so a Home Screen icon made then has it. The remote works upright only, so nothing gets pressed by accident.

## Who can connect

Only phones on the Mac's own networks get an answer, never one through a VPN or from the internet. After five wrong codes, a phone waits half a minute (*Too many wrong codes: wait a moment.*).

The pairing code never crosses the Wi-Fi. The phone signs everything it sends with a key made from the code, and a signed press works once, so somebody who copies one off the network can't send it again or work the show.

The connection isn't encrypted, though. Others on the same Wi-Fi can see what the remote shows, and somebody able to alter the network's traffic could change the page a phone gets. At a venue, use a network of your own: a router you brought, or a phone's hotspot that the Mac joins. On Wi-Fi shared with strangers, press **Reset code** before the show and switch the remote off when you don't need it.

## The phone's tabs

The phone has the Mac's buttons and words, laid out for a phone, over the Mac's pattern. The waiting preset is **Next** (Preview on the Mac), and Favourites are **Faves**. Skipping the live preset, stopping the output and stopping the lights ask first.

| Live | Lights | Performance |
| --- | --- | --- |
| <img src="images/phone-live.jpg" width="260" alt="The phone's Live tab"> | <img src="images/phone-lights.jpg" width="260" alt="The phone's Lights tab"> | <img src="images/phone-performance.jpg" width="260" alt="The phone's Performance tab"> |

| Tab | What it has |
| --- | --- |
| Live | The live picture and how long it has played; its name and [caption](Preview-and-PROGRAM#the-caption) marks (tap them for its card); stop output, skip (out of Auto) and favourite. **Audio**, **Master**, **Next** with cue another, **Manual \| Auto**. **Take**, **Cut**, **Breakdown**, **Drop**, **Hold**, **Fade**, **TAP**, **Beat 1**. With a rig, the sixteen **Light FX** in pages **1–8** and **9–16**. |
| Set | **All**, **Faves**, **Cue list** or **Recent**, a **Search**, saved looks and **Preset Filters**, by name or shuffled. Search narrows the list on this phone only: the Mac's library, and what Auto plays from it, stay as they are. Tap a preset to cue it, three times to take it, hold it for its card and tags (a tap outside the card closes it). When Auto plays from another list, **Play this set** points it here. |
| FX | **Edit** picks a button to set up (effect, amount, mode); below, the eight FX buttons and **Stop all**. |
| Pads | The eight pads: tap one to fire it. |
| Lights | The fixtures' state and nodes, **Stop lights**, the rig bar; **Fade lights**, **Background state**, **Lights off**, **Strobes off**; **Follows**; **Brightness**, **Strobe master**, **Saturation**, **Darks**, **Smoothing**; the sixteen **Light FX**, eight at a time, and **Stop all**. Strobes off and Strobe master show with strobes in the rig. |
| Performance | Frame rate, frame time, stutters, CPU, heat, render size, audio delay, audio input, running time and what is connected, with the Mac's warnings; amber while there are any. |

## When the phone loses the Mac

The light beside the logo is green while the Mac answers. After 3 seconds without an answer it turns red, the picture says *NO CONNECTION* and a notice stays until the Mac is back. After an update, a page left open loads itself again. A press that reaches the Mac more than a second late does nothing, so a TAKE can't land out of nowhere; the phone says when one had no answer. Letting go of a held button always counts.

## Tempo and audio on the phone

<img src="images/phone-tempo.jpg" width="260" alt="Tempo & audio on the phone">

Tap the BPM at the top, or the Audio row on the Live tab, for **Tempo & audio**: **TAP**, **½×**, **2×**, **Beat 1**, **⟳ Re-detect**, **Detect BPM** (with steps of 1 and 0.1 while it is off) and the Mac's audio **Gain**.
