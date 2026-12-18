---
layout: default
title:  Nos projets
description: "wide-dot crée des jeux et démos pour Thomson TO8/TO9+ en assembleur 6809 : Ms. Pac-Man, Prince of Persia, Rick Dangerous, à jouer dans le navigateur."
image: /images/front/front.png
date:   2023-04-14
categories: front
right-image: /images/front/front.webp
---

<div class="highlight-game">
	<a class="highlight-media" href="xenon-2.html">
		<img loading="lazy" decoding="async" src="/images/xenon-2/banner.svg" alt="Xenon 2 Megablast sur Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Jeu complet</span>
		<h3>Xenon 2 Megablast</h3>
		<p>Le shoot-them-up des Bitmap Brothers porté de l'Atari ST sur TO8 : 5 niveaux, 1 ou 2 joueurs, la boutique de Colin et la musique de Bomb the Bass, en option sur MT-32.</p>
		<div class="highlight-actions">
			<a href="xenon-2.html" class="button primary">La fiche du jeu</a>
			<a href="/toje/?media=%2Freleases%2Fxenon-2%2Fxenon-2.fd&amp;titre=Xenon+2+Megablast" class="button">Jouer dans le navigateur</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="ms-pacman.html">
		<img loading="lazy" decoding="async" src="/images/ms-pacman/banner.webp" alt="Ms. Pac-Man sur Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Jeu complet</span>
		<h3>Ms. Pac-Man</h3>
		<p>La version arcade sur TO8, à 30 images/s, avec un pilote automatique par réseau de neurones. Le premier jeu complet signé wide-dot.</p>
		<div class="highlight-actions">
			<a href="ms-pacman.html" class="button primary">La fiche du jeu</a>
			<a href="/toje/?media=%2Freleases%2Fms-pacman%2Fms-pacman.fd&amp;titre=Ms.+Pac-Man" class="button">Jouer dans le navigateur</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="prince-of-persia.html">
		<img loading="lazy" decoding="async" src="/images/prince-of-persia/banner.jpg" alt="Prince of Persia sur Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Jeu complet</span>
		<h3>Prince of Persia</h3>
		<p>Le jeu de Jordan Mechner sur TO8, porté depuis son code source Apple II, avec son éditeur de niveaux en bonus.</p>
		<div class="highlight-actions">
			<a href="prince-of-persia.html" class="button primary">La fiche du jeu</a>
			<a href="/toje/?media=%2Freleases%2Fprince-of-persia%2Fprince-of-persia.fd&amp;titre=Prince+of+Persia" class="button">Jouer dans le navigateur</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="rick-dangerous.html">
		<img loading="lazy" decoding="async" src="/images/rick/banner.webp" alt="Rick Dangerous sur Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Jeu complet</span>
		<h3>Rick Dangerous</h3>
		<p>La conversion du jeu de Core Design sur TO8, avec ses 4 niveaux, ses pièges et ses musiques, jouable à la manette.</p>
		<div class="highlight-actions">
			<a href="rick-dangerous.html" class="button primary">La fiche du jeu</a>
			<a href="/toje/?media=%2Freleases%2Frick-dangerous%2Frick-dangerous.fd&amp;titre=Rick+Dangerous" class="button">Jouer dans le navigateur</a>
		</div>
	</div>
</div>

<div class="highlight-game">
	<a class="highlight-media" href="battlesquadron.html">
		<img loading="lazy" decoding="async" src="/images/battlesquadron/battlesquadron-ban.webp" alt="Battle Squadron sur Thomson TO8" />
	</a>
	<div class="highlight-body">
		<span class="highlight-kicker">Démo jouable (2 niveaux)</span>
		<h3>Battle Squadron</h3>
		<p>Adaption du célèbre Shoot-Them-Up Amiga sur TO8.</p>
		<div class="highlight-actions">
			<a href="battlesquadron.html" class="button primary">La fiche du jeu</a>
			<a href="/toje/?media=%2Freleases%2Fbattlesquadron%2Fbattlesquadron.rom&amp;titre=Battle+Squadron" class="button">Jouer dans le navigateur</a>
		</div>
	</div>
</div>

Notre groupe travaille actuellement sur 3 projets majeurs de jeux pour Thomson TO8 et TO9+ :

- la conversion/adaptation de [R-Type](/r-type.html), par reverse-engineering de la version arcade de IREM,
- l'adaptation du célèbre [Battle Squadron](https://www.youtube.com/watch?v=P2Igl7zKvjM), inspiré du jeu d'origine sur Amiga,
- la création d'un jeu original, [Goldorak](/goldorak.html), fondé sur le [projet initial Amstrad GX4000](https://amigamuseum.emu-france.info/Fichiers/sites/Goldorak_CPC/Goldorak_CPC.html).

Nos développements sont réalisés en <b>Assembleur 6809</b> (LWASM sur Windows, Linux et MacOS) conjointement avec de l'outillage spécifique réalisé essentiellement en Java. Ces projets s'appuient sur un moteur de jeu (sprites, scrollings, musiques, etc.) réalisé <b>100% en Assembleur 6809</b>.

L'ensemble de nos réalisations, développements en cours ou démos techniques :

<b>Projets de jeux</b>

<div class="front-demos">
{% include games.html %}
</div>

<b>Démos techniques</b>

<div class="front-demos">
{% include demos.html %}
</div>
