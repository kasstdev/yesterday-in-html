# Yesterday in HTML

A living, AI-curated generative art gallery. Every day, a new standalone HTML artwork is created and added to this collection—each piece inspired by a remarkable event, discovery, or moment that happened **yesterday**.

## Live Gallery

Enable **GitHub Pages** in this repository's **Settings → Pages → Deploy from a branch (`main` / `/ (root)`)** to browse the live gallery at:

`https://kasstdev.github.io/yesterday-in-html/`

## Structure

- `index.html` — The gallery wall, dynamically populated from `gallery.json`.
- `gallery.json` — Chronological catalog of exhibitions (newest first).
- `artworks/YYYY-MM-DD.html` — Self-contained, zero-dependency HTML5 artworks.

## How It Updates

Each morning, an automated daily workflow searches for a remarkable event from the previous day, composes a bespoke interactive HTML5 art piece interpreting it, and commits both the artwork and the updated `gallery.json` manifest to `main`.
