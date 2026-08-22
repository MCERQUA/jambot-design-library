# canvas-icons — the curated desktop icon set (master)

Seeded into every new tenant's `openvoiceui/icons/generated/` by `jambot-create-user.sh`.
Served to the browser as `/api/icons/generated/<file>`; canvas pages point at these via
`<meta name="page-icon" content="/api/icons/generated/curated-X.svg">`.

## Why this directory exists (2026-08-08)

It did not. The set lived ONLY inside tenant directories, propagated by hand, so
`jambot-create-user.sh` had nothing to seed from — it created `openvoiceui/icons` and stopped.
27 of 28 tenants had the icons because someone rolled them out manually once; **gcu**, provisioned
2026-08-07, had an empty `icons/` and no `icons/generated/` at all, so every
`/api/icons/generated/curated-*.svg` returned 404 and its desktop showed generic fallbacks.
Mike: "all the icons are not using the system icons other then CRM and seo platform."

Establishing a master makes the rollout reproducible instead of remembered.

## Notes

* Copied from test-dev's set (38 files). **Re-verified 2026-08-08 by `cmp` per file, not by
  listing count: every tenant has all 38, byte-identical to this master — zero missing, zero
  differing.** An earlier note here said josh had an older 32-file subset and needed a backfill;
  that was wrong (it came from comparing listings, not bytes). Nothing to backfill.

## Seeding the files is only HALF the fix (2026-08-08)

A tenant can hold all 38 icons and still show generic document glyphs, because nothing points
its pages at them. The icon a desktop renders comes from the page's manifest `icon` field:

    "chart-builder": { "icon": "/api/icons/generated/curated-chart-builder.svg" }

With `icon: null` the page falls through `desktop.html`'s resolver (LOCKED_ICONS → file-extension
→ pidMap → name patterns → category) and lands on `ICONS[type] || ICONS.document` — **the generic
document, silently**. That is what gcu looked like: all 38 files present and serving HTTP 200,
16 of 28 pages unwired. Mike: "GCU doesnt have the proper new system icons."

Wire a tenant with:

    python3 /home/mike/MIKE-AI/scripts/canvas-wire-curated-icons.py --tenant <t> [--apply]
    python3 /home/mike/MIKE-AI/scripts/canvas-wire-curated-icons.py --all [--apply]

It only fills EMPTY icon fields, only assigns an SVG verified present on that tenant's disk, and
backs up the manifest before writing. Fleet state after the first run: gcu 13 set, test-dev 3,
ttt 2, josh 1, src 1, openvoiceui-admin 1. The ~566 still-unmatched pages are client-specific
(brand reports, articles) with no curated equivalent — those legitimately use the resolver.
* `desktop.html`'s inline `ICONS` map ALSO defines many of these as inline SVG under bare keys
  (`brand-report`, `voice-studio`, …). That path needs no per-tenant files and is the more robust
  option long-term; migrating manifest icon values from the URL form to bare keys would retire
  this directory. Not done yet — it touches 28 manifests and the map is missing some keys
  (e.g. `agent`, used by 40 pages).
