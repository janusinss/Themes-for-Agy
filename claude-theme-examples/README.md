# Theme Examples (29 Scenes)

Unified Antigravity theme plugin converted from [`anthropics/claude-plugins-official/plugins/theme-examples`](https://github.com/anthropics/claude-plugins-official/tree/73c8cf3ea7e296057b467990f2f5d61b4c922260/plugins/theme-examples) (commit `73c8cf3ea7e296057b467990f2f5d61b4c922260`): **all 29 scenes animated** (**20 upstream CSS-SVG scenes** + **9 shader-scene SVGs with CSS `@keyframes` motion**; **12 Light + 17 Dark = 29 presets**, fitting cleanly under Antigravity's 32-preset-per-plugin limit).

## Animated CSS-SVG Scenes (20)

- **Light (6):** `honu-lagoon`, `koi-mosaic`, `halftone-dawn`, `plotter-tide` *(paired)*, `dither-dunes` *(paired)*, `paper-garden` *(paired)*
- **Dark (14):** `halftone-dusk`, `plotter-tide-night` *(paired: Plotter Tide)*, `dither-dunes-night` *(paired: Dither Dunes)*, `paper-garden-kraft` *(paired: Paper Garden)*, `night-reef`, `snow-pines`, `braille-stars`, `teletext-clouds` *(Block Clouds)*, `vector-range`, `departure-board`, `blueprint`, `deep-water`, `aurora`, `ember`

All animated SVGs preserve upstream CSS `@keyframes` and `@media (prefers-reduced-motion: reduce)` natively inside Antigravity's secure `<img>` rendering mode.

## Interactive-Scene Adaptations (9, CSS-Animated, Best Mode Each)

- **Light (6):** `duck-pond`, `falling-sand`, `field-lines`, `garden-beetles`, `ripple-tank`, `semicolony`
- **Dark (3):** `koi-pond-night` *(Koi Pond)*, `sea-sparkle-night` *(Sea Sparkle)*, `star-chart-night` *(Star Chart)*

Upstream's `still.ts` fallback SVGs are static because upstream renders motion via internal `claude-code/shader` WebGL passes (which Antigravity secure `<img>` wallpapers cannot execute). Each of these 9 SVGs has been upgraded with subtle, reduced-motion-safe CSS `@keyframes` matching its scene (bobbing ducks/ripples, falling sand grains, quivering compass needles, drifting pollen, gliding koi/fireflies, pulsing ripple rings, bioluminescent plankton, stepping ticks, and flaring stars). Pointer interaction and Web Audio remain unsupported in `<img>` mode.

## Reading-Column Veil & Performance

- **Adaptive Frosted Veil (`wallpapers.chatColumn`):** Each theme wires `assets/col-<id>.svg`, a pure static feathered horizontal gradient (`preserveAspectRatio="none"`, zero `feGaussianBlur`/`backdrop-filter` lag) that automatically hugs the reading column (`3rem` past text edges) across `Narrow`, `Default`, `Wide`, and `Fill` Conversation Widths and side-panel layouts.
- **Customizing the Veil:** Edit the `stop-opacity` values in `assets/col-<id>.svg` to soften or deepen the center frosted band, or remove the `"chatColumn"` entry from a theme's `themes/<id>.json` if you prefer raw un-veiled wallpaper behind prose.
- **Performance Optimizations:** Halftone and star-chart compositor layer fixes eliminate heavy per-frame geometry repaints and excess GPU opacity layers; animations stay on GPU-composited `transform`/`opacity` paths where equivalent, assets use lossless SVG minification, and every scene preserves `@media (prefers-reduced-motion: reduce)`.

## Attribution & License

Original artwork and theme concepts from Anthropic (`anthropics/claude-plugins-official`, `plugins/theme-examples`), Apache License 2.0. See [LICENSE](LICENSE).
