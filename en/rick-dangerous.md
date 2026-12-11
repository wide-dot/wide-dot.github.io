---
layout: default
title:  Rick Dangerous
description: "Rick Dangerous on the Thomson TO8: the full game converted from the Atari ST in 6809 assembly, with four levels, traps, music and sound effects."
image: /images/rick/banner.png
date:   2026-11-03
categories: game
banner: /images/rick/banner.webp
credits:
  - fxrobin (6809 port)
  - Core Design / Simon Phipps (original game)
  - Drozerix (cheat screen music, "Cabin Fever!")
download: /releases/rick-dangerous/rick-dangerous-v1.2.zip
hardware:
  - Thomson TO8/TO8D
  - Joystick in the first port
  - SN76489 sound card
  - YM2413 sound card (optional, cracktro music)
display-instructions: false
toje:
  - /releases/rick-dangerous/rick-dangerous.fd
---

## Description

Rick Dangerous lands on the TO8, and this time it's the full game!

This is a conversion of the **Atari ST** version: all four levels follow one another (South America, Egypt, Schwarzendumpf Castle, missile base), each preceded by its mission screen. The traps, the enemies and the boulders are all there, as are the ST's music and sound effects, with the real samples for the gunshots, the explosions and Rick's scream.

The game also keeps the Hall of Fame, the name entry at the end of the game… and the ST's Easter egg: enter **POOKY** in the high-score table to choose your starting level for the next game.

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(16em, 1fr)); gap: 1em; margin: 0 0 2em 0;">
    <img loading="lazy" decoding="async" src="/images/rick-dangerous/titre.png" alt="Rick Dangerous on TO8: title screen" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="/images/rick-dangerous/triche.png" alt="Rick Dangerous on TO8: the SMALL-DOT cheat screen" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="/images/rick-dangerous/niveau-1.png" alt="Rick Dangerous on TO8: level 1, South America" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="/images/rick-dangerous/niveau-2.png" alt="Rick Dangerous on TO8: level 2, Egypt" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="/images/rick-dangerous/niveau-3.png" alt="Rick Dangerous on TO8: level 3, Schwarzendumpf Castle" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="/images/rick-dangerous/niveau-4.png" alt="Rick Dangerous on TO8: level 4, missile base" style="width: 100%; image-rendering: pixelated;" />
</div>

## Play

The game is played with a joystick:

- Left / right: walk. Up / down: jump, climb up and down ladders, crawl.
- Button + up: shoot.
- Button + down: drop a stick of dynamite.
- Button + left / right: hit with the stick.

No TO8 at hand? It also runs [in your browser](/toje/?media=%2Freleases%2Frick-dangerous%2Frick-dangerous.fd&titre=Rick+Dangerous&lang=en) with [TOJE](/en/toje-web.html).

## Cheats

Press the button on the title screen: the **SMALL-DOT** cracktro opens on *PLAY NORMAL GAME*, and a second press starts a normal game.

To cheat, move up through the menu: infinite lives, infinite ammo and starting level, then *PLAY TRAINED GAME*. Up / down to select a line, left / right or button to change the value. A game played with cheats does not award the end bonus.

The same menu also selects the sound card ports, which apply to a normal game as well as to a trained one: *SN76489 PORT* ($E7FE, $E7FF, $E7F6 or $E7F7) and *YM2413 PORT* ($E7FC or $E7F4). By default, the SN76489 is at $E7F7 if a Musique PLUS card is detected, otherwise at $E7FE, and the YM2413 at $E7FC.

***No commercial use is permitted.***

## Versions

- **1.2** (November 12, 2026): fixes on real TO8 hardware (and DCMOTO): the joystick responds everywhere, the cheat screen no longer shows glitchy bars, and the title screen and Hall of Fame no longer show artifacts during fades.
- **1.1** (November 8, 2026): better downscaled sprites (solid silhouettes, set apart from the background by a black outline), level 4 in the ST's dark blues, with a riveted block redrawn for the TO8.
- **1.0**: first complete version.

The 2023 [scrolling demo](/en/rick-scrolling-demo.html), the first step on this theme, is still available.
