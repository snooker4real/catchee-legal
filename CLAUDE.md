# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

catchee.space: the static marketing and legal site for Catchee, in French. Plain HTML/CSS/JS with no build step and no package.json, published by GitHub Pages from `main` (`CNAME` = catchee.space). A push to `main` is the deploy.

- `index.html`: the landing page. Its sections are anchors (`#swipe`, `#candidats`, `#fonctionnement`, `#recruteurs`, `#mise-a-jour`, `#telecharger`, `#contact`). `#telecharger` holds the store links, the QR codes (`assets/img/qr-*.svg`), and the card that sends users to the installable recruiter dashboard (dashboard.catchee.space).
- `privacy/index.html` (the privacy policy, linked from the stores) and `mentions-legales/index.html` (the legal notice, still incomplete).

## Design system

The page is built on the taste-skill system in `assets/`. Reuse it instead of writing new CSS or JS:
- `assets/system.css` (in `<head>`) and `assets/system.js` (once, at the end of `<body>`) handle nav, tabs and text highlight. Their header comments document the contract.
- Component CSS lives in `assets/ui/`, `layout/`, `motion/`, `backgrounds/`, `icons/` and `diagrams/`. Scroll moments live in `assets/moments/`.
- Layout uses a 12-column grid with `span-N` classes, for example 4 × `span-3` for the download cards.
- Fonts are self-hosted in `assets/fonts/` (Instrument Sans, DM Mono). Load nothing from Google or other CDNs.
- Icons in `assets/icons/`: `ui-*.svg` are Lucide (ISC), the store badges come from gilbarbara/logos (CC0).
- `system.js` lazy-imports `assets/effects/fx.js` (untracked) when an element has `data-fx` or `data-glow`: commit `assets/effects/` before using them.
- Most of the taste-skill kit in `assets/` (demos, labs, unused moments and components, `index.json`) is local and untracked. Commit only the files the pages actually load, plus `assets/icons/icons-credits.json`: add an entry there for every new icon (Lucide's ISC license requires the notice).
- Tone: professional, no emojis.

## Checking changes

- Serve locally with any static server, e.g. `python3 -m http.server 8123`. Check at 1440 px and 390 px wide; `shots/` holds reference captures at those widths.
- `.taste-skill/` holds the taste-skill gate state (`gate.json`, `waivers.json`). It is gitignored, like `shots/`.
