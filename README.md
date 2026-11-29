<img width="800" height="333" alt="Title Logo" src="media/Title Logo.png" />







# A Python-based Source Port of Xargon for MS-DOS

<img width="72" height="72" alt="X Logo Small" src="media/X Logo Small.png" align=left />**ARGONED** is a from-scratch, AI-assisted port of **Xargon** (Allen Pilgrim, 1993) to Python and Pygame, built from the C source code the author released in 2008.
It reproduces the original behavior (game logic at ~18.2 Hz, tick-exact demos, menus, FM music, sound) without an emulator.

**The game files are NOT included, and a complete game is required.** The port reads the original data files (`GRAPHICS.XR1`,
`TILES.XR1`, `BOARD_01.XR1`, `SONG_*.XR*`, `AUDIO.XR*`, ...) from the folder where you already have them. It needs the **full registered
version of Xargon (all three volumes)**: the shareware release (Volume 1 only) is not enough. At startup the port checks the folder and
refuses to launch, printing what is missing, if it is not a complete installation:

    This source port requires the full registered version of Xargon to launch.

Use the **original 1993 release of Xargon** (all three episodes; it is freely available, for example on **Classic DOS Games/RGB Classic Games** as **"Xargon v3.0 Registered Version"**). Modified
editions, such as the 2024 "Edit Version" with the level editor and extra levels, are **not supported**: the port still starts
if it detects one, but prints a notice in the console and may look or sound different, or misbehave.

## Comparison Screenshots

<table>
  <tr>
    <th align="center">Original 4:3 (DOS)</th>
    <th align="center">Widescreen 16:9 (Xargoned)</th>
  </tr>
  <tr>
    <td align="center"><img src="media/comparison_vanilla.png" width="400"></td>
    <td align="center"><img src="media/comparison_wide.png" width="400"></td>
  </tr>
  <tr>
    <td align="center"><img src="media/comparison_vanilla_vol2.png" width="400"></td>
    <td align="center"><img src="media/comparison_wide_vol2.png" width="400"></td>
  </tr>
</table>

## Port Features
**The original game, faithfully reproduced:**

<img width="16" height="16" alt="ball_purple" src="/media/ball_purple.png" /> All three volumes of the registered release, with the original game logic at ~18.2 Hz: the demos play back
  tick-exact, and saved games, high scores and the configuration use the DOS game's own files (shared with it).
  
<img width="16" height="16" alt="ball_purple" src="/media/ball_purple.png" /> The original FM music, rendered with the Nuked OPL3 emulator (or a built-in Python engine) and checked against
  DOSBox-X captures; Sound Blaster effects and the PC Speaker.
  
<img width="16" height="16" alt="ball_purple" src="/media/ball_purple.png" /> The volume selector, the blue configuration screen, Ordering Info and every menu, as in 1993.

<img width="16" height="16" alt="ball_purple" src="/media/ball_purple.png" /> Full screen by default, scaled by the graphics card with Vsync; Alt+Enter switches to a window.

<img width="16" height="16" alt="ball_purple" src="/media/ball_purple.png" /> A Windows `.exe` build that needs no Python install.



**Optional enhancements** (all off by default; `--vanilla` forces them off, `Xargoned_Remaster.bat` turns a set on):

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> PORT SETTINGS: the port's own options window, drawn like the original's GAME OPTIONS (main menu, game menu or F9).

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> 384x216 widescreen view, with the same rules and the same HUD.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> 60 or 120 fps (interpolated drawing; the game logic keeps its original rate), a smoothed camera and look-ahead.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> Remastered debris and pebbles physics (four styles), and extra debris from enemies that never bled.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> CRT filters: VGA double scan, scanlines, aperture grille, dot mask and slot mask.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> Yamaha DB50XG General MIDI soundtrack (you can make the recordings yourself from your own game files or use the separate .zip download below).

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> Autofire that keeps each weapon's limits.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> Redefinable keys.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> Gamepad support (SDL standard layout, redefinable buttons). Not yet tested with real hardware: reports are welcome.

<img width="16" height="16" alt="ball_yellow" src="/media/ball_yellow.png" /> Sound Blaster effects without music, when chosen that way on the configuration screen.

## Requirements

<img width="16" height="16" alt="ball_blue" src="/media/ball_blue.png" /> A complete, registered Xargon install (see above).

