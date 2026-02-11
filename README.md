# Chronicler for Obsidian

Browse and navigate [Chronicler](https://github.com/shihwesley/Chronicler) `.tech.md` files directly in Obsidian.

## Features

- **Auto-discovery** — finds `.chronicler/` folders across your vault (multi-project or single-project)
- **`agent://` links** — click `agent://auth-service` in any note to jump to its tech doc
- **Dependency explorer** — sidebar panel showing depends-on / depended-by relationships
- **Health dashboard** — staleness, missing fields, AI draft status, and layer grouping
- **`_map.md` generation** — thin wikilink files for Obsidian's graph view (no content duplication)
- **Browse by layer** — fuzzy-search components filtered by architecture layer

## Install via BRAT

1. Install [BRAT](https://github.com/TfTHacker/obsidian42-brat) from Community Plugins
2. In BRAT settings, click "Add Beta Plugin"
3. Enter: `shihwesley/obsidian-chronicler`
4. Enable the plugin in Settings > Community Plugins

## Manual Install

1. Download `main.js`, `manifest.json`, and `styles.css` from the [latest release](https://github.com/shihwesley/obsidian-chronicler/releases/latest)
2. Create `.obsidian/plugins/chronicler-obsidian/` in your vault
3. Copy the three files there
4. Enable "Chronicler" in Settings > Community Plugins

## Setup

The plugin auto-discovers `.chronicler/` folders in your vault. If your vault root contains multiple projects (e.g., `Source/ProjectA/.chronicler/`, `Source/ProjectB/.chronicler/`), they're all found automatically.

For dot-prefixed `.chronicler/` folders to appear in Obsidian's sidebar, enable **Settings > Files & Links > Detect all file extensions**.

## Commands

| Command | What it does |
|---------|-------------|
| Chronicler: Sync Now | Generate `_map.md` files for all discovered projects |
| Chronicler: Create .tech.md | Create a new tech doc (with project picker if multi-project) |
| Chronicler: Show Dependencies | Open dependency explorer sidebar |
| Chronicler: Check Health | Open health dashboard |
| Chronicler: Browse by Layer | Fuzzy-search components by architecture layer |

## Requirements

- Obsidian 1.0.0+
- `chronicler` CLI installed and on PATH (for sync/map generation)
