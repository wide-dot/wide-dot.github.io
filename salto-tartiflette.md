---
layout: default
title:  Salto Tartiflette
date:   2026-11-29
categories: game
credits:
  - bentoc (conception)
  - Claude Code (code 6809)
download: /releases/salto-tartiflette/salto-tartiflette-v1.0.zip
download-files:
  - label: SKI.BIN, l'exécutable du concours (2019 octets)
    url: /releases/salto-tartiflette/SKI.BIN
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
display-instructions: false
toje:
  - /releases/salto-tartiflette/salto-tartiflette.fd
toje-image: /images/salto-tartiflette/salto-tartiflette-01.gif
---

## Description

Du saut à ski acrobatique sur TO8, dans un exécutable de 2019 octets.

C'est notre participation à l'épreuve 1 du concours [CLODOPAT 2K26](https://www.gamopat-forum.com/t128975-clodopat-2k26-epreuve-1-3-jeu-de-ski) du forum GAMOPAT : un jeu de ski, 2 Ko maximum, codé avec IA.

On s'élance, on donne l'appel au bord du tremplin, on tourne en l'air et on retombe les skis à plat sur la pente. Chaque saut reçoit une note sur 10 et un nom de figure.

{% include youtube.html youtube-id="Fr6d9zxVoKk" %}

## Jouer

Le jeu se joue à la manette :

- Fire : départ, puis l'appel juste avant le bord du tremplin.
- Gauche / droite : salto arrière / salto avant.
- Fire après la note : saut suivant.

Dans le navigateur, le jeu démarre tout seul. Sur un TO8, il se lance depuis le BASIC 512 :

    LOADM"SKI.BIN",,R

Au lancement, le jeu dessine son décor sous vos yeux pendant une vingtaine de secondes.
