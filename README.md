# MTG Art Forge

Open community archive of high-DPI extended and borderless Magic: The Gathering card artworks and print-ready proxy renders.

Every entry preserves:
- **Raw 2K extended artwork** (`art-*.png`) so you can drop it straight into CardConjurer, Proxyshop, or localized frames.
- **810 DPI print-ready render** (`card-*.png`) with crisp vector typography, accurate set symbol, and original artist attribution (without Wizards copyright/TM text, following standard proxy community conventions).
- **Structured metadata** (`meta.json` + root `catalog.json`) keyed by Scryfall ID, set code, and collector number.

## Storage Architecture

- **Git repository**: lightweight `catalog.json`, per-card `meta.json`, WebP preview thumbnails, and the static gallery in `docs/`.
- **GitHub Releases (`set-<code >`)**: full-resolution lossless PNGs (`art-*.png` and `card-*.png`) with direct permanent download links referenced in `catalog.json`.

## Browse the Gallery

Visit the live gallery on GitHub Pages: `https://arcanite24.github.io/mtg-art-forge/`

## Attribution & Fan Content Notice

Original card illustrations belong to their respective credited artists and Wizards of the Coast. This repository is unofficial Fan Content permitted under the Fan Content Policy, intended strictly for personal playtest and binder proxy printing (not for sale).
