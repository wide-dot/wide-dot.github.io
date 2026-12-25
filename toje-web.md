---
layout: default
title:  TOJE Web, l'émulateur TO8 dans le navigateur
subtitle: Le même cœur d'émulation Java, compilé en WebAssembly.
description: "TOJE Web : l'émulateur Thomson TO8 dans le navigateur, sans installation. Le cœur d'émulation Java compilé en WebAssembly, même sur smartphone."
image: /images/toje/toje-web.png
date:   2026-11-03
categories: article
---

TOJE (TO Java Emulator) est l'émulateur Thomson TO8 que nous utilisons pour développer et tester nos jeux en assembleur 6809. Sa version web, **TOJE Web**, fait tourner la même machine dans une page d'un navigateur ou d'un smartphone, sans rien installer : le cœur d'émulation est écrit en Java et compilé en WebAssembly.

<figure class="toje-figure">
	<img loading="lazy" decoding="async" src="/images/toje/toje-web.webp" alt="TOJE Web faisant tourner Ms. Pac-Man dans une page" />
	<figcaption>TOJE Web, ici avec Ms. Pac-Man lancé par un lien direct.</figcaption>
</figure>

## Un émulateur TO8 écrit en Java

C'est un émulateur **Thomson TO8** écrit en Java 21. Nous l'avons développé pour disposer d'un émulateur multiplateforme dont nous maîtrisons entièrement le code source, afin d'y ajouter tous les outils de débogage nécessaires à nos phases de développement.

Le projet suit une architecture hexagonale stricte : le **domaine** ne dépend d'aucune bibliothèque d'infrastructure. Il contient l'émulation complète du processeur MC6809, de la mémoire et de sa pagination, du gate array vidéo, du son, des entrées-sorties et des médias. Autour, des adaptateurs apportent le rendu, l'audio, les manettes et le débogage : libGDX et Swing pour le bureau, une page HTML pour le web.

<figure class="toje-figure toje-schema">
	<a href="/images/toje/architecture-toje.svg" title="Ouvrir le schéma en grand"><img loading="lazy" decoding="async" src="/images/toje/architecture-toje.svg" width="1320" height="850" alt="Architecture hexagonale de TOJE : le domaine au centre, les adaptateurs libGDX et Swing, la racine de composition, et les habillages MCP et web" /></a>
	<figcaption>L'hexagone de TOJE : toutes les dépendances pointent vers le domaine, les points animés suivent l'image, le son et les entrées. <a href="/images/toje/architecture-toje.svg">Ouvrir en grand</a></figcaption>
</figure>

Le cœur est aussi l'outil de développement de l'équipe : la version bureau, pour le moment non diffusée, expose un serveur MCP de 88 outils (points d'arrêt qualifiés par page mémoire, profileur au cycle, trace matérielle, rembobinage, captures sans perte) grâce auquel un agent pilote la machine.

<figure class="toje-figure toje-schema">
	<a href="/images/toje/architecture-toje-mcp.svg" title="Ouvrir le schéma en grand"><img loading="lazy" decoding="async" src="/images/toje/architecture-toje-mcp.svg" width="1320" height="620" alt="TOJE MCP : une demande suivie de bout en bout, de l'agent à la machine émulée" /></a>
	<figcaption>Une demande suivie de bout en bout, de l'agent à la machine TO8, puis la réponse. <a href="/images/toje/architecture-toje-mcp.svg">Ouvrir en grand</a></figcaption>
</figure>

## De Java au WebAssembly

Pour que les rétrogamers et les rétrocodeurs puissent essayer nos productions facilement, nous en avons fait une déclinaison simplifiée et publique, exécutable dans le navigateur.

La version web ne réécrit rien : elle compile le code Java du **domaine, inchangé**, avec TeaVM vers **WebAssembly GC**. Le module produit pèse environ 1,6 Mo, ROMs du TO8 comprises, et une page HTML l'entoure : c'est elle qui gère le canvas, le son, les manettes, les fichiers et le stockage du navigateur.

Le dialogue entre les deux est minimal. La page demande une trame, le module rend une image et 882 échantillons audio, de quoi tenir le 50 Hz du TO8. Tout se passe **côté visiteur** : aucun serveur n'émule quoi que ce soit, les médias sont téléchargés depuis le site (ou ouverts depuis le disque) et les parties sauvegardées restent dans le navigateur.

<figure class="toje-figure toje-schema">
	<a href="/images/toje/architecture-toje-web.svg" title="Ouvrir le schéma en grand"><img loading="lazy" decoding="async" src="/images/toje/architecture-toje-web.svg" width="1320" height="840" alt="TOJE Web : construction par TeaVM, puis exécution dans l'onglet du navigateur" /></a>
	<figcaption>TOJE Web : en haut, la construction du module ; en bas, ce qui tourne dans l'onglet. <a href="/images/toje/architecture-toje-web.svg">Ouvrir en grand</a></figcaption>
</figure>

Il faut pour cela un navigateur récent, avec Wasm GC : **Chrome 119+, Firefox 120+, Safari 18.2+**.

## Ce qui est supporté

- **Médias** : disquettes `.fd` et `.sap` sur deux lecteurs (changement à chaud, démarrage sur l'une ou l'autre), cartes SDDrive `.sd` avec le firmware réel, cartouches `.rom` et MegaROM.
- **Son** : le buzzer du TO8, plus les cartes d'extension SN76489, YM2413 et la synthèse vocale MEA8000.
- **Entrées** : clavier positionnel AZERTY traduit vers la matrice du TO8, deux manettes sur leurs ports, souris Thomson à deux boutons, commandes tactiles, clavier du TO8 à l'écran et clavier du téléphone.
- **Affichage** : proportions exactes du pixel TO8 (59:64), lissage par couverture en WebGL, mode « pixels nets », écran cathodique et plein écran.
- **Parties** : une sauvegarde automatique chaque minute et trois emplacements manuels, dans le navigateur, avec vignette. Reprendre remonte les médias puis l'état complet de la machine.
- **Mes disquettes** : copies de travail inscriptibles et disquettes vierges, conservées dans le navigateur et téléchargeables en `.fd`. Les originaux restent protégés et intacts.
- **Confort** : chargements rapides, accélération en maintenant `F7`, voyant d'activité du lecteur, capture PNG et liens directs `?media=…&titre=…`.

Le tout fonctionne aussi **hors ligne** : une fois la page chargée, un service worker garde le module et les médias déjà joués.

## Ce que TOJE Web n'est pas

- TOJE émule **uniquement** le TO8, pas toute la gamme Thomson : ni MO5, ni TO9, ni TO9+.
- **Pas d'outillage de débogage.** Les points d'arrêt, le profileur et la trace restent dans la version bureau non disponible publiquement : le navigateur est fait pour jouer.

## Lancer

Chaque page de jeu porte un bouton **Jouer dans le navigateur**. Pour un jeu trouvé sur un autre site, l'extension [Jouer avec TOJE](/toje-extension.html) le lance d'un clic droit sur son lien. Pour partir de zéro, ouvrez directement l'émulateur et glissez-y une disquette.

<p><a href="/toje/" class="button primary">Lancer TOJE Web</a></p>
