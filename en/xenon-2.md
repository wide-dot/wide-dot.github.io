---
layout: default
title:  Xenon 2 Megablast
description: "Xenon 2 Megablast on the Thomson TO8: the Bitmap Brothers shoot-'em-up converted from the Atari ST in 6809 assembly, five levels, 1 or 2 players, YM2413 + SN76489 or MT-32 music."
image: /images/xenon-2/niveau-1.png
date:   2026-12-18
categories: game
banner: /images/xenon-2/banner.svg
credits:
  - fxrobin (6809 port)
  - Adnz, wide-dot (in-game music for YM2413 + SN76489, VGM)
  - The Bitmap Brothers (original game, © 1989)
  - Bomb the Bass ("Megablast" music, Rhythm King Records)
  - David Whittaker (computer adaptation of the music)
  - Nihon Falcom ("Holders of Power", Ys, cracktro music)
download: /releases/xenon-2/xenon-2-v1.0.1.zip
download-files:
  - label: xenon-2.fd (floppy disk, 640 KB)
    url: /releases/xenon-2/xenon-2.fd
  - label: xenon-2.sd (SDDrive, 1.25 MB)
    url: /releases/xenon-2/xenon-2.sd
hardware:
  - Thomson TO8/TO8D
  - Joystick in the first port
  - SN76489 sound card (sound effects and music)
  - YM2413 sound card (in-game music and cracktro)
  - "Optional: EF5860 MIDI interface and Roland MT-32"
display-instructions: false
toje:
  - /releases/xenon-2/xenon-2.fd
---

## Description

The Bitmap Brothers' vertical shoot-'em-up... what kind of sorcery is this? Here it is, complete, on the TO8.

This is a conversion of the **Atari ST** version, in 6809 assembly, on the wide-dot game engine. The graphics, the backgrounds, the enemy waves and their trajectories come from the ST: they were captured from the original and then compared pixel for pixel with the TO8 version.

