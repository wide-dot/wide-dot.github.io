---
layout: default
title:  Un lien vers le passé
description: "Démo A Link to the Past sur Thomson TO8 en assembleur 6809 : écran titre, introduction animée et scrolling dans Lost Woods avec le moteur wide-dot."
image: /images/alttp/banner.png
date:   2023-02-16
categories: game, demo
banner: /images/alttp/banner.webp
credits:
  - bentoc (coding)
  - adnz (musique)
github: https://github.com/wide-dot/thomson-to8-game-engine/tree/main/game-projects/zeldo
download: /releases/alttp/alttp-v0.1.zip
hardware: 
  - Thomson TO8
  - Thomson TO9+
  - RAM ext. 256 Ko (sauf Mégarom T.2)
  - Carte son YM2413 (option)
display-instructions: true  
toje:
  - /releases/alttp/alttp.fd
---

### Description

Jouez l'écran titre de alttp sur votre Thomson et parcourez Lost Woods.

Aucune mécanique de jeu n'est implémentée, il s'agit uniquement de démontrer l'affichage d'une map et les capacités de scrolling du moteur de jeu wide-dot.

L'affichage des triangles dans l'introduction est réalisé en dessinant uniquement la différence entre chaque image et en utilisant une technique de changement de palette de couleur.

<div class="row">
    <img loading="lazy" decoding="async" src="images/alttp/alttp-01.webp" alt="A Link to the Past sur Thomson TO8 : introduction animée" />
    <img loading="lazy" decoding="async" src="images/alttp/alttp-02.webp" alt="A Link to the Past sur Thomson TO8 : Lost Woods" />
</div>