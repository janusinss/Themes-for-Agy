# Theme Examples — Dark (25)

Dark-mode half of the paired **50-theme** Antigravity port of [`anthropics/claude-plugins-official/plugins/theme-examples`](https://github.com/anthropics/claude-plugins-official/tree/73c8cf3ea7e296057b467990f2f5d61b4c922260/plugins/theme-examples) (commit `73c8cf3ea7e296057b467990f2f5d61b4c922260`). Splits cleanly into two paired plugins of **25 presets each** (`claude-theme-examples-light` + `claude-theme-examples-dark`) so both stay well under Antigravity's 32-preset-per-plugin limit while delivering 100% 1:1 Light/Dark parity.

- **17** original upstream Dark scenes (14 CSS-SVG + 3 CSS-animated `still.ts` adaptations)
- **6** upstream `still.ts` alternate-mode Dark presets (part of the 9 cross-plugin upstream `still.ts` alternates)
- **2** custom-created bespoke Dark alternate twins (part of the 12 cross-plugin custom-created alternate twins)

## All 25 Dark Presets

| # | Preset ID | Label | Source | Paired Light ID |
| ---: | --- | --- | --- | --- |
| 1 | `aurora` | Aurora | Upstream Dark | `aurora-day` |
| 2 | `blueprint` | Blueprint | Upstream Dark | `blueprint-day` |
| 3 | `braille-stars` | Braille Stars | Upstream Dark | `braille-stars-day` |
| 4 | `deep-water` | Deep Water | Upstream Dark | `deep-water-day` |
| 5 | `departure-board` | Departure Board | Upstream Dark | `departure-board-day` |
| 6 | `dither-dunes-night` | Dither Dunes | Upstream Dark | `dither-dunes` |
| 7 | `duck-pond-night` | Duck Pond | Upstream `still.ts` alternate | `duck-pond` |
| 8 | `ember` | Ember | Upstream Dark | `ember-day` |
| 9 | `falling-sand-night` | Falling Sand | Upstream `still.ts` alternate | `falling-sand` |
| 10 | `field-lines-night` | Field Lines | Upstream `still.ts` alternate | `field-lines` |
| 11 | `garden-beetles-night` | Garden Beetles | Upstream `still.ts` alternate | `garden-beetles` |
| 12 | `halftone-dusk` | Halftone Dusk | Upstream Dark | `halftone-dawn` |
| 13 | `honu-lagoon-night` | Honu Lagoon | Custom alternate twin | `honu-lagoon` |
| 14 | `koi-mosaic-night` | Koi Mosaic | Custom alternate twin | `koi-mosaic` |
| 15 | `koi-pond-night` | Koi Pond | Upstream `still.ts` Dark | `koi-pond` |
| 16 | `night-reef` | Night Reef | Upstream Dark | `night-reef-day` |
| 17 | `paper-garden-kraft` | Paper Garden | Upstream Dark | `paper-garden` |
| 18 | `plotter-tide-night` | Plotter Tide | Upstream Dark | `plotter-tide` |
| 19 | `ripple-tank-night` | Ripple Tank | Upstream `still.ts` alternate | `ripple-tank` |
| 20 | `sea-sparkle-night` | Sea Sparkle | Upstream `still.ts` Dark | `sea-sparkle` |
| 21 | `semicolony-night` | Semicolony | Upstream `still.ts` alternate | `semicolony` |
| 22 | `snow-pines` | Snow Pines | Upstream Dark | `snow-pines-day` |
| 23 | `star-chart-night` | Star Chart | Upstream `still.ts` Dark | `star-chart` |
| 24 | `teletext-clouds` | Block Clouds | Upstream Dark | `teletext-clouds-day` |
| 25 | `vector-range` | Vector Range | Upstream Dark | `vector-range-day` |

*Paired title note:* 24 presets share the exact same label across Light and Dark; `Halftone Dawn` ↔ `Halftone Dusk` is the single intentional upstream paired title.

## Paired Alternates Overview (50/50 Coverage)

- **9 upstream `still.ts` alternates (6 Dark here, 3 Light in sibling):** `duck-pond-night`, `falling-sand-night`, `field-lines-night`, `garden-beetles-night`, `ripple-tank-night`, and `semicolony-night` bring the Dark halves of upstream's light-default shader stills, upgraded with GPU-composited CSS `@keyframes` and resolved static Dark palettes (no unresolved `light-dark()`).
- **12 custom-created alternate twins (2 Dark here, 10 Light in sibling):** Hand-recolored Night editions (`honu-lagoon-night`, `koi-mosaic-night`) preserving 100% of upstream SVG geometry, `@keyframes`, and `@media (prefers-reduced-motion: reduce)` with zero filter inversions.
- Pointer interaction and Web Audio from upstream's interactive shaders remain unsupported inside Antigravity's secure `<img>` wallpaper mode.

## Adaptive Reading-Column Veil (`chatColumn`) & Tuning

- **Zero-filter feathered veil:** Every theme wires `wallpapers.chatColumn` to `assets/col-<id>.svg` (`preserveAspectRatio="none"`, `viewBox="0 0 100 100"`, `<= 1.5 KiB`). Each veil uses a pure horizontal linear gradient tinted from a 50/50 mix of that theme's `background` and `card` tokens, ramping smoothly (`0 -> 0`, `1.8% -> 0.40`, `3.6% -> 0.72`, `5.2% -> 0.82`, `50% -> 0.80..0.86`, mirrored) with zero `feGaussianBlur` or `backdrop-filter` overhead. It adapts automatically across `Narrow`, `Default`, `Wide`, and `Fill` Conversation Widths.
- **Tuning the veil:** Adjust the `stop-opacity` values in `assets/col-<id>.svg` to soften or deepen prose contrast behind chat messages, lower/raise `wallpapers.chat.opacity` in `themes/<id>.json` for wallpaper intensity, or remove `"chatColumn"` from a theme JSON for raw un-veiled wallpaper.
- **Format & accessibility:** Animated `.webp` wallpapers (`1280x800`, seamless loop) eliminate Blink SVGImage full-frame re-raster lag; note that OS `prefers-reduced-motion` does not pause raster WebP playback, and original animated SVG masters stay archived in `src-svgs-backup/`.

## Zero-Lag Animated WebP Performance

- **Pre-rendered seamless loops:** All 25 Home and Chat wallpapers ship as `1280x800` cosine-crossfaded animated `.webp` files (`libwebp_anim`, `10 fps`, infinite seamless loop, `<= 4 MiB` each), removing continuous CPU/GPU SVGImage re-rasterization and filter compositing lag.
- **Lightweight SVG reading veils:** Adaptive `chatColumn` veils stay tiny pure-gradient SVGs (`assets/col-<id>.svg`, `<= 1.5 KiB`) with zero `feGaussianBlur` or `backdrop-filter` passes.
- **Archived SVG masters:** Original GPU-optimized animated SVG sources (with `@media (prefers-reduced-motion: reduce)`) are preserved read-only in `src-svgs-backup/dark/`.

## Attribution & License

Original artwork and theme concepts from Anthropic (`anthropics/claude-plugins-official`, `plugins/theme-examples`), Apache License 2.0. See [LICENSE](LICENSE).
