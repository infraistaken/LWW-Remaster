# LWW Remaster

A free, unofficial fan patch for **The Chronicles of Narnia: The Lion, the Witch and the Wardrobe** (PC, 2005).
Remastered by infra.

> Unofficial fan patch. Not affiliated with or endorsed by Disney, Walden Media or the C.S. Lewis Company.
> Requires the original game. No game files are included, and none of yours are changed.

**[Download the installer (Releases)](../../releases/latest)**

![Campfire: original above, remaster below](images/1-campfire.jpg)

## What it does

- **Widescreen** (16:9, 21:9 and more) with a correct HUD and an adjustable field of view. The original only stretches its 4:3 picture.
- **A steady 60 Hz game, shown as smoothly as your PC allows** (144 Hz and more). Fixes the snowball and other things that went wrong at high frame rates.
- **Light and shade** inside the game's own renderer: path-traced light and shade, ambient occlusion, bounced light.
- **HD textures**, made on your PC from your own game files by an AI upscaler (optional, 5 to 60 minutes once).
- **Controllers** (PlayStation, Xbox and others) with button icons that match the controller you use.
- **"Remaster Settings"** in the game's options menu; every change counts at once.
- Sharper textures at a distance (anisotropic filtering), borderless full screen, an optional frame limit.

## Original and remaster

The same moment of the game: the untouched original above, the remaster below.

![Camp](images/2-camp.jpg)
![The beavers' dam](images/3-beavers-dam.jpg)
![A village](images/4-village.jpg)
![The Witch's castle](images/5-witchs-castle.jpg)
![Lucy](images/6-lucy.jpg)

## Install

1. Download `LWW-Remaster-Setup-1.0.2.exe` from [Releases](../../releases/latest).
2. Run it and choose the game folder (the one with `Narnia.exe`). Tick "HD textures" if you want them.
3. Play as always. Settings: pause, Options, Remaster Settings.

Uninstall: Windows Settings, Apps, "LWW Remaster". Everything the installer added is removed; the game is as before.

## Requirements

- The PC version 1.0.0.1 of the game (the English release; `Narnia.exe` with 3,834,376 bytes). Since 1.0.1 another
  `Narnia.exe` file is fine too if the game inside is the same: the remaster checks the game's code when it starts, and
  if it is a different build the game simply runs as before and tells you once.
- Windows 10 or 11. Path tracing: a graphics card with Direct3D 11. HD textures: a graphics card with Vulkan.

## Problems

Every feature can be switched off in `NarniaFix.ini` in the game folder (for example `PathTracing = 0` or
`FrameInterpolation = 0`). `NarniaFix.log` next to it says what happened. F9 switches the light and shade effects off
and on, to compare with the original.

If the game closed right away when started from the Start menu entry or from "Play now" at the end of the setup,
install 1.0.2: versions 1.0.0 and 1.0.1 started it in the wrong folder.

## Made with

Ultimate ASI Loader (MIT), MinHook (BSD-2-Clause), SDL 3 (zlib), Real-ESRGAN (BSD-3-Clause) and its ncnn Vulkan
version (MIT) with ncnn (BSD-3-Clause), texconv from DirectXTex (MIT). The licences are installed with the patch.

The game, its name, characters and artwork belong to their owners. This page shows screenshots of the game only to
show what the patch changes.
