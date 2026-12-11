---
layout: default
title:  Rick Dangerous
description: "Rick Dangerous sur Thomson TO8 : le jeu complet converti depuis l'Atari ST en assembleur 6809, quatre niveaux, pièges, musiques et bruitages."
image: /images/rick/banner.png
date:   2026-11-03
categories: game
banner: /images/rick/banner.webp
credits:
  - fxrobin (portage 6809)
  - Core Design / Simon Phipps (jeu original)
  - Drozerix (musique de l'écran de triche, « Cabin Fever! »)
download: /releases/rick-dangerous/rick-dangerous-v1.2.zip
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
  - Carte son SN76489
  - Carte son YM2413 (facultative, musique de la cracktro)
display-instructions: false
toje:
  - /releases/rick-dangerous/rick-dangerous.fd
---

## Description

Rick Dangerous débarque sur TO8, le jeu complet cette fois !

Il s'agit d'une conversion de la version **Atari ST** : les quatre niveaux s'enchaînent (Amérique du Sud, Égypte, château de Schwarzendumpf, base de missiles), chacun précédé de son écran de mission. Les pièges, les ennemis et les rochers sont là, tout comme la musique et les bruitages du ST, avec les vrais échantillons pour le tir, les explosions et le cri de Rick.

Le jeu garde aussi le Hall of Fame, la saisie du nom en fin de partie… et l'œuf de Pâques du ST : entrez **POOKY** au tableau des scores pour choisir son niveau au départ de la partie suivante.

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(16em, 1fr)); gap: 1em; margin: 0 0 2em 0;">
    <img loading="lazy" decoding="async" src="images/rick-dangerous/titre.png" alt="Rick Dangerous sur TO8 : écran-titre" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="images/rick-dangerous/triche.png" alt="Rick Dangerous sur TO8 : l'écran de triche SMALL-DOT" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="images/rick-dangerous/niveau-1.png" alt="Rick Dangerous sur TO8 : niveau 1, Amérique du Sud" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="images/rick-dangerous/niveau-2.png" alt="Rick Dangerous sur TO8 : niveau 2, Égypte" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="images/rick-dangerous/niveau-3.png" alt="Rick Dangerous sur TO8 : niveau 3, château de Schwarzendumpf" style="width: 100%; image-rendering: pixelated;" />
    <img loading="lazy" decoding="async" src="images/rick-dangerous/niveau-4.png" alt="Rick Dangerous sur TO8 : niveau 4, base de missiles" style="width: 100%; image-rendering: pixelated;" />
</div>

## Jouer

Le jeu se joue à la manette :

- Gauche / droite : marcher. Haut / bas : sauter, monter et descendre les échelles, ramper.
- Bouton + haut : tirer.
- Bouton + bas : poser une dynamite.
- Bouton + gauche / droite : frapper avec le bâton.

Pas de TO8 sous la main ? Ça tourne aussi [dans le navigateur](/toje/?media=%2Freleases%2Frick-dangerous%2Frick-dangerous.fd&titre=Rick+Dangerous) avec [TOJE](toje-web.html).

## Triches

Appuyez sur le bouton à l'écran-titre : la cracktro **SMALL-DOT** s'ouvre sur *PLAY NORMAL GAME*, un second appui lance une partie normale.

Pour tricher, montez dans le menu : vies illimitées, munitions illimitées et niveau de départ, puis *PLAY TRAINED GAME*. Haut / bas pour choisir une ligne, gauche / droite ou bouton pour changer la valeur. Une partie avec triches ne donne pas le bonus de fin.

Le même menu choisit aussi les ports des cartes son, valables pour une partie normale comme pour une partie avec triches : *SN76489 PORT* ($E7FE, $E7FF, $E7F6 ou $E7F7) et *YM2413 PORT* ($E7FC ou $E7F4). Par défaut, le SN76489 est en $E7F7 si une carte Musique PLUS est détectée, sinon en $E7FE, et le YM2413 en $E7FC.

***Aucune exploitation commerciale n'est autorisée.***

## Versions

- **1.2** (12 novembre 2026) : corrigé sur TO8 réel (et DCMOTO) : la manette répond partout, l'écran de triche n'a plus de barres parasites, le titre et le Hall of Fame n'ont plus d'artefacts pendant les fondus.
- **1.1** (8 novembre 2026) : sprites mieux réduits (silhouettes pleines, détachées du décor par un contour noir), niveau 4 aux bleus sombres du ST, avec un bloc riveté redessiné pour le TO8.
- **1.0** : première version complète.

La [démo de scrolling](rick-scrolling-demo.html) de 2023, première étape sur ce thème, reste disponible.
