# taj5130.github.io

Tyler's personal site, served by GitHub Pages from this repo's `main` branch. Static HTML, one
stylesheet (`assets/style.css`), no build step and no JavaScript. Keep it that way unless asked.

## Layout

- `index.html`: home. Hero, the app cards (`#apps`), how it works, support (`#support`).
- `apps/<slug>/index.html`: one page per app, a copy of `apps/life-wheel/` with its text swapped.
- `assets/apps/<slug>/`: the app's icon and screenshots, copied from the app repo's
  `docs/screenshots/` (1000 px tall versions, not the 1320 × 2868 App Store ones).
- Support and privacy pages are NOT here: they live in each app's repo under `docs/` and are served
  at `/<repo>/` (e.g. `/life-wheel/privacy.html`). Don't create a top-level folder named after an
  app repo, it would clash with that repo's Pages site.

## Adding an app

1. Copy its icon and screenshots into `assets/apps/<slug>/`.
2. Copy `apps/life-wheel/` to `apps/<slug>/` and rewrite the text, gallery and facts.
3. Add an `app-card` to `index.html` (before the "More on the way" card) and a footer link.
4. When it's live, replace the "Coming soon" button with the App Store link and Apple's badge.

## Previewing

`devports run taj5130-site -- sh -c 'exec python3 -m http.server "$PORT" --bind 127.0.0.1'`,
then `devports url taj5130-site`.

Palette: off-white #fbfaf7, ink #15140f, vermilion #d8401a (#ff6a41 in dark mode), night #120d0b.
Serif headings (New York / Georgia), system sans body. Light and dark mode both matter.
