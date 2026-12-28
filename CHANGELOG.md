# Changelog

## Beta 1.1 – Version support

### Static recomp is complete
- The mod now has its own program, BBLIT.exe. The original bugs.exe has to stay in the folder because the game's data comes from it, but the mod never launches or changes it.

### Version support
- The North American 1.6 and the Russian 1.6 (CITY) releases now work too, not just the European 1.0.
- Disc images that carry the same game under a different label, now install as well.
- If the launcher doesn't know your disc but everything the game needs is on it, it can still be installed, with a warning that nobody has tested it.
- Every release gets the same game: the improvements the European version had over the American one are now there for everyone.

### Russian release
- You can choose between English and Russian, and the new menus are in Russian too.
- Russian letters no longer run into each other.
- The logo on the title screen no longer has a black box behind it.

### Launcher
- The animation at the end of an install or update now plays properly: the rabbit hole closes, then opens on the launcher. Before, the window disappeared and a new one popped up seconds later.
- If an install fails or you cancel it, everything it copied is removed, even at the very last step, so you can try again in the same folder.
- If the chosen folder already has a game in it, or there isn't enough space, the installer tells you right away, not only after you press Install.
- The loading text and the installer's own error messages now follow the language you chose.
- The terms of use are shown properly, without stray symbols.

### Small things
- The log file is now in English, which makes bug reports easier to read.
- The warning on the Save states screen now fits in 4:3 in French and German.

**Updating:** the launcher does everything by itself. If you use the ZIP, delete the old `bin\dsound.dll` after extracting the new files, and start `bin\BBLIT.exe`.

## Beta 1.0.1

### Mine or Mine?
- The mine now always uses the original view distance, so nothing floats in the dark in the distance.
- The golden carrot that couldn't be picked up on the last mine cart ride can now be collected.
- The rails no longer disappear under the planks near the cart.
- In Pirate's Cove, the ground no longer shows through the giant shells.
- The torch in Bugs' hand is no longer silent.

## Beta 1.0 – first public release

Made for the European 1.0 PC release of the game; other releases are not supported.

### Fixes to the original PC version
- **Starting the game:** The original needed the CD in the drive and a registry entry written by an old installer – and on modern Windows it often wouldn't even start. This version runs from a single folder on Windows 10 and 11, no installation required. The game's files are never modified: all fixes are applied in memory while it runs.
- **Colours and brightness:** The PC version was roughly half as bright as the PlayStation one, its textures looked washed out and cold, and lighting and transparency blended differently. Colours, brightness and effects now match the PS1 version. Where the port had even recoloured whole levels (some Pirate Years levels, for example), the original darker, dusky colours are back.
- **Graphics glitches:** The PC port was full of small glitches: dark outlines around trees and fences, gaps where surfaces meet, flickering ground in the distance, rabbit-hole rims sunk into the ground and plenty more. Most of these have been fixed.
- **Sound and music:** Some sounds didn't play at all (like the hum of one of the spinning force fields), and some played too fast and too high (Bugs' goodbye to Merlin). Distant sounds were quieter than in the PS1 version. The music restarted every time you died or reached a checkpoint, and sometimes popped up in the pause menu for no reason. The whole sound system has been reviewed and rewritten.
- **Stereo sound:** Left and right were swapped – a sound on your left came from the right – and distant machines all piled up in the middle. A sound also kept its starting volume even as you walked away from it, and sounds out of earshot took up sound slots, so in busy places new sounds were sometimes lost. The stereo picture now follows the PS1 version.
- **Characters and objects:** Bugs' shadow and feet sank into the ground, especially on slopes, and shadows were drawn across other characters. Witch Hazel's hair covered her eyes. Some objects showed through things in front of them, or the other way round. Each of these was fixed by hand and checked against the PS1 version.
- **Menus and text:** The pause menu now dims the screen like in the PS1 version instead of covering it with a grey veil, and unselected items use the PS1 colours. The text at the bottom of the title screen is no longer oversized or glaring white.
- **Controllers:** The old PC version barely worked with modern controllers. Now both Xbox and PlayStation (DualShock 4) controllers work, using the PS1 button layout, and you can plug one in mid-game.
- **Stability and debugging:** The game runs reliably on modern hardware. It writes a log file of any errors, and an optional built-in recorder captures Bugs' movement, so any session can be replayed and bugs are much easier to track down.
- **Camera:** Near walls and objects, the original camera kept snapping in for a split second, which made the picture jerk.

### New features
- **Preset settings:** Three presets: Original PS1, Authentic and Modern. Each preset sets five options in the Video menu. Vsync and fullscreen stay as you set them, and every option can also be changed on its own.
- **2x view distance:** You can see twice as far as in the PS1 version, and characters and objects come out of the fog together with the level. It's on by default in the Authentic and Modern presets. Three levels always keep the original distance: Wabbit on the Run!, Magic Hare Blower and Vort "X" Room.
- **Free camera:** Detach the camera and fly it anywhere. You can even lock it in place and keep playing from that angle. Built-in controls let you take screenshots and move fast or slow – perfect for shooting videos too.
- **Camera control:** Rotate the camera freely with the mouse or the right stick, with adjustable sensitivity. You choose whether it also turns on its own and whether it swings back behind Bugs. The fixed camera angles some levels force on you can be switched off, too.
- **Controls:** Classic or modern (WASD) keys, or set up your own. Controller buttons are fully remappable, and rumble works just like in the PS1 version, with adjustable strength. The game recognises Xbox and PlayStation controllers and shows the matching button icons. (For PlayStation controllers, DS4Windows is recommended.)
- **New menus:** Redesigned menus that stay faithful to the original. From the main menu you can start a new game, load a save (with screenshots), use save states and change any setting. The game opens with the PS1 language selector, you can skip the intro logos, and quick start takes you straight to the menu.
- **Progress:** One screen shows how far you've got in every era and level: what you've collected and which abilities you've unlocked. From here you can also jump straight to any level you've unlocked.
- **Cheats:** A brand-new Cheats menu: be invincible, walk on water and lava, keep your footing on ice, jump twice or keep jumping, roll without stopping, or make Bugs run and carry crates faster. Every cheat has its own on/off switch.
- **Warp:** Jump to any level, or any part of one, by picking it from a picture menu.
- **Save states:** Emulator-style save states: save anywhere, even in the middle of a level.
- **Language selector:** The PS1 language selector is back, with all the original languages – plus Hungarian.

### Renderer and frame rate
- A new renderer of our own: the game shows the same things as before, but the drawing is made for today's graphics cards. It needs OpenGL 3.3; if your PC lacks it, or the game is not the European 1.0 release, an error message tells you what is missing.
- Widescreen (16:9, 16:10, 21:9) with the right field of view, an internal resolution of up to 4K, and text that grows with the resolution.
- The game still runs at 30 steps per second, as in the PS1 version, but extra frames are drawn between the steps, so motion is smooth and in step with your monitor (at 60, 120 and 240 Hz too). Optional FPS cap (30 / 60 / 120 / 240), and vsync can be turned off.
- The window can be resized; Alt+Enter or F11 gives borderless fullscreen. The game remembers the window's size and position.
