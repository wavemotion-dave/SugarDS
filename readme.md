# SugarDS
![image](./arm9/gfx_data/splash.png)
![image](./png/keyboard.png)

SugarDS is an Amstrad CPC 646 and 6128 Emulator for the DS/DSi

The Amstrad CPC was released in 1984 and competed with the ZX Spectrum and C64 
in the UK and Eastern EU. Although a latecomer to the market, the solid engineering
"all-in-one" design gathered support. There are still many fans of the system today
and plenty of great homebrew games that fully take advantage of the system strengths.

This emulator is not perfect - but it should be capable enough to render most games
playable on the tiny handheld so you can get your Amstrad gaming on-the-go!

# Donations Welcome (but never required!)

These hobby emulators have been a labor of love. An embarassing amount of development time has gone into it as I've strived to provide an enjoyable retro experience on the DS handheld. It's free to use and always will be, however if you feel inclined to buy me a virtual coffee for the effort, that would be beyond amazing!

[<img src="https://github.com/user-attachments/assets/ab67686c-2168-46a3-b39f-77b5f5fef5d0">](https://ko-fi.com/wavemotiondave)

Features :
-----------------------
* Emulates CPC 464 (64K) and CPC 6128 (128K) with 512K of extended RAM available (1024K extended RAM for DSi).
* Loads .SNA and .DSK files up to 800K total length (single and double sided).
* Plus2CPC Cartridge Support to load .CPR files up to 512K (note, this is not a plus/GX4000 emulator but will handle cart files provided they don't require plus-features).
* Dandanator Cartridge Support - Enough for Sword of Ianna and Los Amores de Brunilda and most compilation packs. Rename files to .dan to load into the emulator properly.
* Emulates CRTC Type 3 roughly - with provisions to handle split screen, rupture, smooth vertical scroll and a reasonable facsimile of smooth horizontal scroll.
* Full button mapping - supporting all 3 possible joystick buttons of the Amstrad as well as mapping buttons to keyboard keys.
* Full touch-screen Amstrad keyboard styled after the colorful CPC 464.
* Save / Load state so you can pick up where you left off.
* Full support for the Spanish CPC 472 machine with the extra 8K of memory! :)

Copyright :
-----------------------
SugarDS is Copyright (c) 2025-2026 Dave Bernazzani (wavemotion-dave)

Bits of pieces of this emulator have been glued and attached from 
a large number of sources - along with a healthy amount of code by 
this author to pull it all together. Although it was hard to trace 
everything to the original sources, I believe all sources have 
released their material under the GNU General Public License and, 
as such, the SugarDS emulator follows suit.

If I've misrepresented any previous authors work here, please
contact me and I'll put it right.

* CrocoDS: CPC Emulator for the DS - Copyright (c) 2013 Miguel Vanhove (Kyuran)
* Win-CPC: Amstrad CPC Emulator - Copyright (c) 2012 Ludovic Deplanque.
* Caprice32: Amstrad CPC Emulator - Copyright (c) 1997-2004 Ulrich Doewich.
* Arnold: Amstrad CPC Emulator - Copyright (c) 1995-2002, 2007 Andreas Micklei and Kevin Thacker
* CPCEC: Amstrad CPC Emulator - Copyright (c) 2020-2025 CNGSOFT

As far as I'm concerned, you can use this code in whatever way suits you provided you 
continue to release the sources under the original copyright notice (see below) which
appeared to be the intention of all the pioneers who came before me.

The sound driver (ay38910) are libraries from FluBBa (Fredrik Ahlström) 
and those copyrights remain his.

Royalty Free Music for the opening jingle provided by Anvish Parker

lzav compression (for save states) is Copyright (c) 2023-2025 Aleksey 
Vaneev and used by permission of the generous MIT license.

The Amstrad CPC logo is used without permission but with the maximum
of respect and love. Thank you Alan.

The SugarDS emulator is offered as-is, without any warranty.


BIOS Files :
-----------------------
Following in the footsteps of virtually all other Amstrad CPC emulators, the BIOS
files are included in the emulator and don't need to be sourced by the user. This
is according to a note from Cliff Lawson:

"If you are the author of such an emulator then you don't need to write and ask me for 
Amstrad's permission to distribute copies of the CPC ROMs. Amstrad's stance on this is
that we are happy for you to redistribute copies of our copyrighted code as long as 
a) copyright messages are not changed and 
b) either in the program or the documentation you acknowledge that "Amstrad has kindly 
given it's permission for it's copyrighted material to be redistributed but Amstrad 
retains it's copyright."

