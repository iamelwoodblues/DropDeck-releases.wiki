This page thanks the people and projects behind DropDeck, and lists the licences of what it includes.

## Acknowledgements

DropDeck builds on the vision of the people below, and tries to carry it on.

- **Winamp.** Justin Frankel and Dmitry Boldyrev released the Winamp music player at Nullsoft in 1997. MilkDrop was written for it.
- **MilkDrop.** Ryan Geiss wrote MilkDrop at Nullsoft and first released it in 2001, and it came with Winamp. Its presets, small programs that turn music into moving pictures, are what DropDeck plays. Its source code was later released under an open licence, so others could build on it.
- **projectM.** The projectM development team began projectM in 2003 as an open-source reimplementation of MilkDrop, and keeps it going. DropDeck draws every preset with it. Thanks to Carmelo Piccione, Peter Sperl, Kai Blaschke, Mischa Spiegelmock and everyone else who has worked on it.
- **The preset authors.** Every preset is the work of an artist who wrote it and shared it freely. The pictures DropDeck shows are theirs.
- **Cream of the Crop.** Jason Fletcher curated [Cream of the Crop](https://github.com/projectM-visualizer/presets-cream-of-the-crop) from the community's presets. The projectM team keeps it, and DropDeck's welcome screen offers it.

## Licences

The licences named here are inside the app: in Finder, right-click DropDeck, choose **Show Package Contents** and open `Contents/Resources`.

- **DropDeck** is free to download and use. Its source code isn't public.
- **libprojectM**, which draws the presets, is under the GNU Lesser General Public License 2.1. It sits inside the app as a separate library, in `Contents/Frameworks`, where it can be replaced. Each release on the [releases page](https://github.com/iamelwoodblues/DropDeck-releases/releases) carries its full source, with DropDeck's changes. Its licence is inside the app, with those of the parts it includes: hlslparser, projectm-eval and glm, under the MIT licence; SOIL2, which loads the textures, in the public domain with two of its parts under the MIT and Apache 2.0 licences; and MilkDrop's sound analysis code, under Nullsoft's BSD licence.
- **Fonts**, all under the SIL Open Font License 1.1: Audiowide by Astigmatic (the DROPDECK name), Electrolize by Cyreal (the controls), Space Mono by the Space Mono Project Authors (labels and readouts), and Goldman by the Goldman Project Authors (TAKE, BREAKDOWN, DROP, QUIT, STOP OUTPUT, MANUAL \| AUTO and the line under the logo). Their licences are inside the app, in `Contents/Resources`.
- **Icons**: Phosphor Icons, MIT © Phosphor Icons. The licence is inside the app as well.
- **Rust libraries.** DropDeck is built with open-source Rust libraries, among them egui and eframe by Emil Ernerfeldt, winit, cpal, image, rusqlite, midir, tiny_http, quick-xml and serde. Most are under the MIT or Apache 2.0 licence, a few under the zlib, ISC, Unicode or Mozilla Public License 2.0, and egui's own fonts under the SIL Open Font License and the Ubuntu Font Licence. `Rust-Libraries-Licences.txt` inside the app lists every one with its copyright notice and licence. The library database uses SQLite, which is in the public domain.
- **Presets.** DropDeck includes no presets; the welcome screen points to Cream of the Crop. Most MilkDrop presets carry no licence of their own, and each author holds the copyright in principle. The projectM team, who keep the collection, consider them safe to treat as public domain, and remove an author's presets when asked.
- **Textures.** The texture pack inside the app is projectM's collection of the pictures MilkDrop presets draw with, most of them released with MilkDrop itself.
- **GDTF and MVR** are open standards for fixture and rig files, DIN SPEC 15800 and 15801, begun by MA Lighting, Robe and Vectorworks. DropDeck reads them.
- **Art-Net**: Art-Net™ Designed by and Copyright Artistic Licence Engineering Ltd
