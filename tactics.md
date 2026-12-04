---
layout: default
title:  TACTICS
date:   2026-12-04
categories: game
credits:
  - bentoc (conception)
  - Claude Code (code 6809)
download: /releases/tactics/tactics-v1.0.zip
download-files:
  - label: TACTICS.BIN (2044 octets)
    url: /releases/tactics/TACTICS.BIN
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
display-instructions: false
toje:
  - /releases/tactics/tactics.fd
toje-image: /images/tactics/tactics-01.gif
---

## Description

TACTICS est notre jeu de foot pour l'épreuve 2 du concours [CLODOPAT 2K26](https://www.gamopat-forum.com/t129031-clodopat-2k26-epreuve-2-3-tout-a-fait-thierry) du forum GAMOPAT : 2 Ko maximum, codé avec IA.

Cinq contre cinq, vus du dessus. Les joueurs sont des points, comme les aimants sur le tableau d'un entraîneur. On joue les bleus contre l'ordinateur.

## Jouer

Manette dans le premier port. Les directions font courir le joueur entouré de blanc, fire passe ou tire devant lui, ou tente un tacle quand on n'a pas le ballon. Le contrôle passe tout seul au joueur le plus proche du ballon. Le premier à 5 buts gagne.

Sur un TO8, depuis le BASIC 512 :

    LOADM"TACTICS.BIN",,R