> **Fan port.** This port is a tribute, made by a fan and distributed for free. It may not be sold, on its own or bundled with anything else. Xenon 2 Megablast belongs to its rights holders (see [Copyright](#copyright)).

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/titre.png" alt="Xenon 2 on TO8: title screen" /><figcaption>The title screen, with the Bomb the Bass music.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/cracktro.png" alt="Xenon 2 on TO8: the SMALL-DOT cracktro" /><figcaption>The SMALL-DOT cracktro and its cheat menu.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/menu.png" alt="Xenon 2 on TO8: the SELECT menu, MT-32 music" /><figcaption>The SELECT menu, here with the music on the MT-32.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/boutique.webp" alt="Xenon 2 on TO8: Colin's shop" /><figcaption>Colin's shop.</figcaption></figure>
</div>

## Video: level 1, two soundtracks

Level 1 up to Colin's shop, played twice in the TOJE emulator: only the music changes, chosen in the menu (MUSIC).

<div class="shots" style="grid-template-columns:repeat(auto-fit,minmax(20em,1fr))">
<figure>
<video src="/images/xenon-2/niveau-1-cartes.mp4" poster="/images/xenon-2/niveau-1-cartes-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 on the Thomson TO8: level 1, sound card music"></video>
<figcaption><b>Sound cards</b>: the music is played by the TO8's extension cards, a YM2413 (FM synthesis) and an SN76489 (square waves and noise). This is the default, no MIDI hardware needed.</figcaption>
</figure>
<figure>
<video src="/images/xenon-2/niveau-1-mt32.mp4" poster="/images/xenon-2/niveau-1-mt32-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 on the Thomson TO8: level 1, MT-32 music"></video>
<figcaption><b>MT-32</b>: the TO8 sends the music as MIDI, through the EF5860 interface, to a Roland MT-32 (emulated here). The external synthesizer plays sampled instruments: richer tones, drums with real percussion sounds. Sound effects stay on the sound card.</figcaption>
</figure>
</div>

## Video: the title screen and the cracktro

Two screens before the game starts, 53 seconds each, captured in the TOJE emulator.

<div class="shots" style="grid-template-columns:repeat(auto-fit,minmax(20em,1fr))">
<figure>
<video src="/images/xenon-2/accueil.mp4" poster="/images/xenon-2/accueil-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 on the Thomson TO8: the title screen and Bomb the Bass's Megablast"></video>
<figcaption><b>The title screen</b>: Bomb the Bass's "Megablast", two rounds of the loop, played as samples on the TO8's 6-bit DAC, just as the original played its own on the Atari ST.</figcaption>
</figure>
<figure>
<video src="/images/xenon-2/cracktro.mp4" poster="/images/xenon-2/cracktro-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 on the Thomson TO8: the small-dot cracktro"></video>
<figcaption><b>The cracktro</b>: pushing the joystick on the title screen opens small-dot's cheat screen, in 640 × 200 with colours changed line by line, its waving text and its music on the YM2413 card.</figcaption>
</figure>
</div>

## Contents

- **All five levels** and their 16-colour vertical scrolling, with the background able to **scroll backwards**, just like in the original: background enemies already passed reappear when the scroll moves back.
- **The enemy waves**, the background enemies (cannons, turrets, organs, pincers…), the mid-level **mini-bosses** and the end-of-level **bosses**.
- **The Megablaster** and its weaponry: side and rear shots, lasers, missiles, homing missiles, mines, Electro Ball, Dive, power-ups, all the way up to the full **Super Nashwan** arsenal.
- **Colin's shop**, in the middle and at the end of each level, to sell and buy weapons, power-ups and repairs. He talks, he blinks, and he greets you.
- **2-player mode**, taking turns, with HIGH SCORE, CONTINUE and GAME OVER for each player.
- The end of the game, then **the next round**, which is harder.

## Colin's shop

Colin waits for you in the middle and at the end of each level. You first **sell** (SELL) what you no longer want, then **EXIT** takes you to **buying** (BUY): press fire once on a box and Colin names the item and its price, press it again (or fire on BUY) to buy it. EXIT leaves the shop and resumes the level.

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/boutique.png" alt="Xenon 2 on TO8: Colin's shop, buying page" /><figcaption>Buying: every weapon and power-up, here with the 60,000 credits of the COLIN'S SHOP cheat.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/boutique.webp" alt="Xenon 2 on TO8: Colin's shop at the start of a game" /><figcaption>At the start of a game, the "?" boxes are beyond your credits.</figcaption></figure>
</div>

## Level 1

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-1.png" alt="Xenon 2 on TO8: level 1" /><figcaption>A column of enemies under the Megablaster's fire.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-1-b.png" alt="Xenon 2 on TO8: level 1, side shots" /><figcaption>Side shots and volleys.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-1-c.png" alt="Xenon 2 on TO8: level 1, the boss" /><figcaption>The boss and its cloud of bubbles.</figcaption></figure>
</div>

## Level 2

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-2.png" alt="Xenon 2 on TO8: level 2" /><figcaption>Maximum weapons between the organic walls.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-2-b.png" alt="Xenon 2 on TO8: level 2, weapon capsules" /><figcaption>Enemies and weapon capsules.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-2-c.png" alt="Xenon 2 on TO8: level 2, the boss" /><figcaption>The level 2 boss.</figcaption></figure>
</div>

## Level 3

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-3.png" alt="Xenon 2 on TO8: level 3" /><figcaption>The rocky canyon, firing at full power.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-3-b.png" alt="Xenon 2 on TO8: level 3, the snake" /><figcaption>The snake in the cave.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-3-c.png" alt="Xenon 2 on TO8: level 3, the scorpion" /><figcaption>The scorpion.</figcaption></figure>
</div>

## Level 4

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-4.png" alt="Xenon 2 on TO8: level 4" /><figcaption>An attack by enemy ships.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-4-b.png" alt="Xenon 2 on TO8: level 4, the mini-boss" /><figcaption>The mid-level mini-boss.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-4-c.png" alt="Xenon 2 on TO8: level 4, the boss" /><figcaption>The level 4 boss.</figcaption></figure>
</div>

## Level 5

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-5.png" alt="Xenon 2 on TO8: level 5" /><figcaption>The enemy base.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-5-b.png" alt="Xenon 2 on TO8: level 5, the mothership" /><figcaption>The mothership and its beam.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/niveau-5-c.png" alt="Xenon 2 on TO8: level 5, the final boss" /><figcaption>The final boss.</figcaption></figure>
</div>

## Starting the game

- **Floppy disk**: `xenon-2.fd` (two sides). In the TO8 menu, choose the floppy drive (**B** key).
- **SDDrive**: copy `xenon-2.sd` to the SD card, then pick it in the SDDrive menu.
- **Browser**: no TO8 at hand? The game also runs [in your browser](/toje/?media=%2Freleases%2Fxenon-2%2Fxenon-2.fd&titre=Xenon+2+Megablast&lang=en) with [TOJE](/en/toje-web.html). To try the MT-32 music there, turn on the *MIDI extension → emulated MT-32* option in the menu.

Loading takes about a minute, over the jingle and the logo. Then press the button on the title screen to open the **SELECT** menu.

## Controls

- Joystick: steer the Megablaster. Button: fire (automatic fire with the AUTOFIRE option from the shop).
- **Space bar**: dive, if you bought some at the shop.
- Shop: joystick to pick an item, button to sell or buy, *EXIT* to leave.
- With 2 players, each player takes a turn with the same joystick. **GET READY PLAYER 1** or **2** names the player, and the button starts the turn.

## The SELECT menu

Up / down to pick a line, button to confirm:

- **1 PLAYER GAME** / **2 PLAYER GAME**: start a 1 or 2 player game.
- **MUSIC**: in-game music, see below.
- **SN PORT E7Fx**: address of the SN76489 card; the button moves to the next one: `$E7F7` (default), `$E7F6`, `$E7FF`, `$E7FE`. The menu sound effects immediately play through the new address, which makes a handy test.
- **YM PORT E7Fx**: address of the YM2413 card, `$E7FC` (default) or `$E7F4`.
- **HIGH SCORES**: shows the high score table (button, or about ten seconds, to go back).

## Sound and audio options

- **Title screen**: Bomb the Bass's *Megablast*, as samples on the TO8's built-in **DAC**. No card needed.
- **In game**, the **MUSIC** line of the menu offers:
  - **MUSIC ON**: the *Megablast* music on the **YM2413** (FM) and **SN76489** cards.
  - **MUSIC MT32**: the same music, arranged for a **Roland MT-32**, played through the **EF5860** MIDI interface. This option only appears if the game detects the EF5860 card at startup. Only the music goes to the MT-32: the sound effects stay on the SN76489, and the title screen keeps its samples.
  - **MUSIC OFF**: no music; the sound effects remain.
- **Sound effects**: on the **SN76489** card, in every case.
- **Cracktro**: its music, *Holders of Power* (Ys), plays on the **YM2413**.

## Cracktro and cheats

On the title screen, push the joystick in any direction **without pressing the button**: the **SMALL-DOT** cracktro appears, with its +5 trainer, its raster logo and its scroller.

- Up / down: select a line.
- Left / right or button: change the value.
- Button on *BACK TO THE TITLE*: back to the title screen, then the button to play.

Pick from:

- **INVINCIBILITY**: the background still blows up the ship, but no life is lost.
- **MAXIMUM WEAPONS**: all weapons maxed out, with the full Super Nashwan kit.
- **INFINITE LIVES**: infinite lives.
- **STARTING LEVEL**: starting level, 1 to 5.
- **COLIN'S SHOP**: the game starts at Colin's shop, with 60,000 credits to spend.

The cheats remain active after a GAME OVER, until the TO8 is restarted.

## Copyright

- **Xenon 2 Megablast** © 1989 The Bitmap Brothers, published by Image Works (Mirrorsoft). Graphics, levels and design come from the Atari ST version.
- **"Megablast (Hip Hop on Precinct 13)"** © Bomb the Bass (Tim Simenon), Rhythm King Records, adapted by David Whittaker.
- Cracktro music: **"Holders of Power"**, Ys © Nihon Falcom (FM version).
- In-game music for YM2413 and SN76489 (VGM): Adnz (wide-dot).
- TO8 port and specific optimisations of the Wide-Dot game engine: fxrobin.

This port is an unofficial fan work, not affiliated with the rights holders. ***It is distributed for free and may not be sold. No commercial use is permitted.***

## Versions

- **1.0.1** (20 December 2026): the organ on the right wall, just after Colin's shop in level 1, stays aligned with the background.
- **1.0** (18 December 2026): first complete version, five levels, 1 or 2 players, YM2413 + SN76489 or MT-32 music.
