---
layout: default
title:  Prince of Persia
description: "Prince of Persia on the Thomson TO8: Jordan Mechner's Apple II code ported routine by routine to 6809 assembly, with a bonus level editor."
image: /images/prince-of-persia/banner.jpg
date:   2026-11-03
categories: game
banner: /images/prince-of-persia/banner.jpg
credits:
  - bentoc (6809 port)
  - Jordan Mechner (original game, Apple II)
  - Leila Bronstein, Avril Harrison, James St. Louis (PC version graphics)
  - Brøderbund
  - Jordan Mechner (banner image)
download: /releases/prince-of-persia/prince-of-persia-v0.1.3.zip
hardware:
  - Thomson TO8/TO8D
  - Keyboard, or joystick in the first port
display-instructions: false
toje:
  - /releases/prince-of-persia/prince-of-persia.fd
toje-image: /images/prince-of-persia/prince-of-persia-03.webp
---

## Description

Prince of Persia, at last on the TO8!

[Jordan Mechner's 6502 code](https://github.com/jmechner/Prince-of-Persia-Apple-II) was ported to 6809 routine by routine, and checked at runtime against the Apple II version. The graphics come from the 4-colour PC version, and the sound goes through the TO8's DAC.

## Play

The game is played with the keyboard:
{: style="margin-bottom: 0"}

- **J / L**: run
- **I**: jump
- **K**: crouch
- **U / O**: jump forward
- **Space**: sword
- **Shift + J / L**: step carefully
{: style="margin-bottom: 0"}

A joystick works too, Mega Drive pad included.<br />
All the controls, for the game, the development keys and the editor, are listed [further down](#commands).

No TO8 at hand? It also runs [in your browser](/toje/?media=%2Freleases%2Fprince-of-persia%2Fprince-of-persia.fd&titre=Prince+of+Persia&lang=en) with TOJE.

***No commercial use is permitted.***

<div class="row previews">
    <img loading="lazy" decoding="async" src="/images/prince-of-persia/prince-of-persia-01.webp" alt="Prince of Persia on the Thomson TO8: the palace" />
    <img loading="lazy" decoding="async" src="/images/prince-of-persia/prince-of-persia-02.webp" alt="Prince of Persia on the Thomson TO8: the dungeon" />
</div>

<br />

## Jordan Mechner's editor

As a bonus, we also ported Mechner's level editor: one disk for the dungeon, one for the palace, with their data disks in the ZIP.

<div class="row">
    <img loading="lazy" decoding="async" src="/images/prince-of-persia/prince-of-persia-editor.webp" alt="Prince of Persia on the Thomson TO8: the level editor" width="100%" style="image-rendering: pixelated;" />
</div>

<br />

## Commands

### The game with the keyboard

| Key | Action |
|---|---|
| J / L | Run left / right, turn around |
| I | Jump, climb |
| K | Crouch, climb down |
| U / O | Jump forward left / right (while running: running jump) |
| Space | Sword strike, pick up, drink; held: hang on |
| Shift + a letter | The letter with the button: careful step (Shift + J / L), drink (Shift + K) |
| I / K in combat | Parry / step back |
| ENT | Time remaining |
| STOP | Pause; STOP again: step by step; any other key: resume |
| CNT-A | Restart the level |
| CNT-R | Back to the title screen |
| CNT-S / CNT-N | Sound / music on or off |
| CNT-G | Save to disk (from level 3 onwards) |
| CNT-L (title screen) | Resume the saved game |
| CNT-V | Version |
| CNT-X / CNT-Y | Invert the joystick's horizontal / vertical axis |
| S K I P (typed) | Next level, up to level 4 |

### The game with the joystick

| Joystick | Action |
|---|---|
| Left / right | Run, turn around |
| Up | Jump, climb |
| Down | Crouch, climb down |
| Up + left / right | Jump forward |
| Down + forward | Crawl |
| Button | Sword strike, pick up, drink; held: hang on |
| Button + left / right | Careful step |
| Up / down in combat | Parry / step back |

The keyboard and the joystick are read together.

### The development keys

They are enabled by typing P O P during a game.

| Key | Effect |
|---|---|
| P O P (typed) | Cheat mode (one beep) |
| CNT-M | End of cheat mode |
| G O 0 / G O 1, then a digit | Jump straight to level 4 to 12 |
| B O O S T / R (typed) | Prince's maximum strength + 1 / strength restored to maximum |
| Z A P / Z (typed) | Opponent's strength set to 0 / to 1 |
| T I N A (typed) | Level 14 |
| S K I P (typed) | Next level, up to level 12 |
| 0 to 9 | Guard program |
| ) / = | Next level / five levels ahead |
| S / D / F | Both strengths + 1 / prince's strength − 1 / prince's maximum strength + 1 |
| A | Prince played by the computer or by the player |
| B | Black screen on or off |
| CNT-F | Redraw the room |
| CNT-Q | Antimatter |
| CNT-E | Prince moved up one floor |
| CNT-P | Level 1, then level 2 |
| ] / [ | Faster / slower |
| > / , | Clock + 2 minutes / − 2 minutes |
| M | Clock run out |
| : | Erase the saved game |

### The editor

Boot from the dungeon or palace master disk (B in the TO8 menu). A single drive is enough: a dialog asks for the disk it needs (master, data or game), swap it in, then press ENT.

The Builder, the map of rooms:

| Key | Action |
|---|---|
| Arrows | Move the pointer; above the top row: the menu bar |
| Space | Pick up / drop a room; menu button |
| ENT | Edit the room under the pointer; menu button |
| INS held | The button, like the joystick's |
| F1 to F5 | Menu: Play, Load, Save, Delete, Clear |
| F6 to F9 (Shift + F1 to F4) | New directory: data / master / game side 1 / game side 2, after a warning |
| F10 (Shift + F5) | Memory dump |
| CNT-G / CNT-F | Send the level to the game disk, side 1 / side 2 (levels 0-2 / 3-14) |
| CNT-D | Delete a level from the game disk |
| CNT-R / CNT-Z | Restart the Builder / reboot |
| CNT-M (in game) | Back to the Builder |

The room editor:

| Key | Action |
|---|---|
| Arrows | Move the frame; past an edge: the neighbouring room |
| Space | Drop / pick up an element |
| ENT | Element menu, and back |
| STOP | Back to the Builder |

The dialogs (Load, Save…):

| Key | Action |
|---|---|
| Arrows | Move the bar |
| Space | Choose the name under the bar |
| ENT | OK, end of input |
| EFF | Delete the last character |
| Letters, digits | Type the name |

The memory dump:

| Key | Action |
|---|---|
| 0 to 9 | Display that page |
| Up / down | Previous / next page |
| Left / right | 16 pages back / forward |
| Shift + H | The hires page, until a key is pressed |
| Any other key | Exit |

---

Special credit to Jordan Mechner and his "Run-Jump" rotoscoping sheets used as the banner:
<https://www.jordanmechner.com/en/artworks/run-jump/>

{% include instructions-noT2.html %}
