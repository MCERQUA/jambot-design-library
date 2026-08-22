# JamBot Design Library

A single collection of every design template, style preset, component and asset
on the JamBot VPS. Started 2026-08-22.

## This is a COLLECTION, not a source of truth

Nothing here is served to anything. Every live system still reads its own
original location — this repo is a copy we grow, curate and reuse from.

| What | Lives here | Still served live from |
|---|---|---|
| Brand design systems | `brand-design-systems/` | `/mnt/system/base/awesome-design-md/mirror/` → design-md API `:6361` |
| Canvas style presets | `canvas-styles/presets/` | `/mnt/system/base/OpenVoiceUI/default-styles/` |
| Website builder templates | `website-builder/` | `/mnt/system/base/skills/website-builder/templates/` |
| Canvas page templates | `canvas-pages/` | `/mnt/system/base/templates/` |

Refresh the copy any time: `bash /home/mike/MIKE-AI/scripts/build-design-library.sh --apply`

## Contents

### `brand-design-systems/` — 71 brand design systems
Real companies' design languages as `DESIGN.md` specs an agent can build against.
Two halves, deliberately kept separate because they differ:

- `source/` — the upstream repo's own files (`DESIGN.md` + `README.md`)
- `with-previews/` — adds `preview.htm` / `preview-dark.htm` rendered pages
- `templates.json` — the gallery index (slug, display name, category, description)

Categories: ai-llm · automotive · backend · design-tools · dev-tools · fintech ·
media · productivity · retail

Upstream: `github.com/VoltAgent/awesome-design-md`, previews from `getdesign.md`.

### `canvas-styles/presets/` — 21 canvas style presets
The OpenVoiceUI per-tenant design systems: admiralty, aerogel, arcade, atelier,
atlas, aurora, carbon, cipher, fjord, foundry, helios, ledger, meridian, noir,
obsidian, stadium, terra, velocity, verdant, voltage, zenith.
Ships with `SPEC.md`, `AUTHORING-PLAYBOOK.md` and `build.py` — read those before
authoring a new one.

### `website-builder/` — 51 files
`sections/` `pages/` `animations/` `project/` `config/` — React/TSX section and
page components, Framer Motion animation primitives, project scaffold, and
`design-tokens.css`.

### `canvas-pages/` — canvas page templates + 38 icons
Canvas page templates and the canvas icon set.

## Not included

Per-tenant **client-derived** styles (real client brands) are deliberately left
out — see `scripts/build-design-library.sh`, gated behind `CLIENT_DERIVED=1`.
They may only be added if this repo is PRIVATE.

## Provenance

Brand design systems mirror the public `github.com/VoltAgent/awesome-design-md`
(previews rendered by `getdesign.md`) — their licence and trademarks belong to
their respective owners. The canvas style presets, website-builder components and
canvas page templates are ours.
