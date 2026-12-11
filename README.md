# LC Buddy Squad — souvenir system (concept page)

English edition, current · 2026-12-11

Published: https://tesolchina.github.io/lc-souvenir-2026/

A concept page for the LC Souvenir Design Competition. It is **not** an official publication and not
endorsed by the institution. The official logo is overlaid from the institution's master and is not
redrawn or released as an editable asset.

## What this page is for

- The public, login-free mirror of the entry: same content as the Doubao preview page, served from
  GitHub Pages so reviewers can open it from any browser.
- v7 direction: clean front, full lockup on the torso back panel; the seal is worn as a chest insignia
  on the enamel pin set only.
- Chat sticker pack in layout B: loose bilingual type beside the character, no bubble frame.
- Rotatable family turntable (WebGL / Three.js, vendored locally, CSS fallback if WebGL is unavailable).

## How to update

1. Treat `web-entry/` in `simongtd` as the source of truth; this folder is a copy of its `index.html`
   and `assets/`.
2. Keep asset paths relative: `assets/...`.
3. Commit to `master`; GitHub Pages rebuilds automatically.
4. Check the live URL after ~1 minute.

## Assets

- `assets/pins.jpg` — enamel pin set, seal chest insignia.
- `assets/chat/` — 8 chat stickers (1024² transparent) plus `sticker-sheet.jpg`.
- `assets/characters/` — transparent character cut-outs.
- `assets/logo-transparent.png` / `assets/logo.png` — official lockup used for layout. **Do not reuse
  elsewhere**; it is the institution's mark, reproduced here only to show integration in this proposal.

## Structure

- Overview, concept, souvenirs (hash routes: `#overview`, `#concept`, `#souvenirs`).
- Identity system and size thresholds; four characters; carrier grid.
- Rotatable **family** turntable: the four characters orbit; the tote is not the 3D object.
- Compliance rules and open items pending LC confirmation.