---
layout: default
title:  Play with TOJE, the Chrome and Firefox extension
subtitle: Right-click a TO8 game link and it starts in your browser.
description: "Play with TOJE: the Chrome and Firefox extension that launches a Thomson TO8 game from a right-click on its link, in the TOJE Web emulator. Step-by-step setup."
image: /images/toje/extension-en.png
date:   2026-12-24
categories: article
download: /releases/toje-extension/jouer-avec-toje-1.0.0.zip
---

Found a Thomson TO8 game on a website or a forum? With the **Play with TOJE** extension there is no need to download or unzip it: **right-click the link, then "Play with TOJE"**. The game starts in a new tab, in our [TOJE Web](/en/toje-web.html) emulator.

<figure class="toje-figure">
	<img loading="lazy" decoding="async" src="/images/toje/extension-en.webp" width="1500" height="979" alt="Right-click menu on a game link, with the Play with TOJE entry" />
	<figcaption>The right-click menu in Chrome, on the Rick Dangerous download link.</figcaption>
</figure>

The same extension works in every supported browser, on Windows, macOS and Linux computers:

- [Chrome, Edge and Brave](#chrome), version 121 or later;
- [Firefox](#firefox), version 140 or later.

<p><a href="/releases/toje-extension/jouer-avec-toje-1.0.0.zip" class="button primary" download>Download the extension (ZIP)</a></p>

It is not in the Google and Mozilla extension stores yet, so you install it by hand, which takes a minute.

## Chrome, Edge and Brave {#chrome}

1. Download the ZIP above and **unzip it** into a folder you will keep: the browser reads that folder again each time it starts.
2. Open the extensions page by typing `chrome://extensions` in the address bar (`edge://extensions` in Edge, `brave://extensions` in Brave).
3. Turn on **Developer mode**.
4. Click **Load unpacked** and pick the unzipped folder, the one that contains `manifest.json`.

The extension stays installed after a restart. To update it, replace the contents of the folder, then click the extension's circular arrow on the same page.

## Firefox {#firefox}

Firefox only installs extensions permanently when Mozilla has signed them, and ours is not signed yet. Until then, you can load it **for the current session**:

1. Download the ZIP above and **do not unzip it**.
2. Type `about:debugging#/runtime/this-firefox` in the address bar.
3. Click **Load Temporary Add-on…** and pick the ZIP.

It goes away when you close Firefox, and you then have to repeat these steps.

## Try it

Right-click one of these links, then choose "Play with TOJE":

- **Here**: [the Rick Dangerous disk](/releases/rick-dangerous/rick-dangerous.fd).
- **[DCMOTO](https://dcmoto.pages-perso.free.fr/)**: [L'Aigle d'Or](https://dcmoto.pages-perso.free.fr/programmes/l-aigle-d-or/l-aigle-d-or_to8fd.zip). Pick the archives whose name ends with `_to8fd.zip` (disk) or `_to8sd.zip` (SDDrive card).
- **[System-cfg forum](https://forum.system-cfg.com/)**: [Elite](https://forum.system-cfg.com/download/file.php?id=50028), a `.7z` attachment. It is an SDDrive card: pick the game in its menu with the arrow keys, then Enter.
- **[Logicielsmoto forum](https://www.logicielsmoto.com/phpBB/)**: [pwm_5khz](https://www.logicielsmoto.com/phpBB/download/file.php?id=208), a piece of music as an attachment.
- **[GitHub](https://github.com/OlivierP-To8/NyanCat)**: [NyanCat](https://github.com/OlivierP-To8/NyanCat/releases/download/v1.1/NyanCatTO8.zip), a release archive.

On these sites, right-click the download link itself. If you open System-cfg files too quickly one after another, the forum refuses them for a while: wait a little before trying again.

## Supported links

- `.fd` and `.sap` disks, `.sd` SDDrive cards, `.rom` cartridges.
- `.zip` and `.7z` archives that contain one of these files.
- Forum attachments, whose address does not show the file name.

The entry appears on every `.zip` and `.7z` link, because the address does not tell what the archive contains. If there is no TO8 game inside, the emulator will say so.

Two cases do not work: archives split into several parts (`.zip.001`, `.zip.002`…), which you open from [TOJE Web](/toje/) instead, and files reserved for logged-in forum members, which you have to download yourself.

## What about my data?

The extension does not read the pages you visit: its only permission is to add an entry to the right-click menu. When you click "Play with TOJE", and only then, the address of the link is sent to wide-dot.com to launch the game. If the site hosting the file does not let other pages read it, the download goes through a relay.
