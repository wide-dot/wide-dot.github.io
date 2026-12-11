---
layout: default
title:  Ms. Pac-Man
description: "Ms. Pac-Man on the Thomson TO8: the arcade version at 30 fps in 6809 assembly, with SN76489 sound and a neural network autopilot."
image: /images/ms-pacman/banner.jpg
date:   2026-10-29
categories: game
banner: /images/ms-pacman/banner.webp
credits:
  - bentoc (6809 port)
  - GCC (graphics from the Atari 7800 version)
  - Namco / Bally-Midway / GCC
  - Cameron Hickling (banner image)
download: /releases/ms-pacman/ms-pacman-v1.0.1.zip
hardware:
  - Thomson TO8/TO8D
  - Joystick in the first port
  - SN76489 sound card (optional)
display-instructions: false
toje:
  - /releases/ms-pacman/ms-pacman.fd
toje-image: /images/ms-pacman/ms-pacman-02.webp
---

## Description

Ms. Pac-Man finally lands on the TO8 ... at 30fps!

This is the arcade version, with graphics borrowed from the Atari 7800 version. The sound has been adapted for the SN76489 sound card.

## Neural network

We wanted to add a little twist to this arcade version, so we threw in a small neural network that plays in real time at 25fps!

To enable it, during the intro: Up, down, left, right, fire ...
and Ms. Pac-Man plays on her own, with infinite lives.

## Playing

The game is played with a joystick:
Fire to insert a coin, fire to start the game.

No sound? Any key on the keyboard changes the sound card port (shown in the top-right corner). The choice is confirmed after 2 seconds.

No TO8 at hand? It also runs [in the browser](/toje/?media=%2Freleases%2Fms-pacman%2Fms-pacman.fd&titre=Ms.+Pac-Man&lang=en) with TOJE.

***No commercial use is allowed.***

<div class="row previews">
    <img loading="lazy" decoding="async" src="/images/ms-pacman/ms-pacman-01.webp" alt="Ms. Pac-Man on the Thomson TO8: intro" />
    <img loading="lazy" decoding="async" src="/images/ms-pacman/ms-pacman-02.webp" alt="Ms. Pac-Man on the Thomson TO8: gameplay" />
</div>

---

Special credit to Cameron Hickling and his superb arcade room used as the banner:
<https://www.artstation.com/artwork/GvXlk1>

{% include instructions-noT2.html %}

