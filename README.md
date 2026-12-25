# Themes for Agy

**50 animated themes** for Google Antigravity — **every single scene in both Light & Dark mode** (`25 Light + 25 Dark`, packaged as two paired plugins because Antigravity caps each plugin at 32 presets). Every theme includes a soft frosted reading column that automatically adapts to **Narrow**, **Default**, **Wide**, and **Fill** conversation widths.

![6 featured themes with frosted reading column](previews/veil-showcase.png)

## Install Both (10 seconds)

### Windows (PowerShell)

```powershell
git clone https://github.com/janusinss/Themes-for-Agy.git "$env:TEMP\Themes-for-Agy"; $p = "$env:USERPROFILE\.gemini\config\plugins"; New-Item -ItemType Directory -Force $p | Out-Null; @('claude-theme-examples','claude-theme-examples-light','claude-theme-examples-dark') | ForEach-Object { Remove-Item -Recurse -Force "$p\$_" -ErrorAction SilentlyContinue }; Copy-Item -Recurse "$env:TEMP\Themes-for-Agy\claude-theme-examples-light" "$p\claude-theme-examples-light"; Copy-Item -Recurse "$env:TEMP\Themes-for-Agy\claude-theme-examples-dark" "$p\claude-theme-examples-dark"; Remove-Item -Recurse -Force "$env:TEMP\Themes-for-Agy"
```

### macOS / Linux (Terminal)

```bash
git clone https://github.com/janusinss/Themes-for-Agy.git /tmp/Themes-for-Agy && mkdir -p ~/.gemini/config/plugins && rm -rf ~/.gemini/config/plugins/claude-theme-examples ~/.gemini/config/plugins/claude-theme-examples-light ~/.gemini/config/plugins/claude-theme-examples-dark && cp -R /tmp/Themes-for-Agy/claude-theme-examples-light /tmp/Themes-for-Agy/claude-theme-examples-dark ~/.gemini/config/plugins/ && rm -rf /tmp/Themes-for-Agy
```

### No Git? (Manual)

1. Click **Code → Download ZIP** and unzip it.
2. Copy **`claude-theme-examples-light`** and **`claude-theme-examples-dark`** (either or both!) into:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\`
   - **macOS / Linux:** `~/.gemini/config/plugins/`

## Turn It On

1. Open Antigravity → **Customizations → Plugins** → **Theme Examples — Light (25)** or **Theme Examples — Dark (25)** *(restart Antigravity if newly copied folders don't show yet)*.
2. Click **Apply** on any theme card.
3. Switch themes or return to `Default` anytime in **Settings → Appearance → Preset**.

![Frosted column across Narrow, Default, Wide, and Fill widths](previews/widths-proof.png)

## All 25 Light ↔ Dark Pairs

![Pairs 1 to 13](previews/pairs-1.png)
![Pairs 14 to 25](previews/pairs-2.png)

## Update or Remove

- **Update:** run the Install command above again (it also cleans up any older single `claude-theme-examples` folder).
- **Remove:** delete `claude-theme-examples-light` and `claude-theme-examples-dark` from `~/.gemini/config/plugins/` (or `%USERPROFILE%\.gemini\config\plugins\`).

<details>
<summary><b>Customize the frosted column & source details</b></summary>

- **Stronger/softer middle blur:** edit `stop-opacity` in `assets/col-<theme-id>.svg` inside either plugin folder (or remove `"chatColumn"` from `themes/<theme-id>.json`).
- **Sources:** 4 upstream animated pairs (`halftone-dawn/dusk`, `plotter-tide`, `dither-dunes`, `paper-garden`), 9 upstream `light-dark()` pairs (`duck-pond`, `falling-sand`, `field-lines`, `garden-beetles`, `koi-pond`, `ripple-tank`, `sea-sparkle`, `semicolony`, `star-chart`), and 12 bespoke alternate-mode twins (`honu-lagoon-night`, `koi-mosaic-night`, `night-reef-day`, `snow-pines-day`, `braille-stars-day`, `teletext-clouds-day`, `vector-range-day`, `departure-board-day`, `blueprint-day`, `deep-water-day`, `aurora-day`, `ember-day`).
- **Motion & Zero-Lag Engine (`v3.0.0`):** all 50/50 scenes ship as seamless-looping animated `.webp` (`1280×800`, `10 fps`, `45.4–730.3 KiB` each), cutting avg main-thread cost **`5.76 → 0.45 ms/frame` (`12.9×` faster, max `0.97 ms/frame` — 7× below the `6.94 ms` 144 Hz budget)** and locking frame delivery (`p95`: `45.5 → 16.8 ms`). *(Note: OS `prefers-reduced-motion` does not pause raster WebP.)*

![Real Chrome Benchmark: SVG vs Animated WebP](previews/webp-vs-svg-perf.png)
![v3.0.0 Sharpness Check](previews/webp-sharpness-check.png)

</details>

---

<sub>Based on Anthropic's [`claude-plugins-official/plugins/theme-examples`](https://github.com/anthropics/claude-plugins-official/tree/73c8cf3ea7e296057b467990f2f5d61b4c922260/plugins/theme-examples) · Apache License 2.0 ([LICENSE](LICENSE))</sub>
