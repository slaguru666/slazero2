# SLA Zero Two

**The sequel system for SLA Industries on Foundry VTT.**

SLA Zero Two (`slazero2`) carries forward every mechanic of Zero Engine v1.7.6 — dice pools, Stress dice, Push, Panic, conditions, the Ebb, the Bullet Tax, the full GM toolset — wrapped in a completely rebuilt presentation: custom 3D dice, redesigned character sheets, and cinematic chat cards.

It is a standalone system with its own id. It does not share worlds, actors, or settings with the original `zero-engine` system; both can be installed side by side.

## Install

Manifest URL:
```
https://raw.githubusercontent.com/slaguru666/slazero2/main/system.json
```

Foundry v13+ (verified on v14).

## Development

- Everything lives in `slazero2.mjs`; styles in `styles/slazero2.css`.
- Compendium sources are the JSON files in `packs/`; build the LevelDB packs with `node build-packs.mjs` (requires `npm install` once).
