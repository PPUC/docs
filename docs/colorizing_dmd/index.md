# PPUC Colorizing DMD

PPUC Colorizing DMD is the editor for Serum colorizations of pinball DMD frames. It turns frame
dumps of a ROM into colorized frames, with backgrounds, sprites, dynamic zones, color rotations
and scenes, and exports the `.cROMc` that [libserum](https://github.com/PPUC/libserum) 3.0 and
later plays on a [PPUC/DMD](../ppuc_dmd/index.md), in VPX or in PPUC.

It runs on Windows, macOS (Apple silicon) and Linux, and it is free software (GPLv3 or later).
It replaces the Win32 ColorizingDMD editor by Zed: it opens its projects (CDMD 3.17.3) and
converts them. A project saved in PPUC Colorizing DMD is one project file (`.cdmd`), which the
Win32 editor cannot open.

![The editor with a frame of Attack From Mars: the colorized frame above the original one, the frame list below, comparison masks and backgrounds on the left, the frame's settings on the right](../images/colorizing-dmd/editor.png)

## Download

The packages for Windows, macOS and Linux are on the
[releases page](https://github.com/PPUC/PPUC-Colorizing-DMD/releases) of the editor's
repository. Unpack the zip (Windows, macOS) or start the AppImage (Linux).

## What it does

- **Projects from frame dumps**: a new project from a frame dump of a ROM, more frames added from
  further dumps. Original frames of 128x32, 128x16, 192x64 and 256x64.
- **Coloring**: drawing tools, selections, copy and paste across frames, auto copy, recolor
  helpers, 64-color palettes, color rotations, and HD frames of 256x64 beside the SD ones.
- **Telling frames apart**: comparison masks, dynamic masks for scores and other changing
  content, same frames and common pixels.
- **Sprites and backgrounds**: sprites found in the frames and drawn over them, with their
  detection areas, and backgrounds behind the frame's content.
- **Scenes**: frame sequences played by trigger, with scaling between SD and HD.
- **Checking the result**: the Runtime view shows what libserum renders for a frame, the frame
  tester identifies frames as a machine does, DMD output sends the picture to a real display
  (ZeDMD, PIN2DMD, PinDMD3, Pixelcade and more), and the PuP tester plays the project's PuP pack.
- **Publishing**: the `.cROMc` export, PUP triggers, DOF events, speaker lights for PPUC/DMD and
  a license for the colorization, for example the
  [PPUC Colorization License](../colorization_license.md).
- **Teams**: a project shared by several authors on GitHub, with their changes merged.
- **Plugins**: the editor hosts VPX plugins, and plugins of its own extend it through its editor
  API.

The interface is in English, German and French.

![The Sprites list and the frame's sprites and palette sections](../images/colorizing-dmd/sprites.png)

## Handbook and tutorial

The editor comes with its handbook (`Help -> Handbook`, `F1`) and with a guided tutorial for new
authors, from a frame dump to a published colorization (`Help -> Tutorial`), both in English and
French. They can be read on GitHub as well:

- [Handbook](https://github.com/PPUC/PPUC-Colorizing-DMD/blob/main/handbook/en/README.md)
  ([French](https://github.com/PPUC/PPUC-Colorizing-DMD/blob/main/handbook/fr/README.md))
- [Tutorial](https://github.com/PPUC/PPUC-Colorizing-DMD/blob/main/tutorial/en/README.md)
  ([French](https://github.com/PPUC/PPUC-Colorizing-DMD/blob/main/tutorial/fr/README.md))

![The handbook window](../images/colorizing-dmd/handbook.png)

## Source code

The editor is developed at
[PPUC/PPUC-Colorizing-DMD](https://github.com/PPUC/PPUC-Colorizing-DMD); its README says how to
build it. Questions and ideas are welcome there as issues, or on
[Discord](https://discord.gg/fkkk4MbBn5).
