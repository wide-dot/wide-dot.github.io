---
layout: default
title:  Salto Tartiflette
description: "Salto Tartiflette sur Thomson TO8 : un jeu de saut à ski acrobatique en 2019 octets d'assembleur 6809, pour le concours CLODOPAT 2K26."
image: /images/salto-tartiflette/salto-tartiflette-01.gif
date:   2026-11-29
categories: game
credits:
  - bentoc (conception)
  - Claude Code (code 6809)
download: /releases/salto-tartiflette/salto-tartiflette-v1.0.zip
download-files:
  - label: SKI.BIN (2019 octets)
    url: /releases/salto-tartiflette/SKI.BIN
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
display-instructions: false
toje:
  - /releases/salto-tartiflette/salto-tartiflette.fd
toje-image: /images/salto-tartiflette/salto-tartiflette-01.webp
---

## Description

Du saut à ski acrobatique sur TO8... en 2019 octets !

C'est notre participation à l'épreuve 1 sur 3 du concours [CLODOPAT 2K26](https://www.gamopat-forum.com/t128975-clodopat-2k26-epreuve-1-3-jeu-de-ski) du forum GAMOPAT : un jeu de ski, 2 Ko maximum, codé avec IA.

On s'élance, on donne l'appel au bord du tremplin, on tourne en l'air et on essaie de retomber à plat. Le juge note sur 10 et chaque figure a son nom : Plat du jour, Salto Tartiflette, Double Raclette... et Boule Vanille quand la chute finit en boule de neige.

## Le défi

10/10 en Double Raclette de l'espace ! Seul le troisième saut envoie jusque dans l'espace, devant la lune. Attention, l'élan change à chaque saut.

{% include youtube.html youtube-id="Fr6d9zxVoKk" %}

## Jouer

Le jeu se joue à la manette : Fire pour partir, Fire le plus tard possible avant le bord du tremplin pour l'appel, gauche ou droite pour un salto arrière ou avant. Fire après la note pour le saut suivant.

Pas de TO8 sous la main ? Le jeu tourne dans le navigateur et démarre tout seul. Sur un TO8, il se lance depuis le BASIC 512 :

    LOADM"SKI.BIN",,R

Au lancement, le jeu dessine son décor sous vos yeux pendant une vingtaine de secondes.
