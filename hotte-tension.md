---
layout: default
title:  Hotte Tension
description: "Hotte Tension sur Thomson TO8 : un survivor-like de Noël en 2 Ko d'assembleur 6809, pour le concours CLODOPAT."
image: /images/hotte-tension/hotte-tension-01.gif
date:   2026-12-17
categories: game
credits:
  - bentoc (conception)
  - Claude Code (code 6809)
download: /releases/hotte-tension/hotte-tension-v1.0.zip
download-files:
  - label: NOEL.BIN (2047 octets)
    url: /releases/hotte-tension/NOEL.BIN
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
display-instructions: false
toje:
  - /releases/hotte-tension/hotte-tension.fd
toje-image: /images/hotte-tension/hotte-tension-01.webp
---

## Description

Vous avez les boules... une livraison à faire pour minuit un 24 décembre et tout le monde vous court après.

Tentez de survivre pour que Noël ne soit pas annulé cette année.

Hotte Tension est notre jeu pour l'épreuve 3, la dernière, du concours [CLODOPAT 2K26](https://www.gamopat-forum.com/) du forum GAMOPAT : un jeu de Noël, 2 Ko maximum, codé avec IA. Il tient en 2047 octets.

De 17 h à minuit, les bonshommes de neige puis les lutins arrivent de plus en plus nombreux. Le Père Noël lance ses boules de neige tout seul, chaque ennemi fondu laisse un sucre d'orge, et les sucres d'orge font monter de niveau : on choisit alors entre plus de boules de neige ou une guirlande qui tourne autour de lui.

<div class="row previews">
    <video src="/images/hotte-tension/hotte-tension-partie.mp4" poster="/images/hotte-tension/hotte-tension-partie-poster.webp" controls muted playsinline preload="metadata" width="698" height="498" aria-label="Hotte Tension sur Thomson TO8 : une partie"></video>
</div>

## Jouer

Manette dans le premier port. Les directions déplacent le Père Noël. À chaque niveau, haut ou bas choisit BOULES ou GUIRLANDE, fire valide. Cinq cœurs pour tenir jusqu'à minuit.

Pas de TO8 sous la main ? Le jeu tourne dans le navigateur et démarre tout seul. Sur un TO8, depuis le BASIC 512 :

    LOADM"NOEL.BIN",,R
