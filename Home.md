Written for DropDeck 0.10.12, 11 December 2026.

DropDeck is a macOS app that plays MilkDrop presets full screen on a second display while you run the show from your Mac, like a VJ desk. A preset is a small file that draws one kind of moving picture from the music. You line up the next preset in **Preview**, then **TAKE** it live on the beat, or switch on **Auto** and let DropDeck follow the music by itself.

![DropDeck playing: a preset live on PROGRAM, the next one waiting in Preview, the library below](images/console.jpg)

|  |  |
| --- | --- |
| Platform | macOS 13 or later on Apple Silicon (M1 or later) |
| Current version | 0.10.12 |
| Presets | MilkDrop `.milk` and projectM `.prjm` files, imported by you |
| Sound | Any audio input, or *Mac audio*, the Mac's own sound (macOS 14.2 or later) |
| Control | Mouse and keyboard, MIDI controllers, a phone on the same Wi-Fi |
| Lights | Fixtures over Art-Net or sACN: PARs, washes, pixel bars, moving heads, strobes and the RZ360 tube |
| Built on | MilkDrop, played by libprojectM 4.1.8; see [Acknowledgements and licences](Acknowledgements-and-licences) |
| Downloads | [DropDeck-releases](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest) |

## Features

- **Preview and PROGRAM.** Two monitors sit side by side. Preview shows the preset waiting to go live. PROGRAM shows the currently playing preset. TAKE blends Preview into PROGRAM with a transition, timed to the next beat, bar or phrase.
- **Beat sync.** DropDeck listens to the music, finds the tempo and the first beat of each bar, and times takes, effects and overlays to it.
- **Auto.** Changes presets by itself every set number of beats, bars, phrases or seconds.
- **A managed library.** Presets are copied into DropDeck's own library, checked on your Mac for speed, and tagged automatically by colour, brightness, motion, pace and whether they follow the beat.
- **Overlay layers.** Image, GIF, text and camera layers, eight pads that trigger a picture on screen, and eight FX buttons (strobe, hue, invert, mirrors, quad, kaleido, prism).
- **Lights.** DropDeck can drive lighting fixtures over Art-Net or sACN, any fixture from a GDTF file or made in DropDeck: they follow the picture or its colours, with sixteen Light FX buttons available for effects.

## Who it is for

DropDeck is for anyone putting visuals on a projector or TV behind music: VJs, DJs who want visuals and lights without a second operator, bands, parties and venues. It is meant for shows that need more than entry-level equipment, without full professional software such as Resolume.

## Contents

- Start: [Getting started](Getting-started)
- Playing: [The console at a glance](The-console-at-a-glance), [Preview and PROGRAM](Preview-and-PROGRAM)
- Library: [The preset library](The-preset-library), [Preset Filters and similar looks](Preset-Filters-and-similar-looks), [Checking presets](Checking-presets)
- Sound and Auto: [Beat sync and the Audio tab](Beat-sync-and-the-Audio-tab), [Auto](Auto)
- Picture: [Overlays and pads](Overlays-and-pads), [FX](FX), [Display tab](Display-tab), [Output and the Setup tab](Output-and-the-Setup-tab), [Performance panel and messages](Performance-panel-and-messages)
- Control: [Phone remote](Phone-remote), [MIDI and the X-Touch Mini](MIDI-and-the-X-Touch-Mini)
- Lights: [Lights](Lights), [Rig and fixture types](Rig-and-fixture-types), [Light FX and strobes](Light-FX-and-strobes)
- Reference: [Keyboard shortcuts](Keyboard-shortcuts), [Files, data and logs](Files-data-and-logs), [Troubleshooting](Troubleshooting), [Glossary](Glossary), [Acknowledgements and licences](Acknowledgements-and-licences)

For help with a problem, see [Getting help](Troubleshooting#getting-help). What changed in each version is in the [release notes](https://github.com/iamelwoodblues/DropDeck-releases/releases).
