<p align="center">
  <img src="assets/logo.png" width="520" alt="Bugs Bunny: Lost in Time – Back on Track">
</p>

<p align="center">
  <b>Unofficial modern-PC fix for Bugs Bunny: Lost in Time (1999)</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/download-launcher-f58220" alt="Download"></a>
  <a href="https://bblit.cptproton.dev"><img src="https://img.shields.io/badge/website-bblit.cptproton.dev-2b6cb0" alt="Website"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-555555" alt="Windows 10 | 11">
</p>

## About this project

Back on Track is a mod for Bugs Bunny: Lost in Time, the 1999 game. It modernises the PC version, fixes its bugs and makes it run well on today's computers. The game was one of my childhood favourites, but its PC release was never in great shape. I had no big plans for it; at first I was just tinkering with it for myself. But after nearly five months of testing and improving it, I thought releasing it might bring back a little of someone else's childhood too.

## How to install

**Launcher** (recommended) – The easy way: one program that installs the fixed game from your own disc or disc image (so you'll need to own the game). It also launches the game and keeps itself up to date.

**Manual install** (no launcher) – Rather not use the launcher? This ZIP contains just the fix. Copy it into the game you've installed from your own disc – the readme inside explains how. It won't update itself.

Both are on the [Releases](../../releases) page.

## What you need

- To use the mod you need the original game disc, or an ISO image of it – specifically the European 1.0 release.
- Windows 10 or 11 and a graphics card with OpenGL 3.3.

## Supported versions

| Release | | |
|---|---|---|
| **Europe 1.0** | **Supported** | It has newer code than the US 1.6 and supports the most languages. Fixes over the 1.6, among others:<br>• the game quits properly when you close its window<br>• controller setup works reliably<br>• French keyboards get the right keys |
| US 1.6 | Not supported | Digging through the game's files revealed that this is an older build: it identifies itself as "b1.6", it was compiled 16 days before the European 1.0, and it lacks fixes that are already in the European 1.0. Don't let the higher version number fool you. |

**Is my copy the European 1.0?** Its `bugs.exe` (on the disc in `Datas\bin`) is 772,096 bytes, with this SHA-256:

```
74AB71E175A3F186460582CF5B870C2D216FF10D7FEDD683B960AA59269F1BE4
```

To check yours, open PowerShell in that folder and run `Get-FileHash bugs.exe`. The launcher checks it for you as well.

## Presets

<table width="100%">
  <tr>
    <td width="33%" valign="top" align="center">
      <img src="assets/visuals_ps1.jpg" width="100%" alt="The Original PS1 preset"><br>
      <b>Original PS1</b><br>
      as close to the PS1 version as possible
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/visuals_authentic.jpg" width="100%" alt="The Authentic preset"><br>
      <b>Authentic</b><br>
      the original look, with higher resolution, greater draw distance and FPS.
    </td>
    <td width="33%" valign="top" align="center">
      <img src="assets/visuals_modern.jpg" width="100%" alt="The Modern preset, widescreen"><br>
      <b>Modern</b><br>
      Authentic + resolution and aspect ratio appropriate for your monitor
    </td>
  </tr>
  <tr>
    <td colspan="3" align="center">
      <b>Preset settings</b><br>
      Each preset sets these five options in the Video menu. Vsync and fullscreen stay as you set them, and every option can also be changed on its own.
      <table>
        <tr><th></th><th>Original PS1</th><th>Authentic</th><th>Modern</th></tr>
        <tr><th>Render resolution</th><td align="center">480p</td><td align="center">720p</td><td align="center">Native</td></tr>
        <tr><th>Aspect ratio</th><td align="center">4:3</td><td align="center">4:3</td><td align="center">Auto</td></tr>
        <tr><th>View distance</th><td align="center">Original</td><td align="center">Extended</td><td align="center">Extended</td></tr>
        <tr><th>FPS limit</th><td align="center">30 fps</td><td align="center">None</td><td align="center">None</td></tr>
        <tr><th>Softer shadows</th><td align="center">Off</td><td align="center">On</td><td align="center">On</td></tr>
      </table>
    </td>
  </tr>
</table>

## New features

<table width="100%">
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="assets/free_camera.webp" width="100%" alt="Free camera in the warehouse"><br>
      <b>Free camera</b><br>
      Detach the camera and fly it anywhere. You can even lock it in place and keep playing from that angle. Built-in controls let you take screenshots and move fast or slow – perfect for shooting videos too.
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/camera.webp" width="100%" alt="Camera control"><br>
      <b>Camera control</b><br>
      Rotate the camera freely with the mouse or the right stick, with adjustable sensitivity. You choose whether it also turns on its own and whether it swings back behind Bugs. The fixed camera angles some levels force on you can be switched off, too.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="assets/controls.jpg" width="100%" alt="The launcher's controller settings"><br>
      <b>Controls</b><br>
      Classic or modern (WASD) keys, or set up your own. Controller buttons are fully remappable, and rumble works just like in the PS1 version, with adjustable strength. The game recognises Xbox and PlayStation controllers and shows the matching button icons. (For PlayStation controllers, DS4Windows is recommended.)
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/menus.jpg" width="100%" alt="New menus"><br>
      <b>New menus</b><br>
      Redesigned menus that stay faithful to the original. From the main menu you can start a new game, load a save (with screenshots), use save states and change any setting. The game opens with the PS1 language selector, you can skip the intro logos, and quick start takes you straight to the menu.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="assets/progress.jpg" width="100%" alt="Progress"><br>
      <b>Progress</b><br>
      One screen shows how far you've got in every era and level: what you've collected and which abilities you've unlocked. From here you can also jump straight to any level you've unlocked.
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/cheats.jpg" width="100%" alt="Bugs walking on water"><br>
      <b>Cheats</b><br>
      A brand-new Cheats menu: be invincible, walk on water and lava, keep your footing on ice, jump twice or keep jumping, roll without stopping, or make Bugs run and carry crates faster. Every cheat has its own on/off switch.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="assets/warp.jpg" width="100%" alt="Warp"><br>
      <b>Warp</b><br>
      Jump to any level, or any part of one, by picking it from a picture menu.
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/save_states.jpg" width="100%" alt="Save states"><br>
      <b>Save states</b><br>
      Emulator-style save states: save anywhere, even in the middle of a level.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top" align="center">
      <img src="assets/view_distance.jpg" width="100%" alt="The same place with the original and the extended view distance"><br>
      <b>2x view distance</b><br>
      You can see twice as far as in the PS1 version, and characters and objects come out of the fog together with the level. It's on by default in the Authentic and Modern presets. A few levels always keep the original distance: Wabbit on the Run!, Magic Hare Blower, Mine or Mine? (the mine) and Vort "X" Room.
    </td>
    <td width="50%" valign="top" align="center">
      <img src="assets/language_select.webp" width="100%" alt="The PS1 language selector"><br>
      <b>Language selector</b><br>
      The PS1 language selector is back, with all the original languages – plus Hungarian.
    </td>
  </tr>
</table>

## Fixes

**What has changed?** Lost in Time was made for the PlayStation, and the PC version followed a few months later, built for the computers and graphics cards of the day. On today's Windows and hardware it runs into trouble in many places. So the game got a completely new renderer: the picture is no longer drawn by the old PC code but by a new, modern one that follows the PS1 version. The sound handling has been rewritten too, and the controllers, the camera and the menus got plenty of fixes. The main ones are below.

- **Starting the game** – The original needed the CD in the drive and a registry entry written by an old installer – and on modern Windows it often wouldn't even start. This version runs from a single folder on Windows 10 and 11, no installation required. The game's files are never modified: all fixes are applied in memory while it runs.
- **Colours and brightness** – The PC version was roughly half as bright as the PlayStation one, its textures looked washed out and cold, and lighting and transparency blended differently. Colours, brightness and effects now match the PS1 version. Where the port had even recoloured whole levels (some Pirate Years levels, for example), the original darker, dusky colours are back.
- **Graphics glitches** – The PC port was full of small glitches: dark outlines around trees and fences, gaps where surfaces meet, flickering ground in the distance, rabbit-hole rims sunk into the ground and plenty more. Most of these have been fixed.
- **Sound and music** – Some sounds didn't play at all (like the hum of one of the spinning force fields), and some played too fast and too high (Bugs' goodbye to Merlin). Distant sounds were quieter than in the PS1 version. The music restarted every time you died or reached a checkpoint, and sometimes popped up in the pause menu for no reason. The whole sound system has been reviewed and rewritten.
- **Stereo sound** – Left and right were swapped – a sound on your left came from the right – and distant machines all piled up in the middle. A sound also kept its starting volume even as you walked away from it, and sounds out of earshot took up sound slots, so in busy places new sounds were sometimes lost. The stereo picture now follows the PS1 version.
- **Characters and objects** (shadows, Hazel's hair, see-through objects) – Bugs' shadow and feet sank into the ground, especially on slopes, and shadows were drawn across other characters. Witch Hazel's hair covered her eyes. Some objects showed through things in front of them, or the other way round. Each of these was fixed by hand and checked against the PS1 version.
- **Menus and text** (PS1-style dimming and colours) – The pause menu now dims the screen like in the PS1 version instead of covering it with a grey veil, and unselected items use the PS1 colours. The text at the bottom of the title screen is no longer oversized or glaring white.
- **Controllers** (Xbox and PlayStation, plug in any time) – The old PC version barely worked with modern controllers. Now both Xbox and PlayStation (DualShock 4) controllers work, using the PS1 button layout, and you can plug one in mid-game.
- **Stability and debugging** (log file and replayable recordings) – The game runs reliably on modern hardware. It writes a log file of any errors, and an optional built-in recorder captures Bugs' movement, so any session can be replayed and bugs are much easier to track down.
- **Camera** (no more jumping near walls) – Near walls and objects, the original camera kept snapping in for a split second, which made the picture jerk.

Every fix in detail: [website](https://bblit.cptproton.dev/#javitasok) · [CHANGELOG.md](CHANGELOG.md)

## FAQ

<details>
<summary><b>Why is EUROPE 1.0 the only supported version for now?</b></summary>

Because it has the newest code and the most languages – the US version's code is simply older. The new renderer and the fixes had to be built for one specific version, and this was the best one to start with. Other versions are next on the roadmap: I'm working on making the mod independent of the game's original program file, and once that's done, more releases can follow.
</details>

<details>
<summary><b>Will there be a Linux version?</b></summary>

For a Linux version, the whole game has to be reverse engineered first. That's still a lot of work, and I don't know what obstacles lie ahead. So: I'm working on it, and if I manage it, there will probably be a Linux version – but no promises.
</details>

<details>
<summary><b>What doesn't work yet?</b></summary>

Some integrated GPUs (older Radeons, for example) still have performance issues. Making a program this old run perfectly everywhere is really hard. Most budget machines have integrated Intel graphics, so I prioritised those.
</details>

<details>
<summary><b>Can I send you a bug report?</b></summary>

Yes, please! The bug report button in the launcher creates a ZIP with the log files I need to track down the problem – just attach it to an issue on GitHub. Even better, turn on recording first (in the game: Settings → Debug → Recording). It captures Bugs' movement, so I can replay exactly what you saw.
</details>

<details>
<summary><b>Where is the source code?</b></summary>

The source code will be released with version 1.0. Until then, I need your feedback to iron out the remaining bugs, and I'd rather not have half-finished code floating around.
</details>

<details>
<summary><b>Will you do the same for Bugs Bunny &amp; Taz: Time Busters?</b></summary>

No! I'll leave that job to someone else. :)
</details>

## Reporting a bug

Found a bug? The launcher helps you gather everything needed to fix it.

1. **Turn on recording** – If you can make the bug happen again, turn on Settings → Debug → Recording in the game and play that part once more. It doesn't record video, just Bugs' movement, so I can replay exactly what you saw.
2. **Create the report** – Click **Bug report** in the launcher. If you have a recording, tick the last few levels where the bug happened.
3. **Get the ZIP** – The launcher saves a ZIP to the reports folder in your game folder. It contains the log file, your settings and the recordings you selected.
4. **Open an issue** – Open a new [issue](../../issues/new/choose), describe what happened and attach the ZIP.

**Tip:** GitHub only accepts attachments up to 25 MB. If your ZIP is larger, upload it to a file-sharing service such as Google Drive or OneDrive and paste the link into the issue. You'll need a free GitHub account.

## Credits

Made with the help of the [BugsDecomp](https://github.com/quantumdude836/BugsDecomp) project by quantumdude836.

## Terms of use

Free to use and to share unchanged; not for sale and, for now, not to be modified. See [LICENSE.md](LICENSE.md).

---

<sub>Bugs Bunny and Looney Tunes are trademarks of Warner Bros.; the original game was made by Behaviour Interactive and published by Infogrames. This is an unofficial fan project, not affiliated with any of them.</sub>
