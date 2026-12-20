---
layout: default
title:  Xenon 2 Megablast
description: "Xenon 2 Megablast sur Thomson TO8 : le shoot-them-up des Bitmap Brothers converti depuis l'Atari ST en assembleur 6809, cinq niveaux, 1 ou 2 joueurs, musique YM2413 + SN76489 ou MT-32."
image: /images/xenon-2/niveau-1.png
date:   2026-12-18
categories: game
banner: /images/xenon-2/banner.svg
credits:
  - fxrobin (portage 6809)
  - Adnz, wide-dot (musique du jeu en YM2413 + SN76489, VGM)
  - The Bitmap Brothers (jeu original, © 1989)
  - Bomb the Bass (musique « Megablast », Rhythm King Records)
  - David Whittaker (adaptation de la musique sur ordinateur)
  - Nihon Falcom (« Holders of Power », Ys, musique de la cracktro)
download: /releases/xenon-2/xenon-2-v1.0.1.zip
download-files:
  - label: xenon-2.fd (disquette, 640 Ko)
    url: /releases/xenon-2/xenon-2.fd
  - label: xenon-2.sd (SDDrive, 1,25 Mo)
    url: /releases/xenon-2/xenon-2.sd
hardware:
  - Thomson TO8/TO8D
  - Manette dans le premier port
  - Carte son SN76489 (bruitages et musique)
  - Carte son YM2413 (musique en jeu et cracktro)
  - "Facultatif : interface MIDI EF5860 et Roland MT-32"
display-instructions: false
toje:
  - /releases/xenon-2/xenon-2.fd
---

## Description

Le shoot-them-up vertical des Bitmap Brothers, quelle est donc cette diablerie ? Le voici en entier sur TO8.

Il s'agit d'une conversion de la version **Atari ST**, en assembleur 6809, sur le moteur de jeu wide-dot. Les graphismes, les décors, les vagues d'ennemis et leurs trajectoires viennent du ST : ils ont été relevés sur l'original, puis comparés au pixel près avec la version TO8.

