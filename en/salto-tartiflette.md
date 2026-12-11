---
layout: default
title:  Salto Tartiflette
description: "Salto Tartiflette on the Thomson TO8: an acrobatic ski jumping game in 2019 bytes of 6809 assembly, made for the CLODOPAT 2K26 contest."
image: /images/salto-tartiflette/salto-tartiflette-01.gif
date:   2026-11-29
categories: game
credits:
  - bentoc (design)
  - Claude Code (6809 code)
download: /releases/salto-tartiflette/salto-tartiflette-v1.0.zip
download-files:
  - label: SKI.BIN (2019 bytes)
    url: /releases/salto-tartiflette/SKI.BIN
hardware:
  - Thomson TO8/TO8D
  - Joystick in the first port
display-instructions: false
toje:
  - /releases/salto-tartiflette/salto-tartiflette.fd
toje-image: /images/salto-tartiflette/salto-tartiflette-01.webp
---

## Description

Freestyle ski jumping on the TO8... in 2019 bytes!

This is our entry for round 1 of 3 of the GAMOPAT forum's [CLODOPAT 2K26](https://www.gamopat-forum.com/t128975-clodopat-2k26-epreuve-1-3-jeu-de-ski) contest: a skiing game, 2 KB max, coded with AI.

Push off, take off at the edge of the ramp, spin in mid-air and try to land flat. The judge scores out of 10 and every trick has its own name: Plat du jour, Salto Tartiflette, Double Raclette... and Boule Vanille when the fall ends in a snowball.

## The challenge

10/10 with a Double Raclette in space! Only the third jump sends you all the way into space, in front of the moon. Watch out: your run-up speed changes with every jump.

{% include youtube.html youtube-id="Fr6d9zxVoKk" %}

## Playing

The game is played with a joystick: Fire to start, Fire as late as possible before the edge of the ramp to take off, left or right for a backflip or a frontflip. Fire after the score for the next jump.

No TO8 at hand? The game runs in the browser and starts on its own. On a TO8, launch it from BASIC 512:

    LOADM"SKI.BIN",,R

On startup, the game draws its scenery before your eyes for about twenty seconds.
