---
layout: default
title:  Xenon 2 Megablast
description: "Xenon 2 Megablast on the Thomson TO8: a work-in-progress conversion of the Bitmap Brothers shoot-'em-up from the Atari ST in 6809 assembly, five levels."
image: /images/xenon-2/niveau-1.png
date:   2026-11-07
categories: game
banner: /images/xenon-2/banner.svg
credits:
  - fxrobin (6809 port)
  - The Bitmap Brothers (original game)
  - Bomb the Bass / David Whittaker (Megablast music)
hardware:
  - Thomson TO8/TO8D
  - Joystick in the first port
  - SN76489 and YM2413 sound cards
display-instructions: false
---

## Description

The Bitmap Brothers' vertical shoot-'em-up... what kind of sorcery is this?

This is a conversion of the **Atari ST** version, in 6809 assembly, on the wide-dot game engine. The graphics, the backgrounds and the enemy trajectories come from the ST: they were captured from the original and then compared pixel for pixel with the TO8 version.

The game is **under development**: it is not available for download yet.

<div class="shots">
    <img loading="lazy" decoding="async" src="/images/xenon-2/niveau-1.png" alt="Xenon 2 on TO8: level 1" />
    <img loading="lazy" decoding="async" src="/images/xenon-2/niveau-2.png" alt="Xenon 2 on TO8: level 2" />
    <img loading="lazy" decoding="async" src="/images/xenon-2/niveau-3.png" alt="Xenon 2 on TO8: level 3" />
    <img loading="lazy" decoding="async" src="/images/xenon-2/niveau-4.png" alt="Xenon 2 on TO8: level 4" />
    <img loading="lazy" decoding="async" src="/images/xenon-2/niveau-5.png" alt="Xenon 2 on TO8: level 5" />
    <img loading="lazy" decoding="async" src="/images/xenon-2/menu.png" alt="Xenon 2 on TO8: the SELECT menu" />
    <img loading="lazy" decoding="async" src="/images/xenon-2/boutique.webp" alt="Xenon 2 on TO8: Colin's shop" />
</div>

## What has been ported

- **All five levels** and their 16-colour vertical scrolling, with the background able to **scroll backwards**, just like in the original: background enemies already passed reappear when the scroll moves back.
- **The enemy waves**, the background enemies (cannons, turrets, organs, pincers…), the mid-level **mini-bosses** and the end-of-level **bosses**.
- **The Megablaster** and its weaponry: side and rear shots, lasers, missiles, homing missiles, mines, Electro Ball, Dive, power-ups, all the way up to the full **Super Nashwan** arsenal.
- **Colin's shop**, in the middle and at the end of each level, to sell and buy weapons, power-ups and repairs. He talks, he blinks, and he greets you.
- **2-player mode**, taking turns: each player has their own game, score and lives, with HIGH SCORE, CONTINUE and GAME OVER per player.
- **The Megablast music** on the SN76489 and YM2413 sound cards, with a **SELECT** menu to choose the number of players, turn the music off and set the sound card ports.
- The end of the game, then **the next round**, which is harder.

## Cheats

On the title screen, push the joystick in any direction without pressing the button: the **SMALL-DOT** cracktro appears, with its +5 trainer.

- Up / down: select a line.
- Left / right or button: change the value.
- Button on *BACK TO THE TITLE*: back to the title screen.

Pick from: **INVINCIBILITY**, **MAXIMUM WEAPONS** (all weapons maxed out), **INFINITE LIVES**, **STARTING LEVEL** and **COLIN'S SHOP** (start from the shop, with money to spend). They remain active after a GAME OVER.

## Project status

The game is playable from the first level to the last. It is **being finalised** (tuning, optimisations, last details of faithfulness to the ST version) and is not available for download yet.

***No commercial use is permitted.***
