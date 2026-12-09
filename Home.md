The DropDeck wiki covers everything the app does, top to bottom. It is written for DropDeck 0.10.7; [download the latest release](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest).

DropDeck is a macOS app that plays MilkDrop presets full screen on a second display while you run the show from your MacBook, like a VJ desk. You line up the next preset in **Preview**, then **TAKE** it live on the beat, or switch on **Auto** and let DropDeck follow the music by itself.

![DropDeck playing: a preset live on PROGRAM, the next one waiting in Preview, the library below](images/console.jpg)

|  |  |
| --- | --- |
| Platform | macOS 13 or later, Apple Silicon (M1 or later) |
| Current version | 0.10.7 |
| Visuals engine | libprojectM 4.1.8, patched for DropDeck (LGPL-2.1, linked dynamically) |
| Presets | MilkDrop `.milk` and projectM `.prjm` files, imported by you |
| Audio | Any input device, or *Mac audio* (macOS 14.2 or later) |
| Control | Mouse and keyboard, MIDI controllers, a phone remote over Wi-Fi |
| Lights | LED tubes, PARs, pixel bars and moving lights over Art-Net |
| Downloads | [DropDeck-releases](https://github.com/iamelwoodblues/DropDeck-releases/releases/latest) |

## The big ideas

- **Preview and PROGRAM.** Two monitors sit side by side. Preview is yours alone: try a preset there. PROGRAM is what the audience sees. TAKE blends Preview into PROGRAM with a transition, timed to the next beat, bar or phrase.
- **Beat sync.** DropDeck listens to the music, finds the tempo and the first beat of each bar, and times takes, effects, overlays and Auto to it.
- **Auto.** An auto-pilot that changes presets every so many beats, bars or phrases. Its **Flow** order picks each preset to look and feel close to the last one, like a DJ blending tracks.
- **A managed library.** Presets are copied into DropDeck's own library, checked on your Mac for speed, and tagged automatically by colour, brightness, motion, pace and how they follow the beat.
- **Layers on top.** Logo, image, GIF, text and camera layers, eight pads that pop a picture on screen, and eight FX buttons (strobe, hue, invert, mirrors, quad, kaleido, prism).
- **Lights.** DropDeck can drive lights over Art-Net, the RZ360 LED tubes it starts with or any fixture from a GDTF file or made here: they follow the picture or its colours, with sixteen Light FX buttons on top.
- **Built for live use.** The visuals run in a separate process. If a preset crashes, the controls keep working and the output is back within about a second.

## Who it is for

DropDeck is for anyone putting visuals on a projector or TV behind music: VJs, DJs who want visuals without a second operator, bands, parties and venues. It works with one screen too, playing the output in a window.

## Contents

- [Getting started](Getting-started)
- [The console at a glance](The-console-at-a-glance)
- [Preview and PROGRAM](Preview-and-PROGRAM)
- [The preset library](The-preset-library)
- [Preset Filters, saved looks and Find similar](Preset-Filters-and-similar-looks)
- [Checking presets](Checking-presets)
- [Beat sync and the Audio tab](Beat-sync-and-the-Audio-tab)
- [Auto](Auto)
- [Overlays and pads](Overlays-and-pads)
- [FX](FX)
- [Display tab](Display-tab)
- [Output and the Setup tab](Output-and-the-Setup-tab)
- [Control tab: phone remote and MIDI](Phone-remote-and-MIDI)
- [Lights](Lights)
- [Performance panel and messages](Performance-panel-and-messages)
- [Keyboard shortcuts](Keyboard-shortcuts)
- [Files, data and logs](Files-data-and-logs)
- [Troubleshooting](Troubleshooting)
- [Licences](Licences)
- [Glossary](Glossary)
