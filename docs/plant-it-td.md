# plant-it-td

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/plant-it-td)
- [GitHub Pages Site](http://www.aaroncollins.info/plant-it-td/)

## 📊 Project Details

- **Primary Language:** HTML
- **Languages Used:** HTML, JavaScript, Python, CSS
- **License:** Other
- **Created:** December 15, 2026
- **Last Updated:** December 15, 2026

## 📝 About

# Plant It Tower Defense!

A plant-themed tower defense with an idle garden. Short matches earn **Seeds**; the garden turns Seeds into
plants that unlock towers and make **Water** forever. Courses are generated and infinite. No magic — plants
work by real biology.

## Layout

| Path | What it is |
|---|---|
| `plant-it-ts/` | **The game.** Modular JS + JSDoc types → esbuild → one offline HTML (`dist/plant-it-td.html`). Work happens here. |
| `plant-it-td/` | Reference prototype (tested rules). Read-only port source. |
| `assets/` | Sprites, strings, theme, particles, UI kits + mockups. |
| `audio/` | Procedural Web Audio SFX + music (`sfx.js`). |
| `design/` | `balance.json` — every game number. |
| `start-here.txt` / `START_HERE.md` | Onboarding for the next AI. |

## Build

```bash
cd plant-it-ts
npm install
npm run check   # typecheck + lint + tests + build
# play: open dist/plant-it-td.html, or npm run dev for watch mode
```

Deploy: push to `main` → GitHub Actions builds and publishes the game to GitHub Pages
(Settings → Pages → Source: **GitHub Actions**).

