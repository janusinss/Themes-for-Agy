# Theme Examples — Light (25)

Light-mode half of the paired **50-theme** Antigravity port of [`anthropics/claude-plugins-official/plugins/theme-examples`](https://github.com/anthropics/claude-plugins-official/tree/73c8cf3ea7e296057b467990f2f5d61b4c922260/plugins/theme-examples) (commit `73c8cf3ea7e296057b467990f2f5d61b4c922260`). Splits cleanly into two paired plugins of **25 presets each** (`claude-theme-examples-light` + `claude-theme-examples-dark`) so both stay well under Antigravity's 32-preset-per-plugin limit while delivering 100% 1:1 Light/Dark parity.

- **12** original upstream Light scenes (6 CSS-SVG + 6 CSS-animated `still.ts` adaptations)
- **3** upstream `still.ts` alternate-mode Light presets (part of the 9 cross-plugin upstream `still.ts` alternates)
- **10** custom-created bespoke Light alternate twins (part of the 12 cross-plugin custom-created alternate twins)

## All 25 Light Presets

| # | Preset ID | Label | Source | Paired Dark ID |
| ---: | --- | --- | --- | --- |
| 1 | `aurora-day` | Aurora | Custom alternate twin | `aurora` |
| 2 | `blueprint-day` | Blueprint | Custom alternate twin | `blueprint` |
| 3 | `braille-stars-day` | Braille Stars | Custom alternate twin | `braille-stars` |
| 4 | `deep-water-day` | Deep Water | Custom alternate twin | `deep-water` |
| 5 | `departure-board-day` | Departure Board | Custom alternate twin | `departure-board` |
| 6 | `dither-dunes` | Dither Dunes | Upstream Light | `dither-dunes-night` |
| 7 | `duck-pond` | Duck Pond | Upstream `still.ts` Light | `duck-pond-night` |
| 8 | `ember-day` | Ember | Custom alternate twin | `ember` |
| 9 | `falling-sand` | Falling Sand | Upstream `still.ts` Light | `falling-sand-night` |
| 10 | `field-lines` | Field Lines | Upstream `still.ts` Light | `field-lines-night` |
| 11 | `garden-beetles` | Garden Beetles | Upstream `still.ts` Light | `garden-beetles-night` |
| 12 | `halftone-dawn` | Halftone Dawn | Upstream Light | `halftone-dusk` |
| 13 | `honu-lagoon` | Honu Lagoon | Upstream Light | `honu-lagoon-night` |
| 14 | `koi-mosaic` | Koi Mosaic | Upstream Light | `koi-mosaic-night` |
| 15 | `koi-pond` | Koi Pond | Upstream `still.ts` alternate | `koi-pond-night` |
| 16 | `night-reef-day` | Night Reef | Custom alternate twin | `night-reef` |
| 17 | `paper-garden` | Paper Garden | Upstream Light | `paper-garden-kraft` |
| 18 | `plotter-tide` | Plotter Tide | Upstream Light | `plotter-tide-night` |
| 19 | `ripple-tank` | Ripple Tank | Upstream `still.ts` Light | `ripple-tank-night` |
| 20 | `sea-sparkle` | Sea Sparkle | Upstream `still.ts` alternate | `sea-sparkle-night` |
| 21 | `semicolony` | Semicolony | Upstream `still.ts` Light | `semicolony-night` |
| 22 | `snow-pines-day` | Snow Pines | Custom alternate twin | `snow-pines` |
| 23 | `star-chart` | Star Chart | Upstream `still.ts` alternate | `star-chart-night` |
| 24 | `teletext-clouds-day` | Block Clouds | Custom alternate twin | `teletext-clouds` |
| 25 | `vector-range-day` | Vector Range | Custom alternate twin | `vector-range` |

*Paired title note:* 24 presets share the exact same label across Light and Dark; `Halftone Dawn` ↔ `Halftone Dusk` is the single intentional upstream paired title.

## Paired Alternates Overview (50/50 Coverage)

- **9 upstream `still.ts` alternates (3 Light here, 6 Dark in sibling):** `koi-pond`, `sea-sparkle`, and `star-chart` bring the Light halves of upstream's dark-default shader stills, upgraded with GPU-composited CSS `@keyframes` (with `star-chart` grouped into 4 compositor `opacity` layers) and resolved static Light palettes (no unresolved `light-dark()`).
- **12 custom-created alternate twins (10 Light here, 2 Dark in sibling):** Hand-recolored Daylight editions (`night-reef-day`, `snow-pines-day`, `braille-stars-day`, `teletext-clouds-day`, `vector-range-day`, `departure-board-day`, `blueprint-day`, `deep-water-day`, `aurora-day`, `ember-day`) preserving 100% of upstream SVG geometry, `@keyframes`, and `@media (prefers-reduced-motion: reduce)` with zero filter inversions.
- Pointer interaction and Web Audio from upstream's interactive shaders remain unsupported inside Antigravity's secure `<img>` wallpaper mode.

## Adaptive Reading-Column Veil (`chatColumn`) & Tuning

- **Zero-filter feathered veil:** Every theme wires `wallpapers.chatColumn` to `assets/col-<id>.svg` (`preserveAspectRatio="none"`, `viewBox="0 0 100 100"`, `<= 1.5 KiB`). Each veil uses a pure horizontal linear gradient tinted from a 50/50 mix of that theme's `background` and `card` tokens, ramping smoothly (`0 -> 0`, `1.8% -> 0.40`, `3.6% -> 0.72`, `5.2% -> 0.82`, `50% -> 0.80..0.86`, mirrored) with zero `feGaussianBlur` or `backdrop-filter` overhead. It adapts automatically across `Narrow`, `Default`, `Wide`, and `Fill` Conversation Widths.
- **Tuning the veil:** Adjust the `stop-opacity` values in `assets/col-<id>.svg` to soften or deepen prose contrast behind chat messages, lower/raise `wallpapers.chat.opacity` in `themes/<id>.json` for wallpaper intensity, or remove `"chatColumn"` from a theme JSON for raw un-veiled wallpaper.
- **Format & accessibility:** Animated `.webp` wallpapers (`1280x800`, seamless loop) eliminate Blink SVGImage full-frame re-raster lag; note that OS `prefers-reduced-motion` does not pause raster WebP playback, and original animated SVG masters stay archived in `src-svgs-backup/`.

## Zero-Lag Animated WebP Performance

- **Pre-rendered seamless loops:** All 25 Home and Chat wallpapers ship as `1280x800` cosine-crossfaded animated `.webp` files (`libwebp_anim`, `10 fps`, infinite seamless loop, `<= 4 MiB` each), removing continuous CPU/GPU SVGImage re-rasterization and filter compositing lag.
- **Lightweight SVG reading veils:** Adaptive `chatColumn` veils stay tiny pure-gradient SVGs (`assets/col-<id>.svg`, `<= 1.5 KiB`) with zero `feGaussianBlur` or `backdrop-filter` passes.
- **Archived SVG masters:** Original GPU-optimized animated SVG sources (with `@media (prefers-reduced-motion: reduce)`) are preserved read-only in `src-svgs-backup/light/`.

## Attribution & License

Original artwork and theme concepts from Anthropic (`anthropics/claude-plugins-official`, `plugins/theme-examples`), Apache License 2.0. See [LICENSE](LICENSE).
