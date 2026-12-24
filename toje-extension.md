---
layout: default
title:  Jouer avec TOJE, l'extension pour Chrome et Firefox
subtitle: Un clic droit sur le lien d'un jeu TO8, et il démarre dans le navigateur.
description: "Jouer avec TOJE : l'extension Chrome et Firefox qui lance un jeu Thomson TO8 d'un clic droit sur son lien, dans l'émulateur TOJE Web. Installation pas à pas."
image: /images/toje/extension-fr.png
date:   2026-12-24
categories: article
download: /releases/toje-extension/jouer-avec-toje-1.0.0.zip
---

Vous tombez sur un jeu Thomson TO8 au détour d'un site ou d'un forum ? Avec l'extension **Jouer avec TOJE**, plus besoin de le télécharger ni de le décompresser : **clic droit sur le lien, puis « Jouer avec TOJE »**. Le jeu démarre dans un nouvel onglet, dans notre émulateur [TOJE Web](/toje-web.html).

<figure class="toje-figure">
	<img loading="lazy" decoding="async" src="/images/toje/extension-fr.webp" width="1500" height="979" alt="Menu du clic droit sur le lien d'un jeu, avec l'entrée Jouer avec TOJE" />
	<figcaption>Le menu du clic droit dans Chrome, sur le lien de téléchargement de Rick Dangerous.</figcaption>
</figure>

L'extension est la même pour tous les navigateurs. Elle fonctionne sur ordinateur, sous Windows, macOS et Linux :

- [Chrome, Edge et Brave](#chrome), version 121 ou plus récente ;
- [Firefox](#firefox), version 140 ou plus récente.

<p><a href="/releases/toje-extension/jouer-avec-toje-1.0.0.zip" class="button primary" download>Télécharger l'extension (ZIP)</a></p>

Elle n'est pas encore dans les boutiques d'extensions de Google et de Mozilla : l'installation se fait donc à la main, en une minute.

## Chrome, Edge et Brave {#chrome}

1. Téléchargez le ZIP ci-dessus et **décompressez-le** dans un dossier que vous garderez : le navigateur relit ce dossier à chaque démarrage.
2. Ouvrez la page des extensions en tapant dans la barre d'adresse `chrome://extensions` (`edge://extensions` dans Edge, `brave://extensions` dans Brave).
3. Activez le **Mode développeur**.
4. Cliquez sur **Charger l'extension non empaquetée** et choisissez le dossier décompressé, celui qui contient `manifest.json`.

L'extension reste installée après un redémarrage. Pour la mettre à jour, remplacez le contenu du dossier, puis cliquez sur la flèche circulaire de l'extension dans cette même page.

## Firefox {#firefox}

Firefox n'installe durablement que les extensions signées par Mozilla, et la nôtre ne l'est pas encore. En attendant, elle se charge **pour la session en cours** :

1. Téléchargez le ZIP ci-dessus, **sans le décompresser**.
2. Tapez dans la barre d'adresse `about:debugging#/runtime/this-firefox`.
3. Cliquez sur **Charger un module complémentaire temporaire…** et choisissez le ZIP.

Elle disparaît à la fermeture de Firefox : il faut alors refaire ces étapes.

## L'essayer

Faites un clic droit sur l'un de ces liens, puis choisissez « Jouer avec TOJE » :

- **Ici** : [la disquette de Rick Dangerous](/releases/rick-dangerous/rick-dangerous.fd).
- **[DCMOTO](https://dcmoto.pages-perso.free.fr/)** : [L'Aigle d'Or](https://dcmoto.pages-perso.free.fr/programmes/l-aigle-d-or/l-aigle-d-or_to8fd.zip). Prenez les archives dont le nom finit par `_to8fd.zip` (disquette) ou `_to8sd.zip` (carte SDDrive).
- **[Forum System-cfg](https://forum.system-cfg.com/)** : [Elite](https://forum.system-cfg.com/download/file.php?id=50028), une pièce jointe en `.7z`. C'est une carte SDDrive : le jeu se choisit dans son menu, avec les flèches puis Entrée.
- **[Forum Logicielsmoto](https://www.logicielsmoto.com/phpBB/)** : [pwm_5khz](https://www.logicielsmoto.com/phpBB/download/file.php?id=208), un morceau de musique en pièce jointe.
- **[GitHub](https://github.com/OlivierP-To8/NyanCat)** : [NyanCat](https://github.com/OlivierP-To8/NyanCat/releases/download/v1.1/NyanCatTO8.zip), l'archive d'une *release*.

Sur ces sites, le clic droit se fait directement sur le lien de téléchargement. Si vous enchaînez trop vite les fichiers de System-cfg, le forum les refuse un moment : attendez un peu avant de réessayer.

## Les liens reconnus

- Disquettes `.fd` et `.sap`, cartes SDDrive `.sd`, cartouches `.rom`.
- Archives `.zip` et `.7z` qui contiennent l'un de ces fichiers.
- Pièces jointes des forums, dont l'adresse ne dit pas le nom du fichier.

L'entrée apparaît sur tous les liens `.zip` et `.7z`, car rien dans l'adresse ne dit ce que contient l'archive. S'il n'y a pas de jeu TO8 dedans, l'émulateur vous le dira.

Deux cas ne passent pas : les archives découpées en plusieurs parties (`.zip.001`, `.zip.002`…), qu'il faut ouvrir depuis [TOJE Web](/toje/), et les fichiers réservés aux membres connectés d'un forum, à télécharger soi-même.

## Et mes données ?

L'extension ne lit pas les pages que vous visitez : sa seule permission est d'ajouter une entrée au menu du clic droit. Quand vous cliquez sur « Jouer avec TOJE », et seulement à ce moment, l'adresse du lien est transmise à wide-dot.com pour lancer le jeu. Si le site qui héberge le fichier refuse qu'une autre page le lise, le téléchargement passe par un relais.
