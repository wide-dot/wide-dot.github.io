---
layout: default
title:  TACTICS
description: "TACTICS on the Thomson TO8: a five-a-side football game in 2 KB of 6809 assembly, against the computer or for two players, for the CLODOPAT contest."
image: /images/tactics/tactics-01.gif
date:   2026-12-04
categories: game
credits:
  - bentoc (design)
  - Claude Code (6809 code)
download: /releases/tactics/tactics-v1.2.zip
download-files:
  - label: TACTICS.BIN (2047 bytes)
    url: /releases/tactics/TACTICS.BIN
hardware:
  - Thomson TO8/TO8D
  - One or two joysticks
display-instructions: false
toje:
  - /releases/tactics/tactics.fd
toje-image: /images/tactics/tactics-01.webp
---

## Description

TACTICS is our football game for round 2 of the GAMOPAT forum's [CLODOPAT 2K26](https://www.gamopat-forum.com/t129031-clodopat-2k26-epreuve-2-3-tout-a-fait-thierry) contest: 2 KB max, coded with AI.

Five-a-side, seen from above. The players are dots, like the magnets on a coach's tactics board. Play as the blues against the computer, or with two players.

## Playing

Joystick in the first port. The directions move the player circled in white; fire (A or B) passes or shoots straight ahead, or attempts a tackle when you don't have the ball. Control switches automatically to the player closest to the ball. First to 5 goals wins.

Two players: press fire on the second joystick and it takes the coral team.

On a TO8, from BASIC 512:

    LOADM"TACTICS.BIN",,R

In TOJE, on a phone, two players can also play without joysticks: the 2-player button, to the right of the joystick / mouse selector, adds a second joystick at the top of the screen, facing the opponent. Lay the phone flat between the two players; fire on the top joystick takes the coral team.

<figure class="toje-figure" style="max-width: 18em">
	<img loading="lazy" decoding="async" src="/images/tactics/tactics-2p.png" alt="TACTICS for two on a phone: one joystick at the bottom, one at the top facing the opponent, the pitch in the middle" />
	<figcaption>TACTICS for two on a single phone.</figcaption>
</figure>
