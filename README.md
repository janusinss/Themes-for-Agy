# Themes for Agy

Custom animated UI theme plugins for **Google Antigravity**, ready to drop into `~/.gemini/config/plugins/`.

Currently included: **[`claude-theme-examples/`](claude-theme-examples/) (`v1.2.0`)** — **29 animated SVG presets** (**12 Light + 17 Dark**) ported from [`anthropics/claude-plugins-official/plugins/theme-examples`](https://github.com/anthropics/claude-plugins-official/tree/73c8cf3ea7e296057b467990f2f5d61b4c922260/plugins/theme-examples) (commit `73c8cf3ea7e296057b467990f2f5d61b4c922260`), complete with:

- **29/29 live animated scenes** (20 upstream CSS-SVG animations + 9 shader-scene SVGs upgraded with subtle reduced-motion-safe CSS `@keyframes`).
- **Adaptive frosted reading-column veil (`wallpapers.chatColumn`)** that automatically hugs `3rem` past the text edges across **Narrow**, **Default**, **Wide**, and **Fill** Conversation Widths — zero blur-filter lag.
- **GPU-composited performance optimizations** (`halftone-*` `stroke-width` repaint fix `-39.1%`, `star-chart-night` `109` → `4` opacity layers, `-120,171 B` lossless SVG reduction).
- **WCAG AA+ contrast** across body, primary controls, links, code, status, and all 18 Prism syntax tokens.
- **Full `prefers-reduced-motion: reduce` support** (`0 px` motion when reduced motion is enabled).

![Theme Examples icon](previews/logo-check.png)

## Previews

### Adaptive Frosted Reading Column (Narrow / Default / Wide / Fill)
![4-Width Conversation Column Proof](previews/widths-proof.png)

### Six Featured Scenes (Wide Width)
![Frosted Reading-Column Veil Showcase](previews/veil-showcase.png)

### Adapted Shader-Scene Animations (9 Scenes)
![9 Animated Scene Adaptations](previews/animated-9-check.png)

---

## Install on Your Device

### Windows (PowerShell)

```powershell
git clone https://github.com/janusinss/Themes-for-Agy.git "$env:TEMP\Themes-for-Agy"
$dest = "$env:USERPROFILE\.gemini\config\plugins\claude-theme-examples"
if (Test-Path $dest) { Remove-Item -Recurse -Force $dest }
Copy-Item -Recurse "$env:TEMP\Themes-for-Agy\claude-theme-examples" $dest
Remove-Item -Recurse -Force "$env:TEMP\Themes-for-Agy"
```

### macOS / Linux (Bash)

```bash
git clone https://github.com/janusinss/Themes-for-Agy.git /tmp/Themes-for-Agy
rm -rf ~/.gemini/config/plugins/claude-theme-examples
mkdir -p ~/.gemini/config/plugins
cp -R /tmp/Themes-for-Agy/claude-theme-examples ~/.gemini/config/plugins/claude-theme-examples
rm -rf /tmp/Themes-for-Agy
```

### Manual Install

1. Download or clone this repository.
2. Copy the **`claude-theme-examples`** folder (the folder containing `plugin.json`, `themes/`, and `assets/` — not the repo root) into:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\claude-theme-examples`
   - **macOS / Linux:** `~/.gemini/config/plugins/claude-theme-examples`

---

## Apply & Switch Themes

1. Open Antigravity → **Customizations** (or **Plugins**) → **Theme Examples (29 Scenes)**. *(If the newly copied folder does not show yet, refresh or restart Antigravity.)*
2. Click **Apply** on any theme card under **Themes**, then open **New chat** (Home) or any conversation to preview its animated wallpapers.
3. Switch presets or revert to `Default` anytime under **Settings → Appearance → Preset**.
4. Tip: tune Conversation Width anytime under **Settings → Appearance → Conversation width** (`Narrow`, `Default`, `Wide`, or `Fill`) — the frosted reading-column veil automatically adjusts.

## Update

Re-run the **Install** snippet for your OS (it cleanly replaces the plugin folder with the latest version), then re-apply your active preset if the app cached an earlier SVG.

## Uninstall

- **Windows (PowerShell):** `Remove-Item -Recurse -Force "$env:USERPROFILE\.gemini\config\plugins\claude-theme-examples"`
- **macOS / Linux:** `rm -rf ~/.gemini/config/plugins/claude-theme-examples`
- Revert to `Default` under **Settings → Appearance → Preset** if needed.

---

## Customize the Frosted Reading Column

Each theme includes a pure static horizontal gradient veil at `claude-theme-examples/assets/col-<id>.svg` (`preserveAspectRatio="none"`, `827 B`, zero `<filter>` or `backdrop-filter`).

- **Stronger/softer veil:** edit the `stop-opacity` values (default peak `0.78–0.86`) inside `assets/col-<id>.svg`.
- **Disable the veil on one theme:** remove the `"chatColumn"` entry inside `themes/<id>.json`.

## Included Presets (29)

- **Light (12):** `honu-lagoon`, `koi-mosaic`, `halftone-dawn`, `plotter-tide` *(paired)*, `dither-dunes` *(paired)*, `paper-garden` *(paired)*, `duck-pond`, `falling-sand`, `field-lines`, `garden-beetles`, `ripple-tank`, `semicolony`
- **Dark (17):** `halftone-dusk`, `plotter-tide-night` *(paired)*, `dither-dunes-night` *(paired)*, `paper-garden-kraft` *(paired)*, `night-reef`, `snow-pines`, `braille-stars`, `teletext-clouds` *(Block Clouds)*, `vector-range`, `departure-board`, `blueprint`, `deep-water`, `aurora`, `ember`, `koi-pond-night`, `sea-sparkle-night`, `star-chart-night`

*(Note: Antigravity limits each theme plugin to 32 presets, so the 9 interactive-scene adaptations include their best single mode each for 100% unique-scene coverage in one plugin. Pointer-reactive WebGL shaders and Web Audio remain unsupported in secure `<img>` wallpaper mode.)*

## Attribution & License

Original artwork and theme concepts from Anthropic (`anthropics/claude-plugins-official`, `plugins/theme-examples`), licensed under the **Apache License 2.0**. See [LICENSE](LICENSE).