<img width="16" height="16" alt="ball_blue" src="/media/ball_blue.png" /> **Windows package** (`Xargoned-1.0-windows.zip`): nothing else; Python and Pygame are inside.

<img width="16" height="16" alt="ball_blue" src="/media/ball_blue.png" /> **Source package** (any system): Python 3.9 or newer and `pip install pygame` (tested with Python 3.13 and Pygame 2.6.1 on Windows 11).

<img width="16" height="16" alt="ball_blue" src="/media/ball_blue.png" /> `numpy` is optional (it hardly changes anything: the music is rendered with Nuked or with pure Python).

## Playing
**Windows:** double-click `Xargoned.bat`. It asks for the game folder once and remembers it (`xargon_folder.txt`); if Pygame is missing it
installs it. Inside the `.bat` there is an `EXTRA=` line for fixed options (for example `--scale 4`).
`Xargoned_Remaster.bat` starts the same way with the enhancements on the first time (`--remaster`: widescreen, 120 fps, medium camera with
look-ahead, particles and the DB50XG soundtrack, saved to the settings file; the DB50XG songs need to be in music/gb50xg or music/yamaha folders 
and until then the FM music plays). From then on **PORT SETTINGS** decides, for both launchers.
In the Windows package, `Xargoned.bat` and `Xargoned_Remaster.bat` work the same way without Python, and double-clicking `Xargoned.exe`
works too: it finds the game folder the same way (or asks for it) and starts at the volume selector. Every option below works with
`Xargoned.exe` in place of `python main.py`.

**By hand (any system):**

    python main.py "C:\path\to\Xargon" --selector

`--selector` starts like the original `XRFILE00.BAT`: volume selector, configuration, title, main menu. Without it the port goes straight
to the volume given with `--vol 1|2|3`.

## Soundtrack First Run
The music is the original FM synthesizer (OPL2). It is rendered **only once** and kept on disk (`~/.cache/xargon_port/music`; on Windows,
inside your user folder). There are two engines and the right one is picked automatically (`--music-engine auto|nuked|python`):

<img width="16" height="16" alt="ball_green" src="/media/ball_green.png" /> **Nuked OPL3** (default if `nuked/nuked.dll` loads): the reference emulator, about 6 times faster. The first time you see a
  progress screen while **all the songs of the three volumes** are prepared (26 distinct ones, around 250 MB of cache), so every level or
  loaded game already has its music.
  
<img width="16" height="16" alt="ball_green" src="/media/ball_green.png" /> **Built-in Python engine** (if the DLL is missing or fails to load, or with `--music-engine python`): slower (on an i7 4790K it takes
  ~80 s for the starting songs: intro, levels 1-3 and demos); the rest is prepared while you play.

**ESC skips the wait** (the game starts anyway and those songs play once they are ready). `--console-progress` shows the progress on the
console instead of in the window. To get all the music ready at once: `python main.py "<folder>" --render-music`. Each engine has its own
cache, so switching engines never mixes audio. To rebuild the DLL: `nuked/build_nuked.bat`.

## Controls (as in the original)
Arrows = move, climb, enter doors · Ctrl / Alt / X = jump · Shift / Space = fire (the laser is steered with up/down) ·
Alt+Enter = full screen / window · Esc or Q = game menu · Enter = inventory · F1 = help · F9 = PORT SETTINGS. Saved games, high scores and the original's configuration (sound, music, joystick) are stored in the game folder, or in `--savedir`, in the original's own files (`SAVE_n.XRn` and `CONFIG.XRn`), so the port and the DOS game, played from the same folder, share them. The port's own options (PORT SETTINGS) go to a separate settings file, described below.

## Useful options
`--windowed` (the game starts in **full screen** by default, including the first-run music progress screen; with this option it opens a window
instead) · `--scale N` (window size with `--windowed`, 3 by default) · `--fullscreen-scale fit|integer` (`fit` = as large as the screen allows;
`integer` = whole multiples of 320x200 only, with even pixel rows and bigger black bars) · `--vol 1|2|3` · `--aspect 4:3|1:1` (4:3 = like a monitor of the era) · `--notitle` ·
`--nosb` / `--nosnd` / `--nomusic` · `--music-volume 0-100` / `--sfx-volume 0-100` · `--audio-driver directsound|winmm|wasapi|auto` · `--audio-buffer N` · `--config` (configuration only) ·
`--order` (Ordering Info only) · `--demo` · `--board BOARD_05` (jump straight to a level, for testing) · `--hz 18.2`.
Sound: answering Y to digital sound and N to the music on the blue configuration screen gives Sound Blaster effects without music (the 1993
game ignored that Y and played the effects on the PC speaker; `--vanilla` keeps that).
The picture is scaled by the graphics card with vsync (no tearing); if that cannot start, the game says so on the console and scales it on
the CPU instead. `--renderer cpu` forces the CPU path (same picture, no vsync).

