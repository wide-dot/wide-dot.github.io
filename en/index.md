---
layout: default
title:  Our projects
description: "wide-dot makes games and demos for the Thomson TO8/TO9+ in 6809 assembly: Ms. Pac-Man, Prince of Persia, Rick Dangerous, playable in your browser."
image: /images/front/front.png
date:   2023-04-14
categories: front
right-image: /images/front/front.webp
---

<div class="highlight-game">
	<a class="highlight-media" href="/en/xenon-2.html">
		<img loading="lazy" decoding="async" src="/images/xenon-2/banner.svg" alt="Xenon 2 Megablast on Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Full game</span>
		<h3>Xenon 2 Megablast</h3>
		<p>The Bitmap Brothers' shoot-them-up ported from the Atari ST to the TO8: 5 levels, 1 or 2 players, Colin's shop and the Bomb the Bass music, optionally on an MT-32.</p>
		<div class="highlight-actions">
			<a href="/en/xenon-2.html" class="button primary">Game page</a>
			<a href="/toje/?media=%2Freleases%2Fxenon-2%2Fxenon-2.fd&amp;titre=Xenon+2+Megablast&amp;lang=en" class="button">Play in your browser</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="/en/ms-pacman.html">
		<img loading="lazy" decoding="async" src="/images/ms-pacman/banner.webp" alt="Ms. Pac-Man on Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Full game</span>
		<h3>Ms. Pac-Man</h3>
		<p>The arcade version on the TO8, running at 30 frames/s, with a neural-network autopilot. The first full game released by wide-dot.</p>
		<div class="highlight-actions">
			<a href="/en/ms-pacman.html" class="button primary">Game page</a>
			<a href="/toje/?media=%2Freleases%2Fms-pacman%2Fms-pacman.fd&amp;titre=Ms.+Pac-Man&amp;lang=en" class="button">Play in your browser</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="/en/prince-of-persia.html">
		<img loading="lazy" decoding="async" src="/images/prince-of-persia/banner.jpg" alt="Prince of Persia on Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Full game</span>
		<h3>Prince of Persia</h3>
		<p>Jordan Mechner's game on the TO8, ported from its Apple II source code, with its level editor as a bonus.</p>
		<div class="highlight-actions">
			<a href="/en/prince-of-persia.html" class="button primary">Game page</a>
			<a href="/toje/?media=%2Freleases%2Fprince-of-persia%2Fprince-of-persia.fd&amp;titre=Prince+of+Persia&amp;lang=en" class="button">Play in your browser</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="/en/rick-dangerous.html">
		<img loading="lazy" decoding="async" src="/images/rick/banner.webp" alt="Rick Dangerous on Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Full game</span>
		<h3>Rick Dangerous</h3>
		<p>The conversion of Core Design's game on the TO8, with its 4 levels, its traps and its music, played with a joystick.</p>
		<div class="highlight-actions">
			<a href="/en/rick-dangerous.html" class="button primary">Game page</a>
			<a href="/toje/?media=%2Freleases%2Frick-dangerous%2Frick-dangerous.fd&amp;titre=Rick+Dangerous&amp;lang=en" class="button">Play in your browser</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="/en/battlesquadron.html">
		<img loading="lazy" decoding="async" src="/images/battlesquadron/battlesquadron-ban.webp" alt="Battle Squadron on Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Playable demo (2 levels)</span>
		<h3>Battle Squadron</h3>
		<p>Adaptation of the famous Amiga shoot-'em-up on the TO8.</p>
		<div class="highlight-actions">
			<a href="/en/battlesquadron.html" class="button primary">Game page</a>
			<a href="/toje/?media=%2Freleases%2Fbattlesquadron%2Fbattlesquadron.rom&amp;titre=Battle+Squadron&amp;lang=en" class="button">Play in your browser</a>
		</div>
	</div>
</div>

Our group is currently working on 3 major game projects for the Thomson TO8 and TO9+:

- the conversion/adaptation of [R-Type](/en/r-type.html), by reverse-engineering IREM's arcade version,
- the adaptation of the famous [Battle Squadron](https://www.youtube.com/watch?v=P2Igl7zKvjM), inspired by the original Amiga game,
- the creation of an original game, [Goldorak](/en/goldorak.html), based on the [initial Amstrad GX4000 project](https://amigamuseum.emu-france.info/Fichiers/sites/Goldorak_CPC/Goldorak_CPC.html).

Our software is written in <b>6809 Assembly</b> (LWASM on Windows, Linux and MacOS) together with dedicated tooling written mostly in Java. These projects are built on a game engine (sprites, scrolling, music, etc.) written <b>100% in 6809 Assembly</b>.

All our productions, work in progress and technical demos:

<b>Game projects</b>

<div class="front-demos">
{% include games.html %}
</div>

<b>Technical demos</b>

<div class="front-demos">
{% include demos.html %}
</div>
