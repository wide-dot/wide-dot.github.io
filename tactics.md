---
layout: default
title:  TACTICS
description: "TACTICS sur Thomson TO8 : un jeu de foot à cinq contre cinq en 2 Ko d'assembleur 6809, contre l'ordinateur ou à deux, pour le concours CLODOPAT."
image: /images/tactics/tactics-01.gif
date:   2026-12-04
categories: game
credits:
  - bentoc (conception)
  - Claude Code (code 6809)
download: /releases/tactics/tactics-v1.2.zip
download-files:
  - label: TACTICS.BIN (2047 octets)
    url: /releases/tactics/TACTICS.BIN
hardware:
  - Thomson TO8/TO8D
  - Une ou deux manettes
display-instructions: false
toje:
  - /releases/tactics/tactics.fd
toje-image: /images/tactics/tactics-01.webp
---

## Description

TACTICS est notre jeu de foot pour l'épreuve 2 du concours [CLODOPAT 2K26](https://www.gamopat-forum.com/t129031-clodopat-2k26-epreuve-2-3-tout-a-fait-thierry) du forum GAMOPAT : 2 Ko maximum, codé avec IA.

Cinq contre cinq, vus du dessus. Les joueurs sont des points, comme les aimants sur le tableau d'un entraîneur. On joue les bleus contre l'ordinateur, ou à deux.

## Jouer

Manette dans le premier port. Les directions font courir le joueur entouré de blanc, fire (A ou B) passe ou tire devant lui, ou tente un tacle quand on n'a pas le ballon. Le contrôle passe tout seul au joueur le plus proche du ballon. Le premier à 5 buts gagne.

À deux : fire sur la seconde manette, et elle prend les corail.

Sur un TO8, depuis le BASIC 512 :

    LOADM"TACTICS.BIN",,R

Dans TOJE, sur un téléphone, on peut aussi jouer à deux sans manette : le bouton 2 joueurs, à droite du choix manette / souris, ajoute une seconde manette en haut de l'écran, tournée vers l'adversaire. On pose le téléphone à plat entre les deux joueurs ; fire sur la manette du haut donne les corail.

<figure class="toje-figure" style="max-width: 18em">
	<img loading="lazy" decoding="async" src="/images/tactics/tactics-2p.png" alt="TACTICS à deux sur un téléphone : une manette en bas, une en haut tournée vers l'adversaire, le terrain au milieu" />
	<figcaption>TACTICS à deux sur un même téléphone.</figcaption>
</figure>
