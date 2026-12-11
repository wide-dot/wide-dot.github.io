---
layout: default
title:  A Link to the Past
description: "A Link to the Past demo on the Thomson TO8 in 6809 assembly: title screen, animated intro and scrolling through the Lost Woods on the wide-dot engine."
image: /images/alttp/banner.png
date:   2023-02-16
categories: game, demo
banner: /images/alttp/banner.webp
credits:
  - bentoc (coding)
  - adnz (music)
github: https://github.com/wide-dot/thomson-to8-game-engine/tree/main/game-projects/zeldo
download: /releases/alttp/alttp-v0.1.zip
hardware: 
  - Thomson TO8
  - Thomson TO9+
  - 256 KB RAM extension (except Mégarom T.2)
  - YM2413 sound card (optional)
display-instructions: true  
toje:
  - /releases/alttp/alttp.fd
---

### Description

Play the alttp title screen on your Thomson and roam the Lost Woods.

No gameplay mechanics are implemented: the point is purely to show off map rendering and the scrolling capabilities of the wide-dot game engine.

The triangles in the intro are rendered by drawing only the differences between frames, combined with a palette-swapping trick.

<div class="row">
    <img loading="lazy" decoding="async" src="/images/alttp/alttp-01.webp" alt="A Link to the Past on the Thomson TO8: animated intro" />
    <img loading="lazy" decoding="async" src="/images/alttp/alttp-02.webp" alt="A Link to the Past on the Thomson TO8: the Lost Woods" />
</div>
