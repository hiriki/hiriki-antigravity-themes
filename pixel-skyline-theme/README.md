# Pixel Skyline

Paired 16-bit pixel-art city skyline light and dark UI themes (**Daylight** & **Starlight**) for Antigravity, featuring CSS-animated SVG wallpapers, crisp Prism syntax highlighting, and verified WCAG AA contrast.

![Pixel Skyline — Daylight & Starlight](./previews/hero-banner.png)

> Preview PNGs below are pixel-exact `3×` static snapshots for crisp GitHub rendering. In Antigravity, the actual wallpapers are lightweight inline-CSS animated SVGs (3-depth / 9-stream parallax snow with varied speeds and curved wind trajectories, drifting clouds, twinkling stars, and soft neon glow) with `@media (prefers-reduced-motion: reduce)` support.

## Previews

| Daylight (`light`) — Home | Starlight (`dark`) — Home |
| :---: | :---: |
| ![Daylight Home](./previews/daylight-home.png) | ![Starlight Home](./previews/starlight-home.png) |

| Daylight (`light`) — Chat | Starlight (`dark`) — Chat |
| :---: | :---: |
| ![Daylight Chat](./previews/daylight-chat.png) | ![Starlight Chat](./previews/starlight-chat.png) |

## Presets

### Daylight (`mode: "light"`)
- **Inspiration**: Crisp 16-bit winter morning city skyline with snow-capped roofs, warm lit windows, drifting clouds, chimney smoke, 9-stream varied-trajectory parallax falling pixel snow, and a cozy composer windowsill scene (snow-capped mini pine, blinking snow-bird, and breathing/blinking snowman).
- **Wallpapers**:
  - Home: [`assets/daylight-home.svg`](./assets/daylight-home.svg) (`rendering: "pixelated"`)
  - Chat: [`assets/daylight-chat.svg`](./assets/daylight-chat.svg) + [`assets/daylight-chat-column.svg`](./assets/daylight-chat-column.svg)
- **Contrast (WCAG AA)**:
  - Body text: `>= 12.69:1`
  - Primary control: `6.70:1`
  - Accents & status tokens: `>= 5.21:1`
  - All 18 syntax tokens (incl. comments): `>= 5.89:1`

### Starlight (`mode: "dark"`)
- **Inspiration**: Crystalline 16-bit snowy winter night skyline with a silvery crescent moon, twinkling stars, frost-dusted rooftops, 9-stream varied-trajectory parallax falling snow, a glowing frosted-glass **ANTIGRAVITY** neon rooftop billboard, and a composer windowsill scene (fairy-lit frosted pine, blinking snow-bird, and lantern-holding snowman).
- **Wallpapers**:
  - Home: [`assets/starlight-home.svg`](./assets/starlight-home.svg) (`rendering: "pixelated"`)
  - Chat: [`assets/starlight-chat.svg`](./assets/starlight-chat.svg) + [`assets/starlight-chat-column.svg`](./assets/starlight-chat-column.svg)
- **Contrast (WCAG AA)**:
  - Body text: `>= 13.36:1`
  - Primary control: `10.90:1`
  - Accents & status tokens: `>= 5.89:1`
  - All 18 syntax tokens (incl. comments): `>= 5.86:1`

## Accessibility & Motion
- All animated SVG wallpapers use pure inline CSS `@keyframes` with no scripts or external subresources.
- Every animated wallpaper includes `@media (prefers-reduced-motion: reduce)` rules to pause animations cleanly while preserving a balanced static composition.

## Installation

Copy this directory into `~/.gemini/config/plugins/pixel-skyline-theme`:

```bash
cp -R pixel-skyline-theme ~/.gemini/config/plugins/pixel-skyline-theme
```

Then open **Settings → Appearance → Preset** (or the **Pixel Skyline** plugin page) and select **Daylight** or **Starlight**.
