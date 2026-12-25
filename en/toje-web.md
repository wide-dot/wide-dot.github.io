---
layout: default
title:  TOJE Web, the TO8 emulator in your browser
subtitle: The same Java emulation core, compiled to WebAssembly.
description: "TOJE Web: the Thomson TO8 emulator in your browser, nothing to install. The Java emulation core compiled to WebAssembly, even on smartphones."
image: /images/toje/toje-web.png
date:   2026-11-03
categories: article
---

TOJE (TO Java Emulator) is the Thomson TO8 emulator we use to develop and test our 6809 assembly games. Its web version, **TOJE Web**, runs the very same machine in a browser or smartphone page, with nothing to install: the emulation core is written in Java and compiled to WebAssembly.

<figure class="toje-figure">
	<img loading="lazy" decoding="async" src="/images/toje/toje-web.webp" alt="TOJE Web running Ms. Pac-Man in a page" />
	<figcaption>TOJE Web, here with Ms. Pac-Man launched from a direct link.</figcaption>
</figure>

## A TO8 emulator written in Java

It is a **Thomson TO8** emulator written in Java 21. We built it to have a cross-platform emulator whose source code we fully control, so that we can add every debugging tool our development work requires.

The project follows a strict hexagonal architecture: the **domain** depends on no infrastructure library. It holds the complete emulation of the MC6809 CPU, the memory and its banking, the video gate array, the sound, the I/O and the media. Around it, adapters provide rendering, audio, joysticks and debugging: libGDX and Swing for the desktop, an HTML page for the web.

<figure class="toje-figure toje-schema">
	<a href="/images/toje/architecture-toje-en.svg" title="Open the full-size diagram"><img loading="lazy" decoding="async" src="/images/toje/architecture-toje-en.svg" width="1320" height="850" alt="TOJE hexagonal architecture: the domain in the centre, the libGDX and Swing adapters, the composition root, and the MCP and web front ends" /></a>
	<figcaption>The TOJE hexagon: all dependencies point towards the domain, and the animated dots follow the picture, the sound and the input. <a href="/images/toje/architecture-toje-en.svg">Open full size</a></figcaption>
</figure>

The core is also the team's development tool: the desktop version, not released for now, exposes an MCP server with 88 tools (breakpoints qualified by memory page, cycle-accurate profiler, hardware trace, rewind, lossless captures) through which an agent drives the machine.

<figure class="toje-figure toje-schema">
	<a href="/images/toje/architecture-toje-mcp-en.svg" title="Open the full-size diagram"><img loading="lazy" decoding="async" src="/images/toje/architecture-toje-mcp-en.svg" width="1320" height="620" alt="TOJE MCP: a request followed from end to end, from the agent to the emulated machine" /></a>
	<figcaption>A request followed from end to end, from the agent to the TO8 machine, then the response. <a href="/images/toje/architecture-toje-mcp-en.svg">Open full size</a></figcaption>
</figure>

## From Java to WebAssembly

So that retrogamers and retrocoders can easily try our productions, we made a simplified, public edition of it that runs in the browser.

The web version rewrites nothing: it compiles the Java code of the **domain, unchanged**, with TeaVM to **WebAssembly GC**. The resulting module weighs about 1.6 MB, TO8 ROMs included, and is wrapped in an HTML page that handles the canvas, sound, joysticks, files and browser storage.

The interface between the two is minimal. The page asks for a frame, the module returns an image and 882 audio samples, enough to keep up with the TO8's 50 Hz. Everything happens **on the visitor's side**: no server emulates anything, media are downloaded from the site (or opened from disk) and saved games stay in the browser.

<figure class="toje-figure toje-schema">
	<a href="/images/toje/architecture-toje-web-en.svg" title="Open the full-size diagram"><img loading="lazy" decoding="async" src="/images/toje/architecture-toje-web-en.svg" width="1320" height="840" alt="TOJE Web: build by TeaVM, then execution in the browser tab" /></a>
	<figcaption>TOJE Web: at the top, how the module is built; at the bottom, what runs in the tab. <a href="/images/toje/architecture-toje-web-en.svg">Open full size</a></figcaption>
</figure>

This requires a recent browser with Wasm GC: **Chrome 119+, Firefox 120+, Safari 18.2+**.

## What is supported

- **Media**: `.fd` and `.sap` floppy disks on two drives (hot swapping, boot from either one), `.sd` SDDrive cards with the real firmware, `.rom` cartridges and MegaROM.
- **Sound**: the TO8 buzzer, plus the SN76489, YM2413 and MEA8000 speech synthesis expansion cards.
- **Input**: positional AZERTY keyboard mapped to the TO8 matrix, two joysticks on their ports, two-button Thomson mouse, touch controls, on-screen TO8 keyboard and the phone's keyboard.
- **Display**: exact TO8 pixel aspect ratio (59:64), coverage-based smoothing in WebGL, "sharp pixels" mode, CRT screen and full screen.
- **Saved games**: an automatic save every minute and three manual slots, in the browser, with a thumbnail. Resuming remounts the media, then restores the complete machine state.
- **My disks**: writable working copies and blank disks, kept in the browser and downloadable as `.fd`. The originals remain protected and untouched.
- **Comfort**: fast loading, speed-up by holding `F7`, drive activity light, PNG screenshots and direct links `?media=…&titre=…`.

It all works **offline** too: once the page is loaded, a service worker keeps the module and the media already played.

## What TOJE Web is not

- TOJE emulates **only** the TO8, not the whole Thomson range: no MO5, no TO9, no TO9+.
- **No debugging tools.** Breakpoints, the profiler and the trace stay in the desktop version, which is not publicly available: the browser is meant for playing.

## Launch

Every game page has a **Play in your browser** button. For a game found on another site, the [Play with TOJE](/en/toje-extension.html) extension launches it from a right-click on its link. To start from scratch, open the emulator directly and drag a disk onto it.

<p><a href="/toje/" class="button primary">Launch TOJE Web</a></p>