**PORT SETTINGS** (main menu, between ORDERING INFO and EXIT, or F9 while playing; the game menu (Esc) has it too; the main menu also shows the port's version) is the
port's own options window, drawn like the original's GAME OPTIONS: up/down choose, left/right (or Enter) change, Esc closes. The first page has sound and video; MORE OPTIONS... at its end opens the second one (AUTOFIRE, GAMEPAD, REDEFINE KEYS..., REDEFINE BUTTONS..., ORIGINAL SETTINGS, PREVIOUS PAGE). Music,
both volumes, the CRT filter, the particles, autofire, the gamepad, keys and buttons change at once; screen, frame rate, camera and look-ahead apply the next time the game starts (a
notice says so). With the music turned off on the blue configuration screen of that volume (or with --nosb, --nosnd or --nomusic), MUSIC and
MUSIC VOLUME show DISABLED and a notice says why; the same goes for EFFECTS VOLUME when there are no sound effects at all (PC speaker effects keep it). The saved values stay as they were. ORIGINAL SETTINGS puts the enhancements back as in 1993 (the volumes, keys, buttons and GAMEPAD stay). Everything is saved to the settings file
(`%APPDATA%\Xargoned\settings.json` on Windows, `~/.config/xargoned/settings.json` elsewhere), except GAMEPAD, which is the original's joystick setting in `CONFIG.XRn`; an option given on the command line wins for that run.

**Gamepad**: like the original's joystick, it is chosen on the blue configuration screen. With a gamepad connected when the game starts, press C there (after the sound questions) and answer J to "Game controller:  K)eyboard,  J)oystick?"; the summary then says "A joystick" and GAMEPAD (PORT SETTINGS, MORE OPTIONS...) is ON. As in 1993, if the gamepad is not connected the next time, the choice is forgotten ("No joystick"): connect it and press C again, or turn GAMEPAD on in PORT SETTINGS. Controllers known to SDL (Xbox, PlayStation, Switch Pro, 8BitDo and many others) use the standard layout: d-pad or left stick to move, A jump, X fire, START the game menu, BACK pause; in menus A = Enter and B or START = Esc. Other gamepads: buttons 1 and 2 jump and fire, the d-pad (hat) or the first stick moves. The keyboard always works too and comes first for the direction, like the original's joystick. **REDEFINE BUTTONS** (MORE OPTIONS...) changes JUMP, FIRE, MENU and PAUSE (any button or trigger; a button another action had is swapped; Esc on the keyboard cancels; DEFAULT BUTTONS brings A, X, START, BACK back); the directions are fixed. No calibration is needed. The volume selector and the blue configuration screen use the keyboard, as in DOS. If something does not work, run `python main.py --gamepad-test` (Windows package: `Xargoned.exe --gamepad-test` from a console in its folder; `python gamepad.py` does the same) with the gamepad connected: for 30 seconds it shows what SDL sees (name, mapping, buttons and axes as you press them); please include that output in a bug report. A gamepad error never stops the game: it is turned off with one line on the console.

**REDEFINE KEYS** (PORT SETTINGS, MORE OPTIONS...): one key for each game action (left, right, up, down, jump, fire). Out of the box every original key works (arrows, Ctrl/Alt or X to jump, Shift/Space to fire); choose an action, press Enter and then the new key (Esc cancels). A key another action had is swapped. Keys the game uses while playing are reserved and cannot be taken: Esc, Enter, Pause, F1-F12, Q, P, B, S, L, G and N (the window says what each one does). A key given to an action stops counting for the cheats: with Z given to an action, Z three times no longer turns the debug mode on. Menus always use the arrows and the original keys. DEFAULT KEYS brings the original keys back; ORIGINAL SETTINGS does not change the keys, and they work with --vanilla too.

Enhancements (all off by default; the game plays exactly like the original; PORT SETTINGS sets them too): `--screen extended` (384x216 widescreen view while playing, same
rules and same HUD) · `--fps 60|120` (60 or 120 frames per second: moving things are interpolated only when drawn, the game logic keeps the original rate) ·
`--camera light|medium|strong` (with `--fps 60|120`: the picture eases after the original camera, softer scroll starts and stops, always back on the
original camera when it stops; drawing only) · `--look-ahead [PX]` (with a --camera preset: the picture leans PX pixels, default 16, toward where the hero faces and glides when he turns; shots and debris that leave the original screen keep flying until they leave the picture; drawing only) · `--particles [roll|slide|bounce|dos]` (remastered pebbles and enemy pieces: they hit floors, walls, ledges, boxes and clouds, splash into water and acid, burn up in lava with a small flame and fade out, 4 s in all. `roll` = they bounce, lose their speed and stop and sink slowly in water (SETTLE in PORT SETTINGS); `slide` = they land and slide (default); `bounce` = slide with up to two bounces; `dos` = the original fall through everything, with fade and splashes; works at any --fps; drawing only) · `--extra-particles` (with --particles: enemies that never bled in the original throw a few pebbles and pieces too: the purple robot and the ghoul on every hit, mines, fish killed by a torpedo, enemies burned by a fireball; every wall a shot breaks throws pebbles, not just the first; drawing only) · `--crt vga|scanline|aperture|dotmask|slotmask` (CRT FILTER: `vga` = the faint double-scan lines of a 90s PC monitor, `scanline` = one dark line per game row, `aperture` = Trinitron aperture grille, `dotmask` = shadow mask, `slotmask` = slot mask; lines tied to the game rows so they stay even at any size; best at the monitor's native resolution or an exact multiple of it (e.g. 4K DSR on a 1080p monitor); in-between resolutions such as 2880x1620 DSR make the mask coarser and the lines softer; drawing only) · `--autofire` (AUTOFIRE: holding the fire key keeps shooting, as fast as tapping it would allow (every 2 game ticks at most) and only when a shot can come out, so every weapon keeps its limits: lasers on screen per laser upgrade (B and C in the shop), rocks, the submarine's torpedoes, the bee; fireballs still fire one per press, since they cost emeralds; no error buzz while holding; off in demos and recordings; tapping works as always) · `--music db50xg` (Yamaha DB50XG alternative soundtrack, below) · `--show-fps` (drawing statistics on the console) · `--vanilla` (forces every enhancement off). `Xargoned_Remaster.bat` turns them on.
`python main.py --help` lists them all.

## Yamaha DB50XG Alternative Soundtrack (optional, download below)
`--music db50xg` plays a General MIDI version of the 26 songs instead of the FM ones, arranged for the Yamaha DB50XG (`--music opl` is the
original Sound Blaster FM music, the default, and `--vanilla` forces it). **No recordings are included**: You can download them from an external link provided here or create them yourself (just once) and place them in
`music/db50xg/` next to the port (`--music-dir DIR` for another folder; `music/yamaha/` and `--music yamaha`, the names it had before, still work). Any song without a file plays in FM, so the folder can be filled
little by little. While the folder has no recordings at all, PORT SETTINGS keeps MUSIC on ORIGINAL and choosing DB50XG says where the files go.

1. Make the MIDI files from your own game files, with Python and the source package (the tool is in its `tools/` folder): `python tools/cmf2mid.py "<game folder>" midi --balance tools/yamaha_balance.json`
   (26 files, `01 Groove.mid` ... `26 Machine.mid`; they carry loopStart/loopEnd markers).
2. Render them with your synthesizer. With **foobar2000 + foo_midi**: choose the SoundFont you listen with (Yamaha DB50XG), set the loop mode
   used for converting ("other"/conversion loop mode) to **Loop and fade when detected**, then select the 26 files, *Convert* to **Ogg Vorbis**
   (quality 6 or more; 48000 Hz if you can), output folder `music/db50xg`, file name `%filename%`. FLAC and WAV work too.
3. Check them: `python main.py "<game folder>" --check-soundtrack` (or `Xargoned.exe "<game folder>" --check-soundtrack`; `--music-dir` for another folder) lists, for each song, the file, how its loop was cut, whether both passes match and its
   level against the FM music.

<img width="16" height="16" alt="ball_red" src="/media/ball_red.png" /> **Download link for the Yamaha DB50XG Alternative Soundtrack (built from scratch and repackaged by me; put it inside the `Xargoned` folder):** https://drive.google.com/file/d/13thkpSG1W3BMjHjuGBaNQvCUKt-gveVi/view?usp=drive_link

The game finds each song by its content (all three volumes share these 26) and cuts the loop out of the recording: with a looped recording it
takes the second pass (the end's reverb and ringing notes already sound over its beginning, as in the game, so it repeats without a seam); a
recording played once has its tail added over the beginning. The finished loops (cut and brought to the level of the FM music) are kept in the
music cache, next to the FM renders: the first start after adding or changing files prepares them in a few seconds (with a progress screen),
and from then on every song starts instantly. They are uncompressed, about 11.5 MB per minute of loop at 48 kHz (some 520 MB for the 26 songs, 45 minutes of music); deleting
them is safe, they are made again. `--music-volume 0-100` and `--sfx-volume 0-100` set the volumes. The music
choice, both volumes and the folder are also read from a small settings file (`%APPDATA%\Xargoned\settings.json` on Windows,
`~/.config/xargoned/settings.json` elsewhere); options on the command line win for that run.

## Development
The source package has the game's code and these tools: `tools/cmf2mid.py` and `tools/yamaha_balance.json` (the DB50XG MIDI files, above),
`tools/build_exe.bat` (builds the Windows package with PyInstaller: `pip install pygame pyinstaller`, then run it; it also makes the zip to
publish), `tools/Xargoned_exe.bat` (the launcher that goes next to the `.exe`), `tools/collect_licenses.py` (used by the build) and
`nuked/build_nuked.bat` (rebuilds `nuked.dll`).

## Credits and Licenses

<img width="16" height="16" alt="ball_gray" src="/media/ball_gray.png" /> **Xargoned** (c) 2026 Emi, under the **MIT License** (`LICENSE`). The original game's license limits, below, apply to it too.
  Some remaster pieces (the widescreen HUD wings, the slide and bounce debris physics, the water splashes and lava flames) come from
  an earlier experimental prototype by the same author, made with Google's Gemini in AI Studio.
  
<img width="16" height="16" alt="ball_gray" src="/media/ball_gray.png" /> **Xargon** and its source code: (c) 1992-1994 Allen Pilgrim, published under the *Kiloblaster and Xargon Freeware License* (August 4,
  2008): the code may be used in any way, with two limits: do not release a game that resembles Xargon or Kiloblaster, and nothing
  pornographic, illegal or immoral. This port respects those limits: it is the same game, and it requires the original files.
  Xargoned is an independent fan project: it is not affiliated with or endorsed by Allen Pilgrim.
  
<img width="16" height="16" alt="ball_gray" src="/media/ball_gray.png" /> **Icon**: `assets/Xargoned.ico` and `assets/icon_64.png` (the Xargoned logo).

<img width="16" height="16" alt="ball_gray" src="/media/ball_gray.png" /> **Text-mode menu font**: `fonts/VGA8X16_CP437.FNT` is a bitmap conversion of *Px437 IBM VGA 8x16* by VileR (int10h.org, Oldschool PC Font
  Resource), under **CC BY-SA 4.0**; details in `fonts/FONT_LICENSE.txt`. Only that file is covered by that license.
  
<img width="16" height="16" alt="ball_gray" src="/media/ball_gray.png" /> **Nuked OPL3** (c) 2013-2020 Nuke.YKT, under **LGPL 2.1**: the source code (`nuked/opl3.c`, `opl3.h`), the wrapper
  (`wrap_nuked.c`), the build script (`build_nuked.bat`) and the license text (`nuked/LICENSE-LGPL-2.1.txt`) are included;
  `nuked.dll` is that same source compiled for 64 bits, so it can be replaced by your own build. It is optional: without the DLL the port
  uses its Python engine. The music was verified against the real game with DOSBox-X captures.
  
<img width="16" height="16" alt="ball_gray" src="/media/ball_gray.png" /> **Windows package**: it carries Python, Pygame (LGPL 2.1) and SDL 2 (zlib), unmodified, built with PyInstaller. Details and license
  files: `THIRD_PARTY_LICENSES.txt` and the `licenses` folder.
