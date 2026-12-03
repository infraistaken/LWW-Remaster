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
- **Online co-op** (new in 1.1.0): play the game's co-op with a Steam friend on another PC, from the game's own main
  menu (Play Online).
- **HD textures**, made on your PC from your own game files by an AI upscaler (optional, 5 to 60 minutes once).
- **Controllers** (PlayStation, Xbox and others) with button icons that match the controller you use.
- **A launcher** (new in 1.1.0): Play, Play Online, the settings and HD textures in one window, in the game's own art.
- **"Remaster Settings"** in the game's options menu; every change counts at once.
- Sharper textures at a distance (anisotropic filtering), borderless full screen, an optional frame limit.

## Original and remaster

The same moment of the game: the untouched original above, the remaster below.

![Camp](images/2-camp.jpg)
![The beavers' dam](images/3-beavers-dam.jpg)
![A village](images/4-village.jpg)
![The Witch's castle](images/5-witchs-castle.jpg)
![Lucy](images/6-lucy.jpg)

## Playing online

![Playing online](images/7-online-coop.jpg)

1. Both players need the game, LWW Remaster 1.1.0 and Steam (running, logged in, Steam friends). Nothing to buy:
   Steam shows you as playing "Spacewar", Valve's free sample app, which carries the connection.
2. Both: main menu, Play Online. One chooses Host a Game and invites the other; the other chooses Join a Friend.
3. The host chooses Start the Game: both games start again together, then the host picks New Game or Load Game and
   player 2 drops in with Start.

Quit Game takes both back to the main menu; "Leave Online Game" ends it. If one leaves, the other is told and can play
on; player 2 can come back. Without Steam you can connect by address (launcher, Play Online, "Other ways to connect").

## Install

![The launcher](images/8-launcher.jpg)

1. Download `LWW-Remaster-Setup-1.1.0.exe` from [Releases](../../releases/latest).
2. Run it and choose the game folder (the one with `Narnia.exe`). Tick "HD textures" if you want them.
3. Start "LWW Remaster" from the Start menu or the desktop. Settings: in the launcher, or in the game (pause, Options,
   Remaster Settings).

Uninstall: Windows Settings, Apps, "LWW Remaster". Everything the installer added is removed; the game is as before.

## Requirements

- The PC version 1.0.0.1 of the game (the English release; `Narnia.exe` with 3,834,376 bytes). Since 1.0.1 another
  `Narnia.exe` file is fine too if the game inside is the same: the remaster checks the game's code when it starts, and
  if it is a different build the game simply runs as before and tells you once.
- Windows 10 or 11. Path tracing: a graphics card with Direct3D 11. HD textures: a graphics card with Vulkan.

## Problems

Every feature can be switched off in `NarniaFix.ini` in the game folder (for example `PathTracing = 0` or
`FrameInterpolation = 0`). `NarniaFix.log` next to it says what happened (`NarniaFix.previous.log`: the start before;
for a problem online, please send both from both PCs). F9 switches the light and shade effects off and on, to compare
with the original.

If the game closed right away when started from the Start menu entry or from "Play now" at the end of the setup,
install 1.0.2: versions 1.0.0 and 1.0.1 started it in the wrong folder.

## Made with

Ultimate ASI Loader (MIT), MinHook (BSD-2-Clause), SDL 3 (zlib), Real-ESRGAN (BSD-3-Clause) and its ncnn Vulkan
version (MIT) with ncnn (BSD-3-Clause), texconv from DirectXTex (MIT), ENet (MIT), Valve's Steamworks API library
(`steam_api.dll`, as shipped by Steamworks.NET, MIT), the WebView2 SDK (BSD-3-Clause), the fonts Cinzel and EB Garamond
(SIL Open Font License 1.1). The licences are installed with the patch.

The game, its name, characters and artwork belong to their owners. This page shows screenshots of the game only to
show what the patch changes.
