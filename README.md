# KV.ARCHIVE — Unified Multi-Brand KV & Design Guideline Console

Official unified KV & Design Guideline console for **hince** (45 dossiers), **BBIA** (60 dossiers), and **LIPHIP** (16 dossiers) — built on **actsone.production v1.0** with **Astro 7 + Svelte 5 + TypeScript** for both Art Directors and Zero-JS AI Agents.

- **Production Hub:** https://actsonevnteam.github.io/marketingactsonevn-dot.github.io/
- **Live Portal (GitHub Pages):** https://actsonevnteam.github.io/KV-Guideline-Hub/
- **hince Portal:** https://actsonevnteam.github.io/KV-Guideline-Hub/hince/
- **BBIA Portal:** https://actsonevnteam.github.io/KV-Guideline-Hub/bbia/
- **LIPHIP Portal:** https://actsonevnteam.github.io/KV-Guideline-Hub/liphip/

## AI Agent Entrypoints (Strict Per-Brand Isolation)
| Endpoint | Purpose |
|---|---|
| [`/brands.json`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands.json) | Root multi-brand discovery registry |
| [`/llms.txt`](https://actsonevnteam.github.io/KV-Guideline-Hub/llms.txt) | Root `llmstxt.org` index |
| [`/brands/hince/llms.txt`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands/hince/llms.txt) · [`agents.json`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands/hince/agents.json) | Isolated **hince** machine index & shade/alias lookup |
| [`/brands/bbia/llms.txt`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands/bbia/llms.txt) · [`agents.json`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands/bbia/agents.json) | Isolated **BBIA** machine index & shade/alias lookup |
| [`/brands/liphip/llms.txt`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands/liphip/llms.txt) · [`agents.json`](https://actsonevnteam.github.io/KV-Guideline-Hub/brands/liphip/agents.json) | Isolated **LIPHIP** machine index & shade/alias lookup |

## Offline AI Design Kits (GitHub Releases)
- [`hince-KV-Guideline-Kit-v4.zip`](https://github.com/actsonevnteam/KV-Guideline-Hub/releases/download/v4-20261202/hince-KV-Guideline-Kit-v4.zip)
- [`BBIA-KV-Guideline-Kit-v4.zip`](https://github.com/actsonevnteam/KV-Guideline-Hub/releases/download/v4-20261202/BBIA-KV-Guideline-Kit-v4.zip)
- [`LIPHIP-KV-Guideline-Kit-v4.zip`](https://github.com/actsonevnteam/KV-Guideline-Hub/releases/download/v4-20261202/LIPHIP-KV-Guideline-Kit-v4.zip)

## Key Features
- **actsone.production v1.0 Federated Shell**: unified `56px` topbar (`~/ | kv | handbook | studio | sop | 3d`), `28px` hardware status rail, `268px` sidebar with **69 verified transparent mini-nukki product thumbnails** (`public/icons/{hince,bbia,liphip}/`), and cross-app `localStorage` sync (`actsone_studio_theme`, `actsone_studio_lang`).
- **Zero-JS Static SSR (131 pages)** with embedded JSON-LD & `<script id="unit-data-json">` per dossier.
- **Trilingual UI & Dossiers (`VI / EN / 한국어`)** with canonical `VI` AI endpoints and Hangul-aware search (`find.ts == find.py`, 68/68 regression).
- **8 px Design Grids**, **Universal 1-Size TikTok & Instagram Cover (`1080×1920`)** with 4 official IG archetypes per brand + live SVG Safe-Zone overlay, and **Visual-First SNS Giveaway Templates** (`3:4` & `9:16`).
- **Creative Studio Console**: Daylight Paper ↔ Midnight Darkroom (`T`), Slide-up Studio Console Drawer (`` ` ``), Command Palette (`⌘K`).

## Local Development
```bash
npm install
npm run sync         # Sync brand kits into public/brands/
npm run check        # Astro + TypeScript check
npm run build        # Build static site for root /
npm run build:pages  # Build static site for /KV-Guideline-Hub/
npm run verify       # Run 131-route Headless Chrome & parity suite
```
