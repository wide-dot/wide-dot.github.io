---
layout: default
title:  Hotte Tension
description: "Hotte Tension on the Thomson TO8: a Christmas survivor-like in 2 KB of 6809 assembly, for the CLODOPAT contest."
image: /images/hotte-tension/hotte-tension-01.gif
date:   2026-12-17
categories: game
credits:
  - bentoc (design)
  - Claude Code (6809 code)
download: /releases/hotte-tension/hotte-tension-v1.0.zip
download-files:
  - label: NOEL.BIN (2047 bytes)
    url: /releases/hotte-tension/NOEL.BIN
hardware:
  - Thomson TO8/TO8D
  - Joystick in the first port
display-instructions: false
toje:
  - /releases/hotte-tension/hotte-tension.fd
toje-image: /images/hotte-tension/hotte-tension-01.webp
---

## Description

You've got a delivery to make by midnight on December 24th, and everybody is chasing you.

Try to survive, so that Christmas isn't cancelled this year.

Hotte Tension is our game for round 3, the last one, of the GAMOPAT forum's [CLODOPAT 2K26](https://www.gamopat-forum.com/) contest: a Christmas game, 2 KB max, coded with AI. It fits in 2047 bytes.

From 5 pm to midnight, snowmen and then elves come in ever greater numbers. Santa throws his snowballs on his own, every melted enemy leaves a candy cane, and candy canes level you up: you then choose between more snowballs or a garland spinning around him.

<div class="row previews">
    <video src="/images/hotte-tension/hotte-tension-partie.mp4" poster="/images/hotte-tension/hotte-tension-partie-poster.webp" controls muted playsinline preload="metadata" width="698" height="498" aria-label="Hotte Tension on the Thomson TO8: a game"></video>
</div>

## Playing

Joystick in the first port. The directions move Santa. At each level, up or down picks BOULES (snowballs) or GUIRLANDE (garland), fire confirms. Five hearts to hold out until midnight.

No TO8 at hand? The game runs in the browser and starts on its own. On a TO8, launch it from BASIC 512:

    LOADM"NOEL.BIN",,R