So the Amstrad CPC BIOS files are still copyrighted by Amstrad - in whatever form
that may exist. If you are in an official capacity as the copyright owner of the 
BIOS files and wish these stripped from the emulator, please contact me and I'm 
happy to do so!  Otherwise - many thanks for the indirect permission to use them.

ParaDOS 1.2 is Copyright (c) 2015 by BitWise Systems and was created by Richard Wilson of WinAPE fame.

## Original Copyright Notice for the Software (not BIOS files)
```
This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 59 Temple Place, Suite 330, Boston, MA  02111-1307  USA
```

Main Menu :
-----------------------
After the emulator launches (unless you've directly launched a game via Twilight Menu++), you will be 
presented with the main menu screen. From here you can load up a disk or cart file to play.

![image](./png/mainmenu.png)

Filenames can be no longer than 160 characters (and the DS can only display 32 at a time and will scroll
the title of a game as needed) - so please keep your filenames on the shorter side. You can have no more 
than 1024 game files in a directory - but can have as many directories as you want.

Loading Games :
-----------------------
When loading games, you can use the SELECT button on your DS to toggle a game between 'like' (yellow heart) 
and 'love' (red heart). These will auto-persist so you can always come back and find your favorite games.

![image](./png/loadgame.png)


Configuration :
-----------------------
There is quite a few configuration options that you can explore. Some options are global for the emulator
and some are specific to one game. Please note that the options are associated with the filename (e.g. your
.dsk file on the SD card) of the game you are playing. If you change the filename, the options will have
to be re-entered.

![image](./png/options.png)
![image](./png/global.png)

When you change options, you must hit the START button on the DS to save out the new configuration to your SD card. 
Otherwise the options will only work for this game play session.

If you are playing a game like Robocop, Chase HQ or Manic Miner which hits the AY sound chip hard to produce "speech" or 
similar digitizied effects, you should set the **Sound Driver** to 'WAVE DIRECT'. This is a bit more taxing on the emulator
but it will render speech and other digitized effects quite well.

Because the emulator is doing line-based (vs cycle-based) emulation, the accuracy is only to that of a scanline and sometimes small tweaks are 
necessary to get games running as close as possible to real hardware.

One option that can be handy for certain ladder or maze games is the D-Pad "Slide-n-Glide" which was designed originally for my ZX Spectrum emulator and
specifically for Chuckie Egg. Sometimes with climbing/maze games it's hard to make the exact turn onto a ladder. With 'Slide-n-Glide', the controls will be
more forgiving by continuing to move in the Left/Right or Up/Down direction for a few more frames while another direction is pressed. This makes it much (much!)
easier to navigate onto and off of ladders in games like Chuckie Egg... Maze Games (pacman, etc) also benefit.

Key Mapping :
-----------------------
Any of the non shoulder buttons can be mapped to any joystick button and/or keyboard key.

![image](./png/keymap.png)

The shoulder buttons are special:

Shoulder button L + D-Pad for offset
Shoulder button R + D-Pad for scale (turn off auto-scale)

In addition, pressing the Left+Right Shoulder Buttons and holding X for a half second will swap the LCD screens top/bottom. Remember, the DS is only touch-sensitive on the bottom screen so touching the top won't do anything.

Also, pressing Left+Right Shoulder Buttons and holding Y for a half second will toggle the 320/640 pan-and-scan mode. Useful if you want to render some hard to read text before returning to gameplay.

Pan/Scan and Offset Handling :
-----------------------
Sadly, the DS screen at 256x192 pixels is no match for the Amstrad CPC which utilizes one of three modes:

* Mode 0: 160x200 in 16 colors
* Mode 1: 320x200 in 4 colors
* Mode 1: 640x200 in 2 colors

Further, the 200 vertical pixels is often extended via programming techniques that allow for even more vertical 
resolution - I've seen some games like Bomb Jack Extra Sugar and the official Ocean Donkey Kong that utilize as
much as 256 pixels of vertical resolution - and we simply can't display that many pixel rows on our poor DS.

And, if that wasn't complicated enough... the Amstrad CRTC chip can be programmed to vary the horizontal rendering
as well... so the poor DS really has a lot to cope with!

To that end, you will have to get creative and understand the tools available in the emulator to help you get the
game running as best we can. This includes Pan Up/Down, Offset and Pan-and-Scan features I've added to this emulator.

Of primary importance is the L/R buttons to shift/scale the screen as the Amstrad
CPC will often utilize more pixels than the DS has resolution (192 vertical pixels)
so you will be forced to either compress (squash) the screen or else position the 
screen carefully and map one of the buttons to PAN UP or PAN DOWN the screen briefly.

This works really well for games that show status or score at the top or bottom of 
the screen but otherwise doesn't really affect the main gameplay area. I tend to use the X button
to PAN UP or PAN DOWN depending on where the score/status portion of the screen is displayed
for a given game.  Some games you may want to map one button to PAN UP and another to PAN DOWN 
and keep the central part of the game visible on the main display. Experiment and you should be able
to find combinations that allow a great many Amstrad CPC games to play well enough to enjoy!

![image](./png/scale1.png)
![image](./png/scale2.png)

Another tool in the toolbox is Pan-and-Scan mode. When this is enabled in the main options for a
given game, two little left/right arrow icons appear on the title bar in the touch-screen area.

![image](./png/panscan.png)

This scales the screen 1:1 but that means some graphics will be off the left/right sides of the 
DS display. touching the title bar anywhere near the arrows (the hit-box here is much larger than
the arrow indicators) you can shift the screen left/right. This makes playing some adventure games
easier as you can more cleanly read the text rendering and the panning left/right can be done at 
lesiure. This will allow games like Orion Prime to be playable so you can actually read the emails 
you're getting in-game.


DISK Support :
-----------------------
.DSK files up to the maximum allowed by 3.5" drives using PARADOS is roughly 720K. Most
disks should auto-load but if your disk does not, it should provide a catalog of the
possible filenames that could be used to run the program. One trick is to include
the command you want to run in the filename of the .DSK file itself. That helps the
auto-type detection algorithm. To force a very specific run command, place the name
of the Amstrad CPC file you wish to run in double brackets like this:

"Orion Prime 3_5 Inch Disk [[ORION]].dsk"

This when that .dsk file is loaded, the emulator will sense what's between the double
brackets and issue the proper RUN "ORION" command

For CPM based games, you can use [[CPM]] in the title to automatically run the |CPM command.

Note that sometimes one disk version of a game won't load properly but a different version will.
Keep looking - you're very likely to find a version that will load and play correctly. Such is
life with emulation and potentially dodgy disk dumps.

Cartridge Support :
-----------------------
Although .CPR cartridges up to 512K are supported, this is not a CPC+ (plus) emulator.
So games like ALCON 2020 work fine... as do any other .CPR games that do not specifically
utilize the GX4000 or Amstrad CPC+ (plus) graphics capabilities. 

Dandanator Support :
-----------------------
Mainly to run three games - Sword of Ianna, Gomilandia and Los Amores de Brunilda. 
Rename those .rom files as .dan files so that they will be loaded as Dandanator 
files within the SugarDS emulator. Most compilation packs should also run but there
are a couple that don't yet work. Note that we do not support Flash writes on these
carts - but the games themselves should be playable and you can use the normal 
emulator save/load states to save your progress.

SNA Support :
-----------------------
Memory snapshots are supported for both 64K and 128K machines as well as expanded 576K machines.
You should strongly prefer to use .DSK or .CPR (or .DAN) files as snapshots cannot save data nor can they multi-load
and the .dsk emulation is fast enough that the difference between a disk load and a snapshot load is just a few
extra seconds. Think about how long it took to load stuff from cassette/disk when we were kids ... we're so spoiled now!

Extended ROM Support :
-----------------------
The Amstard CPC was designed to be extensible - to that end, a number of 16K ROM slots are available that can be utilized
by the system. The first and last slots are already spoken for - this contains the Locomotive BASIC and the AMDOS/PARADOS
operating system.  SugarDS supports a single additional ROM extension that is placed in Slot 6 - this can be used to have
an extension like Utopia or the Diagnostics ROM available. Name your 16K file as Sugar06.rom and place in /roms/bios or
else place in the same directory as the emulator itself. Most users will never use this - but it's there!

What to Try if a Game Won't Run :
-----------------------
Try these in the order listed:
* Change the CRTC Driver from 'NORMAL' to 'FORGIVING' and reload the game.
* Change AUTOLOAD to 'NO' and do a CAT to see the files on the disk. It might be auto-picking the wrong file.
* Change Sound Driver to 'WAVE DIRECT' if you hear squeals or other noises during the game that might be digital playback.

Known Issues :
-----------------------
* Imperial Mahjongg runs but is hitting this emulator hard and causing glitching problems.
* Sugar City has graphical glitches top/sides. You can position and stretch the screen to largely push these off the LCD so they aren't as distracting. Cause is likely inaccurate CRTC emulation.
* SymbOS will run but you should prefer to use the 512K .CPR which contains the full Operating System and doesn't have quirky load issues due to FDC emulation inaccuracies.

Version History :
-----------------------
Version 1.7 - 15-Dec-2026 by wavemotion-dave
* AY sound driver silence is now 0 to avoid pops/clicks.
* Z80 timing improvements and fix for INDR. Added undocumented flag support. Turrican now runs properly without hacks.
* Improvements to the CRTC driver. Pinball Dreams, Out of this World and Druid II - Enlightenment now display properly. Most games now use the accurate/strict driver and the 'Forgiving' one is just for a few stubborn games.
* Arkanoid II timing hack removed - new CRTC driver runs it fine.
* Fix for multi-secor read/write on the FDC driver. Fixes Crime of the Abbey, R-Type 128K, Chips Challenge and a few other games so they load correctly.
* Megablasters hack removed - latest FDC driver will load any version without problems.
* KEY_X is now defaulted to pan down.
* Other smaller fixes and improvements as time permitted.
* Version 1.7a hotfix: Fix for Imperial Mahjong so it doesn't cause future games to not boot.
* Version 1.7a hotfix: Cart buffer properly sized so we don't overflow memory.
* Version 1.7a hotfix: 32K render with Pan/Scan now correct.

Version 1.6 - 22-Oct-2026 by wavemotion-dave
* Hotfix for DS-Lite/Phat save of configuration and save states. Compression algorithm could run out of memory!

Version 1.5a - 10-Dec-2025 by wavemotion-dave
* Hotfix for DS-Lite/Phat build so it doesn't crash on loading a new game!

Version 1.5 - 29-Nov-2025 by wavemotion-dave
* DSi now has a full 1024K of extra CPC emulated RAM that does not interfere with the Disk/ROM memory area. DS-Lite still only has 512K of expanded CPC RAM.
* Improved Z80 CPU timing - good enough now that I no longer need the old 'CPU Adjust' configuration option which has been removed.
* Improved Dandanator support for poor-man 'ROMBOX' functionality. Most game compilation packs now work.
* Improved disk swap so the 'ready' signal is delayed a bit which seems to improve Infocom games when swapping in/out the save disk.
* Support for a single 16K Extended Upper ROM - name as Sugar06.ROM and place in /roms/bios or in the same directory as the emulator.
* Added DIAGONALS as a d-pad option in configuration. General configuration cleanup.
* Switched to ParaDOS 1.2 (was using v1.1)

Version 1.4 - 19-Nov-2025 by wavemotion-dave
* DSi now double-buffers LCD rendering for smoother performance and syncs to true 50Hz refresh.
* Added Favorites system - use SELECT when loading games to toggle between like/love.
* Added new 130% rendering speed as a per-game option.
* Improved key map handling - all virtual Amstrad CPC keys are now mappable to the NDS keys.
* Added vertical jitter handling - improves look of vertical compression making games like Tempest look much improved when scaled.
* Improved save state support - AY music is properly restored when loading an old save state.
* Added instructions for use on first boot of the emulator.
* Switched to O3 optimization for a few more frames of performance.
* Lots of other small improvements and cleanups under the hood as time permitted.

Version 1.3 - 13-Sep-2025 by wavemotion-dave
* Use [[CPM]] in title of .dsk file to launch game via |cpm
* Improved FDC emulation so games like BAT load
* Improved PPI emulation so keyboard scanning works in games like Barbarian
* Fixed the map keys handling so changing the first key slot doesn't always revert back to 'A'
* Other minor improvements and tweaks under the hood.

Version 1.2 - 22-Jun-2025 by wavemotion-dave
* Less pops clicks when going in/out of selecting games.
* Cleaner/Faster Disk Writes (less pause, better "DISK WRITE" notification)
* Improved Z80 timing - found a few more instructions that needed timing tweaks.
* Improved CRTC emulation - fixed regression on Pinball Dreams, etc. Back to emulation of Type 3.
* Fix for two-sided drive signal for FDC (nothing seemed to be affected by this... but better to be accurate).
* Improved pan/scan for Mode 2 - auto-center and smoother scroll.
* Improved offset handling - cleaner 1 pixel move and faster press-and-hold.
* Added ESC as a possible key map.

Version 1.1 - 18-Jun-2025 by wavemotion-dave
* New 'Advanced' CRTC driver that renders Prehistorik II and Super Cauldron (among others) playable. Should auto-detect.
* Megablasters 2020 Re-release (ENGLISH) is now supported - start by loading Disk A (Disk 0).
* SNA snapshots can now be up to 576K of RAM memory.
* Improved Mode 2 driver to better render graphics on the small screen.
* Improved Mode 0/1 driver so we don't swap too quickly between modes (less screen flash/shifts).
* Improved all CRT rendering so we have less graphical issues especially when moving from screen to screen. Games like Monty on the Run are good examples of how clean this is now.
* Lots of other little cleanups and improvements as time permitted.

Version 1.0 - 13-Jun-2025 by wavemotion-dave
* Improved Z80 / CRTC timing so more games run more correctly.
* Improved Mode 2 rendering so it's a little better positioned 'compressed' on the DS screen.
* Improved default key mapping that maps Y button to Joystick Fire 2 (used by many homebrews).
* Another round of improvements for FDC handling of two-sided disks. Orion Prime no longer warns of disk issues, Batman Forever 3.5" loads.
* Fixed the sound mute handler so that there are less frequent pops/clicks when loading up new games.
* Improved auto-load detection - more disks load the correct file more often.
* Lots of small cleanups and commenting of the code.

Version 0.9 - 08-Jun-2025 by wavemotion-dave
* Fix disk write-back so it doesn't potentially corrupt a .dsk file! Sorry about that.
* Improved save/load state so it preserves Dandanator carts and Extended Memory > 128K.
* More robust CRTC handling to fix games like Hypernoid Zero, Galactic Tomb 128K and Bomb Jack Extra Sugar.
* You can now put [[cmd]] in the title of the .dsk file to force a RUN command.
* Other cleanups, minor timing improvements and fixes as time allowed.

Version 0.8 - 06-Jun-2025 by wavemotion-dave
* Tweaks to the Z80 core timing to get it closer to real Amstrad performance. Fewer graphical glitches in games.
* Improved two-sided disk support.
* Memory expansion up to 512K is now supported - Mighty Steel Fighters now runs.
* Dandanator support for cart-banking (only - no EEPROM writes).
* Screen dimming of bottom screen added.
* Other minor cleanups and fixes as time allowed.

Version 0.7 - 04-Jun-2025 by wavemotion-dave
* Double sided disks now supported. Orion Prime in 3.5" floppy works!
* Disks now auto-persist back to the SD card when written.
* CPU Z80 timing improved - more games run more correctly.
* Better auto-filename support for launching disk games.
* Number pad added - press the number pad icon on the main keyboard.
* Mode 2 support improved - use PAN or COMPRESSED mode and upper screen region (the Amstrad Logo area) to pan.
* New Amstrad Croc top screen available - use Global Settings.
* Improved auto-scale in the X (horizontal) direction.
* Minor tweaks and bug fixes as time allowed.

Version 0.6 - 02-Jun-2025 by wavemotion-dave
* Cartridge .CPR support up to 512K
* Disk support is now up to 3.5" 80-track maximums (720K)
* Multi-disk support added - you can swap disks mid-game via the menu
* Cleanup of Z80 timings so more games run more correctly with fewer graphical glitching

Version 0.5 - 01-Jun-2025 by wavemotion-dave
* First public beta. Enjoy!
