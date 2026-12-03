---
layout: default
title:  FIFO26
date:   2026-12-03
categories: game
credits:
  - bentoc (conception)
  - Claude Code (code 6809)
download: /releases/fifo26/fifo26-v1.0.zip
download-files:
  - label: FIFO26.BIN (2046 octets)
    url: /releases/fifo26/FIFO26.BIN
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
display-instructions: false
toje:
  - /releases/fifo26/fifo26.fd
toje-image: /images/fifo26/fifo26-01.gif
---

## Description

Du foot à 50 fps sur TO8, en 2046 octets ? Tout à fait Thierry !

C'est notre participation à l'épreuve 2 sur 3 du concours [CLODOPAT 2K26](https://www.gamopat-forum.com/t129031-clodopat-2k26-epreuve-2-3-tout-a-fait-thierry) du forum GAMOPAT : un jeu de foot, 2 Ko maximum, codé avec IA.

On joue en un contre un, avec une balle à la Kick Off 2 : elle ne colle pas au pied, on la pousse devant soi en courant. En face, l'ordinateur se place entre la balle et son but, et il tacle ! Le premier à 5 buts gagne.

## Jouer

Le jeu se joue à la manette : Fire pour lancer le match, les directions pour courir, Fire maintenu pour tirer dès que la balle est aux pieds. Pour reprendre la balle, on court sur la route de l'adversaire.

Pas de TO8 sous la main ? Le jeu tourne dans le navigateur et démarre tout seul. Sur un TO8, il se lance depuis le BASIC 512 :

    LOADM"FIFO26.BIN",,R
