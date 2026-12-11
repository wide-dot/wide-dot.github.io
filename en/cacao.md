---
layout: default
title:  Cacao and coffee shop
description: "Cacao and coffee shop on the Thomson TO8: an animated scene demo using compiled images and compiled sprites in 6809 assembly, with SN76489 music."
image: /images/cacao/cacao-01.gif
date:   2023-02-16
categories: game, demo
banner: /images/dott/banner.webp
credits:
  - faxdoc (background)
  - Adam Szczęsny (sprite)
  - bentoc (coding)
  - adnz (music)
github: https://github.com/wide-dot/thomson-to8-game-engine/tree/main/game-projects/cacao-and-coffee-shop
download: /releases/cacao/20230128-cacao-and-coffee-shop.zip
hardware: 
  - Thomson TO8
  - Thomson TO9+
  - 256 KB RAM extension (except Mégarom T.2)
  - SN76489 sound card (optional)
display-instructions: true  
toje:
  - /releases/cacao/cacao-and-coffee-shop.fd
---

### Description

A demo of an animated background built as a compiled image.

<div class="row">
    <img loading="lazy" decoding="async" src="/images/cacao/cacao-01.webp" alt="Cacao and coffee shop on the Thomson TO8: the animated scene" />
</div>

The background animation is pre-processed so that only the differences between frames are kept.

The background is saved on the fly while the sprite is being drawn, that is, while the compiled sprite routine runs.

Erasing the sprite is also done by a routine specific to each sprite, which uses pul to load the registers with the destination address and the background colors to restore.

Sound driver: PSGLIB for 6809 (wide-dot)

---

Graphics by [faxdoc](https://www.deviantart.com/faxdoc/art/Cacao-and-coffee-shop-580036274) & [Adam Szczęsny](https://dribbble.com/shots/11212994-Kubo-pixel-art-animation)
