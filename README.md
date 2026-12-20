# Themes for Agy

**29 animated themes** for Google Antigravity (12 Light, 17 Dark) with a soft frosted reading column that automatically adapts to **Narrow**, **Default**, **Wide**, and **Fill** conversation widths.

![6 featured themes with frosted reading column](previews/veil-showcase.png)

## Install (10 seconds)

### Windows (PowerShell)

```powershell
git clone https://github.com/janusinss/Themes-for-Agy.git "$env:TEMP\Themes-for-Agy"; $p = "$env:USERPROFILE\.gemini\config\plugins"; $d = "$p\claude-theme-examples"; New-Item -ItemType Directory -Force $p | Out-Null; Remove-Item -Recurse -Force $d -ErrorAction SilentlyContinue; Copy-Item -Recurse "$env:TEMP\Themes-for-Agy\claude-theme-examples" $d; Remove-Item -Recurse -Force "$env:TEMP\Themes-for-Agy"
```

### macOS / Linux (Terminal)

```bash
git clone https://github.com/janusinss/Themes-for-Agy.git /tmp/Themes-for-Agy && rm -rf ~/.gemini/config/plugins/claude-theme-examples && mkdir -p ~/.gemini/config/plugins && cp -R /tmp/Themes-for-Agy/claude-theme-examples ~/.gemini/config/plugins/claude-theme-examples && rm -rf /tmp/Themes-for-Agy
```

### No Git? (Manual)

1. Click **Code → Download ZIP** and unzip it.
2. Copy the **`claude-theme-examples`** folder into:
   - **Windows:** `%USERPROFILE%\.gemini\config\plugins\`
   - **macOS / Linux:** `~/.gemini/config/plugins/`

## Turn It On

1. In Antigravity, open **Customizations → Plugins → Theme Examples (29 Scenes)** *(restart Antigravity if you don't see it yet)*.
2. Click **Apply** on any theme card.
3. Switch themes or return to `Default` anytime in **Settings → Appearance → Preset**.

![Frosted column across Narrow, Default, Wide, and Fill widths](previews/widths-proof.png)

## Update or Remove

- **Update:** run the Install command above again.
- **Remove:** delete `claude-theme-examples` from `~/.gemini/config/plugins/` (or `%USERPROFILE%\.gemini\config\plugins\`).

<details>
<summary><b>All 29 presets & customization</b></summary>

- **Light (12):** `honu-lagoon`, `koi-mosaic`, `halftone-dawn`, `plotter-tide`, `dither-dunes`, `paper-garden`, `duck-pond`, `falling-sand`, `field-lines`, `garden-beetles`, `ripple-tank`, `semicolony`
- **Dark (17):** `halftone-dusk`, `plotter-tide-night`, `dither-dunes-night`, `paper-garden-kraft`, `night-reef`, `snow-pines`, `braille-stars`, `teletext-clouds`, `vector-range`, `departure-board`, `blueprint`, `deep-water`, `aurora`, `ember`, `koi-pond-night`, `sea-sparkle-night`, `star-chart-night`
- **Stronger/softer middle blur:** edit `stop-opacity` in `claude-theme-examples/assets/col-<theme-id>.svg` (or remove `"chatColumn"` from `themes/<theme-id>.json`).

</details>

---

<sub>Ported from Anthropic's [`claude-plugins-official/plugins/theme-examples`](https://github.com/anthropics/claude-plugins-official/tree/73c8cf3ea7e296057b467990f2f5d61b4c922260/plugins/theme-examples) · Apache License 2.0 ([LICENSE](LICENSE))</sub>
