# PPL Training: SPHAIR course in HTML5

An HTML5 version of the SPHAIR e-learning course *Grundlagen und Verfahren* (2018),
converted from the original Adobe Flash files with
[swf2html5](https://github.com/redbflying-crypto/Swf2Html5). It runs in any current
browser without Flash. The texts, animations and simulations are unchanged; the
original ActionScript runs in a JavaScript interpreter and the graphics are drawn as SVG.

This is an unofficial conversion. It is not published or endorsed by the Swiss Air
Force or SPHAIR.

## Official online version

The Swiss Air Force publishes the current course online at
**[lernprogramm.sphair.ch](https://lernprogramm.sphair.ch/en/)** (German, French,
Italian and English). It is newer than this conversion of the 2018 Flash version 3.0;
use it for training whenever you can.

## Course content and copyright

The course content (texts, graphics, animations, simulations, sounds, images and menu
data) belongs to its publisher, © 2018 Swiss Air Force / SPHAIR. It stays with them, and
all rights remain theirs.

The `LICENSE` file (Apache 2.0) in this repository doesn't apply to the course content.
Nothing here grants any right to copy, change or redistribute it. For any use beyond
personal training, ask the publisher.

As the course itself states, these materials never replace the Airplane Flight Manual
(AFM). Where they disagree, the AFM applies.

## Opening the course

The course needs a web server; opening `index.html` directly from disk shows a notice
instead, because browsers block its scripts there.

- **Windows:** double-click `start.cmd`. A small web server starts on this computer and
  the course opens in your browser. Close the server window to stop it.
- **macOS, Linux:** run `sh start.sh` in this folder (needs Python 3).
- **Online:** when GitHub Pages is turned on for this repository, open its Pages address.

Choose the language on the start screen. `index.html?debug` logs unsupported calls in
the browser console.

## Folder layout

| Path | Content |
| --- | --- |
| `index.html` | Start page (the player) |
| `SPHAIR.movie.json` | Main menu and navigation |
| `guv/`, `guv_*` | Chapters, simulations, images, sounds and menu XML |
| `shared/` | Fonts and code shared between pages |
| `swf2html5/` | HTML5 player and `files.json`, the list of all files |
| `start.cmd`, `start.sh` | Local web server starters |
