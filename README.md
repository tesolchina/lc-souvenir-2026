# LC Buddy Squad — souvenir system (concept page)

English edition, v6.1 · 2026-12-04

Published: https://tesolchina.github.io/lc-souvenir-2026/

A concept page for the LC Souvenir Design Competition. It is **not** an official publication and not
endorsed by the institution. The official logo is overlaid from the institution's master and is not
redrawn or released as an editable asset.

## What this page is for

- A reference implementation of the v6 direction: scenes instead of a four-character row; tote and tee
  split into a simple front and a family-scene back.
- English-only copy that can be lifted into the main FE solution page.

## How to update

1. Edit `index.html` (self-contained CSS and JS).
2. Keep asset paths relative: `./assets/...`.
3. Commit to `master`; GitHub Pages rebuilds automatically.
4. Check the live URL after ~1 minute.

## Assets

- `assets/lc-buddy-squad-v5-base.png` — family reference artwork.
- `assets/LC_CHI-transparent.png` — official lockup used for layout. **Do not reuse elsewhere**; it is
  the institution's mark, reproduced here only to show integration in this proposal.

## Structure

- Hero + the shift from v5.
- Identity system (three channels, size thresholds).
- Four characters.
- Six scenes (generated from the `SCENES` array in the script).
- Front/back split and carrier grid.
- Rotatable **family** turntable (CSS 3D): the four characters orbit; the tote is not the 3D object.
- Compliance rules and v5 → v6 changelog.
