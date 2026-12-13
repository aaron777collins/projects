# sproutfields

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/sproutfields)
- [GitHub Pages Site](http://www.aaroncollins.info/sproutfields/)

## 📊 Project Details

- **Primary Language:** JavaScript
- **Languages Used:** JavaScript, CSS, HTML
- **License:** None
- **Created:** December 12, 2026
- **Last Updated:** December 12, 2026

## 📝 About

# 🌱 Sprout Fields

A peer-to-peer, browser-based farming game with planting, upgrades, progression, and multiplayer — **no game server**. Runs entirely client-side on [GitHub Pages](https://aaron777collins.github.io/sproutfields/).

## How to play

Open the page, pick a seed, click a plot to plant, wait for it to glow, click to harvest. Sell crops in the Barn, buy seeds/upgrades/land in the Shop, and level up to unlock fancier crops (🥕 → 🥔 → 🌽 → 🍅 → 🎃 → 🐉 → 🍍). Progress saves to your browser automatically.

### Upgrades
- 🚿 **Watering Can** — crops grow faster
- ✨ **Fertilizer** — chance of bonus crops per harvest
- 🧑‍🌾 **Farmhands** — auto-sell crops from your barn
- 🚜 **Land** — expand from 4 to 16 plots

### Farm crew (new tab)
- Hire up to 6 named NPC farmers (Gramps Tiller, Marge Sprouts, …).
- Assign each a role: 🌱 **Plant** (auto-sows your selected seed into empty plots — falls back to any seeds you own), 🌾 **Harvest** (picks ripe crops for you), or 💤 **Off**.
- Farmers earn XP per action and level up → they act faster (6s → 2.5s between tasks).

## Multiplayer (the ".io" part)

Multiplayer is **peer-to-peer over WebRTC** (via [PeerJS](https://peerjs.com/), which uses a free public signaling broker just to introduce peers — after that, gameplay data flows directly between browsers).

- **Host a room** → you get a 5-letter code. Friends type it in and join.
- In a room you get:
  - 👥 **Live roster** of farmers + levels
  - 💬 **Chat**
  - 🤝 **Trading** — offer coins, seeds, and crops; the other player accepts or declines
  - 🏡 **Town garden** — a shared 8-plot field anyone can plant in and harvest from (host-authoritative)

Notes & limits (honest ones):
- The **host is the authority** for the town garden; if the host leaves, the room ends.
- There is no server-side validation of individual wallets (it's P2P!) — trades are honor-system between peers, the town garden is host-validated.
- Works best with 2–6 players in one room.

## Running locally

Any static file server works:

```sh
python3 -m http.server 8080
# → http://localhost:8080
```

(Opening `index.html` directly from disk also works in most browsers, since there are no modules or fetches — but a local server is safer.)

## Architecture

| File | Purpose |
|---|---|
| `index.html` | UI shell |
| `css/style.css` | Styling |
| `js/data.js` | Crop/upgrade/level-curve data |
| `js/game.js` | Core sim: state, plots, economy, progression, save (localStorage), UI rendering |
| `js/net.js` | P2P layer: PeerJS host/join, roster, chat, trading, shared town garden |

- Growth is **timestamp-based**, so crops keep growing while the tab is closed (offline progress for free).
- No build step, no dependencies beyond the PeerJS CDN script.

## License

MIT — plant your own fork.

