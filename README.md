# VELOX® Brand Identity Guidelines

Static documentation framework for the VELOX® identity system — plain HTML, CSS and Markdown. No framework, no bundler, no build step required to view it.

Live: https://logansolamanhermes.github.io/velox/

## Skin

VELOX® is skinned from its own doctrine, not from a shared shell: Asphalt #171717, Bone #F5F5F4, Acid Green #84CC16, distressed ring portal, FEATHERWEIGHT..

Bone ground, asphalt ink, acid-green signal. Grotesque display, distressed-ring portal, gram-weight monospace, dusty desert-trail rhythm.

## Structure

```
index.html              00 Overview & Contents
01-brand-mission.html   01 Brand Mission & Behavior
02-logo-distressed-ring.html   02 Logo & The Distressed Ring Portal
03-graphic-ingredients.html  03 Graphic Ingredients
04-typography.html      04 Typography & Hierarchy
05-color-volume.html    05 Color & Brand Volume
06-photography.html     06 Photography & Art Direction
07-motion-broadcast.html 07 Motion & Broadcast
08-apparel-labeling.html 08 Apparel & Labeling
09-digital-social.html  09 Digital, Social & Co-Branding
10-factory-sourcing.html  Module 2 · Factory Sourcing Matrix
11-launch-budget.html     Module 3 · Launch Budget & Financial Projection
12-gtm-roadmap.html       Module 4 · Go-To-Market Roadmap

content/                Markdown — the source of truth
  _config.json          title, mantra, nav order, groups, links
  _search.json          generated search index
assets/css/velox.css     design tokens + layout (brand skin)
assets/js/velox.js       theme, drawer, search, TOC highlight (content is baked in at build time; no runtime renderer)
assets/img/             drop artwork here — slots pick it up automatically
tools/build_pages.py    renders content/*.md into pure static .html pages (no runtime fetch)
tools/build_search.py   regenerates content/_search.json
```

## Adding or editing a page

1. Edit or add `content/<slug>.md`.
2. Register it in `content/_config.json` under `nav` (`num`, `title`, `slug`, `href`, `group`).
3. Run `python3 tools/build_search.py` so the ⌘K index includes it, then `python3 tools/build_pages.py`.

## Deployment

`.github/workflows/deploy.yml` publishes to GitHub Pages on every push to `main` (Source: GitHub Actions). `.nojekyll` is present so the legacy Jekyll deployment cannot drop underscore-prefixed files.
