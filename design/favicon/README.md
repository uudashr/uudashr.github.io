# Favicon candidates — "NA" and "u"

**Chosen: `u-4-u-dot` ("u." with ember dot) — adopted into `static/` on 2026-12-23; refined borderless with a larger mark.**

Replacement options for the inherited Hugo mascot in `static/`.
Designed on a 64-unit grid, each covers 16px first, 4 alternatives for **NA**, 5 for **u**.

## Palette

| Role | Light | Dark |
|---|---|---|
| Ink tile (bg) | `#2e2e33` | inverts to paper |
| Paper (glyph) | `#f7f6f3` | inverts to ink |
| Ember accent | `#c2410c` | same |
| Page / tab bar (preview only) | `#ffffff` | `#1e1f22` |
| Chrome (preview only) | `#dee1e6` | `#202124` |

Ink matches the existing `<meta name=theme-color content="#2e2e33">`.
Typography: Avenir Next Heavy, outlined to paths (no font dependency in any SVG).

## Candidates

### NA family — `archive/previews/na-options.png`

| id | name | idea |
|---|---|---|
| `na-1-ink-tile` | Ink tile | Solid ink rounded square, paper "NA". Inverts in dark mode. Safest, matches Sivers/Tunney pattern. |
| `na-2-ink-circle` | Ink circle | Same, circle container. Softer, more "stamp". |
| `na-3-outline` | Outline tile | Paper tile, ink border + ink "NA"; dark flips to ink tile with paper ring. Lighter, editorial feel. |
| `na-4-ember` | Ember tile | Burnt-orange tile, paper "NA". Same in both themes. Most distinctive / energetic. |

### u family — `archive/previews/u-options.png`

| id | name | idea |
|---|---|---|
| `u-1-ink-tile` | Ink tile | Ink tile, paper "u". Inverts in dark mode. |
| `u-2-ink-circle` | Ink circle | Ink circle, paper "u". Inverts in dark mode. |
| `u-3-ember` | Ember tile | Ember tile, paper "u". Same in both themes. |
| `u-4-u-dot` | u. (period) | **Chosen / adopted.** Borderless tile, bigger mark (u h=34) + ember dot; light = paper tile + ink "u" (`#c2410c` dot), dark flips to ink tile + paper "u" (brighter `#e2540f` dot for 3.5:1 contrast). |
| `u-5-uu` | uu monogram | Ink tile, paper "uu" (from uudashr). Inverts in dark mode. |

## Files

- `app-icon.svg` — source for the maskable app icons (h=29 safe-circle variant).
- `archive/candidates/svg/<id>.svg` — adaptive SVG candidates (embedded `prefers-color-scheme: dark`; Chrome, Firefox, Safari 26).
- `archive/previews/na-options.png`, `archive/previews/u-options.png` — per-option sheet: 200px light + dark, 16px zoomed 5× on chrome colors, real-size 16px strip.
- `archive/previews/all-light.png`, `archive/previews/adopted-final.png` — overview / final rendering.

Candidate PNG exports were pruned on 2026-12-27 (SVG candidates + preview sheets retained).

## Adopted assets (static/)

- `favicon.svg` — adaptive, borderless tile with large "u" (34/64) + ember dot (r=4.6): light = paper tile + ink glyph + `#c2410c` dot, dark = ink tile + paper glyph + `#e2540f` dot
- `favicon.ico` — 16/32/48 from the light variant
- `favicon-16x16.png`, `favicon-32x32.png` — light variant (borderless, large mark)
- `apple-touch-icon.png` (180), `android-chrome-192x192.png`, `android-chrome-512x512.png` — opaque, full-bleed paper tile with ink "u" and ember dot, glyph scaled to h=29 so every corner stays inside the 80% maskable safe circle (widest corner ~25.35 < 25.6). Source: `app-icon.svg`.
- `safari-pinned-tab.svg` — monochrome mask icon (fixes previous 404)
- Head link added in `layouts/partials/extend_head.html`; schema image/logo points to `android-chrome-512x512.png`; manifest icons marked `any maskable`.

## Adopting a pick (reference steps)

1. Copy the winner to `static/favicon.svg`, regenerate `favicon.ico` (16+32+48), `favicon-16x16.png`,
   `favicon-32x32.png`, `apple-touch-icon.png` (180), `android-chrome-192x192.png`, `android-chrome-512x512.png`
   from the chosen dark/light rendering.
2. Add `safari-pinned-tab.svg` (currently linked by PaperMod but missing from `static/` → 404) or drop the link.
3. `<link rel="icon" href="/favicon.ico" sizes="any">` + `<link rel="icon" href="/favicon.svg" type="image/svg+xml">`
   + PNG fallbacks; bump cache-busting query if testing live.
4. Update `static/site.webmanifest` icons and `layouts/partials/templates/schema_json.html` image to a 512px PNG.
