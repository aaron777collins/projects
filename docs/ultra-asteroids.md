# ultra-asteroids

## 🔗 Quick Links

- [View on GitHub](https://github.com/aaron777collins/ultra-asteroids)
- [GitHub Pages Site](http://www.aaroncollins.info/ultra-asteroids/)

## 📊 Project Details

- **Primary Language:** HTML
- **Languages Used:** HTML
- **License:** None
- **Created:** December 23, 2026
- **Last Updated:** December 23, 2026

## 📝 About

# Ultra Asteroids

A single-file HTML5 asteroid shooter with satisfying impact physics, a tractor beam, and hostile saucers. No dependencies — just open `index.html` in a browser, or play it on GitHub Pages.

## Play

https://aaron777collins.github.io/ultra-asteroids/

## Controls

| Key | Action |
| --- | --- |
| ← / → or A / D | Rotate |
| ↑ or W | Thrust |
| Space | Fire |
| E | Tractor beam (hold to grab, release to slingshot) |
| Q | Detonate nuke (if carrying one) |
| P | Pause |
| Esc | Pause — press again to quit to menu; on game over, straight to menu |
| M | Mute |
| R / Enter | Restart (game over) |
| C | Continue best wave (game over & menu) |
| Enter / Space | Start new game (menu) |

## Features

- **Menu & personal best** — the game opens on a title menu over a drifting field. Your personal best score and furthest wave are saved locally (localStorage, with a cookie fallback): **ENTER** starts a new game, **C** continues a fresh run straight at your best wave (score and lives reset, stage hazards scale). Dying no longer forces a wave-1 restart — the game-over screen offers **C** to continue your best stage too, or **Esc** for the menu. You can also bail out mid-run: **P** pauses, **Esc** again quits to the title screen with your score and best wave banked. (Progress that survives closing the tab needs a browser context that persists storage — a normal window on the hosted URL is the safe bet.)
- **Impact physics** — bullets push rocks, torque them into a spin, and flash them red. Rocks bounce off each other with mass-weighted momentum and spin exchange (no explosions).
- **Tractor beam** — saucers always drop a tractor power-up (3 charges). Grab a rock — or the saucer itself — and slingshot it as a weapon. Flung rocks smash other rocks and one-shot UFOs. **The held object doubles as a shield**: bullets stop on it from *both* sides — enemy fire from turrets, drones and saucers is absorbed before it can reach you, while your own shots and your squadron's slam into the held rock like any asteroid hit. Sustained fire from anywhere still shatters it, so the shield is temporary. The beam itself is limited too: five seconds of firing per burst (usage meter under the charge pips — dry-firing vents it until you release E), and shattering a held rock spends one of its charges.
- **Hostile saucers** — they shoot aimed bullets, capture *you* with a red tractor beam (1-second lock-on telegraph you can dodge — then thrust is halved while reeled in; break free!), and **inject power into asteroids**, growing them a size and armoring them (+hits, plating mass, steel rivets).
- **Enemy bases** — from wave 2, armored Mothership hulls drift across the field with tracking turrets, a drone hatch that spawns pursuit minions, and a **gravity surge** special that hauls you and the rocks toward the hull. Tear one down (+500, two power-ups) and your own **squadron** warps in: three wingmen that hold formation, auto-engage hostiles, and pick off loose rocks when nothing hostile is around. They fight on even after you die — but they don't respawn, and they're just as fragile as you are: rocks, drones, larvae, turrets, the monster, saucers and black holes all kill them, so protect them.
- **Space monster** — from wave 3, a purple horror slithers in with a long glowing tail: it **lays eggs onto rocks** (they grow, crack, and hatch into chasing larvae — pop the eggs before they hatch), and winds up to **bat rocks at you** with its tail (watch for the flash and the yellow eyes — dodge or destroy the incoming rock). Kill it (+750 — it always drops a nuke) and another stalks you later.
- **Hearts** — reinforced (saucer-armored) asteroids sometimes cough up a **heart power-up**: +1 life, up to 6. Hearts also drop from slain monsters.
- **Universal gravity** — literally everything has mass and pulls on everything else: rocks, saucers, bases, the monster, drones, larvae, even your wingmen. Ordinary gravity is tuned gentle (capped well below thrust, so escaping is always comfortable; rocks clump and slingshot rather than slam), but light shots feel it 24× harder, so bullets visibly curve. **Black holes are the exception** — supercharged wells that are inescapable up close.
- **Black holes** — appear from wave 2 (up to 3). They bend every trajectory and devour *everything* that crosses the horizon: rocks, bullets, power-ups, saucers, drones, larvae, your squadron, the monster — and your ship on contact, not even a shield saves you. Swirling accretion disk and all.
- **Tactical nuke** — every slain space monster drops a nuke (yellow trefoil; carry up to 3). **Q** detonates it where you stand: everything inside ~175 px is vaporized — rocks leave no chunks or drops, and drones, larvae, eggs, saucers, bases and the monster die too — while everything inside ~430 px is hurled outward, spun and cracked (armored rocks shatter). Your ship and your squadron are immune: it's your bomb. White-out flash, double shockwave rings, and a very deep *boom*.
- **All attacks work on everything** — enemy fire chews through asteroids like any other shot (push, spin, flash, shatter), and alien shots hit alien hardware: turret fire damages other bases, drones, the monster, eggs and larvae — friendly fire between hostiles is very much alive (with a brief muzzle grace so nothing insta-kills its own shooter). The only things your attacks can't hurt are your tractor hold (which shields you from both sides) and your own squadron.
- **Multi-hit asteroids** that split into faster chunks, gold bonus rocks (5x points, guaranteed drop), shockwaves, combos up to x5, and score popups.
- **Power-ups** — shield (rams rocks), triple shot, rapid fire, tractor beam, hearts (+1 life), nukes (see above).
- **All sounds synthesized** with the Web Audio API — zero assets, one file.

## Tech

Single self-contained `index.html`: canvas rendering, fixed-timestep-ish rAF loop, localStorage high score. No build step, no libraries. The working backlog (mobile touch controls, PeerJS co-op multiplayer) lives in [TODO.md](TODO.md).