> **Fan port.** Ce portage est un hommage, réalisé par un fan et distribué gratuitement. Il ne peut pas être vendu, ni seul ni avec un autre produit. Xenon 2 Megablast appartient à ses ayants droit (voir [Copyright](#copyright)).

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/titre.png" alt="Xenon 2 sur TO8 : écran d'accueil" /><figcaption>L'écran d'accueil, sur la musique de Bomb the Bass.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/cracktro.png" alt="Xenon 2 sur TO8 : la cracktro SMALL-DOT" /><figcaption>La cracktro SMALL-DOT et son menu de triches.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/menu.png" alt="Xenon 2 sur TO8 : le menu SELECT, musique MT-32" /><figcaption>Le menu SELECT, ici avec la musique sur MT-32.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/boutique.webp" alt="Xenon 2 sur TO8 : la boutique de Colin" /><figcaption>La boutique de Colin.</figcaption></figure>
</div>

## Vidéo : le niveau 1, deux musiques

Le niveau 1 jusqu'à la boutique de Colin, joué deux fois dans l'émulateur TOJE : seule la musique change, choisie au menu (MUSIC).

<div class="shots" style="grid-template-columns:repeat(auto-fit,minmax(20em,1fr))">
<figure>
<video src="/images/xenon-2/niveau-1-cartes.mp4" poster="/images/xenon-2/niveau-1-cartes-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 sur Thomson TO8 : le niveau 1, musique des cartes son"></video>
<figcaption><b>Cartes son</b> : la musique est jouée par les cartes d'extension du TO8, un YM2413 (synthèse FM) et un SN76489 (générateur de sons carrés et de bruit). C'est la version par défaut, sans matériel MIDI.</figcaption>
</figure>
<figure>
<video src="/images/xenon-2/niveau-1-mt32.mp4" poster="/images/xenon-2/niveau-1-mt32-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 sur Thomson TO8 : le niveau 1, musique MT-32"></video>
<figcaption><b>MT-32</b> : le TO8 envoie la musique en MIDI, par l'interface EF5860, à un Roland MT-32 (ici émulé). Le synthétiseur externe joue des instruments échantillonnés : timbres plus riches, la batterie en vrais sons de percussion. Les bruitages restent sur la carte son.</figcaption>
</figure>
</div>

## Vidéo : l'écran d'accueil et la cracktro

Deux écrans d'avant la partie, 53 secondes chacun, capturés dans l'émulateur TOJE.

<div class="shots" style="grid-template-columns:repeat(auto-fit,minmax(20em,1fr))">
<figure>
<video src="/images/xenon-2/accueil.mp4" poster="/images/xenon-2/accueil-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 sur Thomson TO8 : l'écran d'accueil et la musique Megablast de Bomb the Bass"></video>
<figcaption><b>L'écran d'accueil</b> : « Megablast » de Bomb the Bass, deux tours de la boucle, jouée en échantillons sur le convertisseur 6 bits du TO8, comme l'original jouait les siens sur l'Atari ST.</figcaption>
</figure>
<figure>
<video src="/images/xenon-2/cracktro.mp4" poster="/images/xenon-2/cracktro-poster.webp" controls playsinline preload="metadata" width="704" height="464" style="width:100%;height:auto" aria-label="Xenon 2 sur Thomson TO8 : la cracktro small-dot"></video>
<figcaption><b>La cracktro</b> : une manette poussée sur l'écran d'accueil ouvre l'écran de triche de small-dot, en 640 × 200 avec des couleurs changées ligne par ligne, son texte qui ondule et sa musique sur la carte YM2413.</figcaption>
</figure>
</div>

## Contenu

- **Les cinq niveaux** et leur scrolling vertical en 16 couleurs, avec le décor qui peut **revenir en arrière**, comme dans l'original : les ennemis du décor déjà passés réapparaissent quand le scroll recule.
- **Les vagues d'ennemis**, les ennemis du décor (canons, tourelles, organes, pinces…), les **mini-boss** de mi-niveau et les **boss** de fin.
- **Le Megablaster** et son armement : tirs latéraux et arrière, lasers, missiles, têtes chercheuses, mines, Electro Ball, Dive, bonus, jusqu'à la panoplie du **Super Nashwan**.
- **La boutique de Colin**, au milieu et à la fin de chaque niveau, pour vendre et acheter armes, bonus et réparations. Il parle, il cligne des yeux, et il vous salue.
- **Le mode 2 joueurs** en alternance, avec HIGH SCORE, CONTINUE et GAME OVER pour chaque joueur.
- La fin de partie, puis **le tour suivant**, plus difficile.

## La boutique de Colin

Colin vous attend au milieu et à la fin de chaque niveau. On commence par **vendre** (SELL) ce qu'on ne veut plus, puis **EXIT** passe à l'**achat** (BUY) : un premier appui du feu sur une case fait annoncer l'objet et son prix par Colin, un second appui (ou le feu sur BUY) l'achète. EXIT ressort et relance le niveau.

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/boutique.png" alt="Xenon 2 sur TO8 : la boutique de Colin, page d'achat" /><figcaption>Achat : toutes les armes et bonus, ici avec les 60 000 crédits de la triche COLIN'S SHOP.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="/images/xenon-2/boutique.webp" alt="Xenon 2 sur TO8 : la boutique de Colin en début de partie" /><figcaption>En début de partie, les cases « ? » sont hors de portée de vos crédits.</figcaption></figure>
</div>

## Niveau 1

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-1.png" alt="Xenon 2 sur TO8 : niveau 1" /><figcaption>Une colonne d'ennemis sous le feu du Megablaster.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-1-b.png" alt="Xenon 2 sur TO8 : niveau 1, tirs latéraux" /><figcaption>Tirs latéraux et rafales.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-1-c.png" alt="Xenon 2 sur TO8 : niveau 1, le boss" /><figcaption>Le boss et son nuage de bulles.</figcaption></figure>
</div>

## Niveau 2

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-2.png" alt="Xenon 2 sur TO8 : niveau 2" /><figcaption>Armement au maximum entre les parois organiques.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-2-b.png" alt="Xenon 2 sur TO8 : niveau 2, capsules d'armes" /><figcaption>Ennemis et capsules d'armes.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-2-c.png" alt="Xenon 2 sur TO8 : niveau 2, le boss" /><figcaption>Le boss du niveau 2.</figcaption></figure>
</div>

## Niveau 3

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-3.png" alt="Xenon 2 sur TO8 : niveau 3" /><figcaption>Le canyon rocheux, tir à pleine puissance.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-3-b.png" alt="Xenon 2 sur TO8 : niveau 3, le serpent" /><figcaption>Le serpent dans la grotte.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-3-c.png" alt="Xenon 2 sur TO8 : niveau 3, le scorpion" /><figcaption>Le scorpion.</figcaption></figure>
</div>

## Niveau 4

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-4.png" alt="Xenon 2 sur TO8 : niveau 4" /><figcaption>Assaut de vaisseaux ennemis.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-4-b.png" alt="Xenon 2 sur TO8 : niveau 4, le mini-boss" /><figcaption>Le mini-boss de mi-niveau.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-4-c.png" alt="Xenon 2 sur TO8 : niveau 4, le boss" /><figcaption>Le boss du niveau 4.</figcaption></figure>
</div>

## Niveau 5

<div class="shots">
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-5.png" alt="Xenon 2 sur TO8 : niveau 5" /><figcaption>La base ennemie.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-5-b.png" alt="Xenon 2 sur TO8 : niveau 5, le vaisseau-mère" /><figcaption>Le vaisseau-mère et son faisceau.</figcaption></figure>
    <figure><img loading="lazy" decoding="async" src="images/xenon-2/niveau-5-c.png" alt="Xenon 2 sur TO8 : niveau 5, le boss final" /><figcaption>Le boss final.</figcaption></figure>
</div>

## Lancer le jeu

- **Disquette** : `xenon-2.fd` (deux faces). Au menu du TO8, choisissez le lecteur de disquette (touche **B**).
- **SDDrive** : copiez `xenon-2.sd` sur la carte SD, puis choisissez-le dans le menu du SDDrive.
- **Navigateur** : pas de TO8 sous la main ? Le jeu tourne aussi [dans le navigateur](/toje/?media=%2Freleases%2Fxenon-2%2Fxenon-2.fd&titre=Xenon+2+Megablast) avec [TOJE](toje-web.html). La musique MT-32 s'y essaie en activant l'option *Extension MIDI → MT-32 émulé*.

Le chargement dure environ une minute, sur le jingle et le logo. Appuyez ensuite sur le bouton à l'écran d'accueil pour ouvrir le menu **SELECT**.

## Commandes

- Manette : diriger le Megablaster. Bouton : tirer (tir automatique avec l'option AUTOFIRE de la boutique).
- **Barre d'espace** : plonger (Dive), si vous en avez acheté à la boutique.
- Boutique : manette pour choisir un article, bouton pour vendre ou acheter, *EXIT* pour sortir.
- À 2 joueurs, chacun joue à son tour, à la même manette. **GET READY PLAYER 1** ou **2** annonce le joueur, le bouton lance son tour.

## Le menu SELECT

Haut / bas pour choisir une ligne, bouton pour la valider :

- **1 PLAYER GAME** / **2 PLAYER GAME** : lancer une partie à 1 ou 2 joueurs.
- **MUSIC** : musique du jeu, voir ci-dessous.
- **SN PORT E7Fx** : adresse de la carte SN76489, le bouton passe à la suivante : `$E7F7` (par défaut), `$E7F6`, `$E7FF`, `$E7FE`. Les bruitages du menu sortent aussitôt par la nouvelle adresse : c'est le test.
- **YM PORT E7Fx** : adresse de la carte YM2413, `$E7FC` (par défaut) ou `$E7F4`.
- **HIGH SCORES** : affiche le tableau des scores (bouton ou une dizaine de secondes pour revenir).

## Son et options audio

- **Écran d'accueil** : la musique *Megablast* de Bomb the Bass, en échantillons sur le **CNA** du TO8. Aucune carte n'est nécessaire.
- **En jeu**, la ligne **MUSIC** du menu propose :
  - **MUSIC ON** : la musique *Megablast* sur les cartes **YM2413** (FM) et **SN76489**.
  - **MUSIC MT32** : la même musique, arrangée pour un **Roland MT-32**, jouée par l'interface MIDI **EF5860**. Ce choix n'apparaît que si le jeu détecte la carte EF5860 au démarrage. Seule la musique passe par le MT-32 : les bruitages restent sur le SN76489, et l'écran d'accueil garde ses échantillons.
  - **MUSIC OFF** : pas de musique, les bruitages restent.
- **Bruitages** : sur la carte **SN76489**, dans tous les cas.
- **Cracktro** : sa musique, *Holders of Power* (Ys), est jouée sur le **YM2413**.

## Cracktro et triches

Sur l'écran d'accueil, poussez la manette dans une direction, **sans appuyer sur le bouton** : la cracktro **SMALL-DOT** s'affiche, avec son trainer +5, son logo en raster et son scroller.

- Haut / bas : choisir une ligne.
- Gauche / droite ou bouton : changer la valeur.
- Bouton sur *BACK TO THE TITLE* : retour à l'écran d'accueil, puis bouton pour jouer.

Au choix :

- **INVINCIBILITY** : invincibilité. Le décor fait encore exploser le vaisseau, mais sans perte de vie.
- **MAXIMUM WEAPONS** : toutes les armes au maximum, avec la panoplie du Super Nashwan.
- **INFINITE LIVES** : vies infinies.
- **STARTING LEVEL** : niveau de départ, de 1 à 5.
- **COLIN'S SHOP** : la partie commence à la boutique de Colin, avec 60 000 crédits à dépenser.

Les triches restent actives après un GAME OVER, jusqu'au prochain démarrage du TO8.

## Copyright

- **Xenon 2 Megablast** © 1989 The Bitmap Brothers, édité par Image Works (Mirrorsoft). Graphismes, niveaux et design viennent de la version Atari ST.
- Musique **« Megablast (Hip Hop on Precinct 13) »** © Bomb the Bass (Tim Simenon), Rhythm King Records, adaptée par David Whittaker.
- Musique de la cracktro : **« Holders of Power »**, Ys © Nihon Falcom (version FM).
- Musique du jeu sur YM2413 et SN76489 (VGM) : Adnz (wide-dot).
- Portage TO8 et optimisations spécifiques du moteur de jeu Wide-Dot : fxrobin.

Ce portage est une réalisation de fan, non officielle, sans lien avec les ayants droit. ***Il est distribué gratuitement et ne peut pas être vendu. Aucune exploitation commerciale n'est autorisée.***

## Versions

- **1.0.1** (20 décembre 2026) : l'organe de la paroi droite, juste après la boutique de Colin au niveau 1, reste calé sur le décor.
- **1.0** (18 décembre 2026) : première version complète, cinq niveaux, 1 ou 2 joueurs, musique YM2413 + SN76489 ou MT-32.
