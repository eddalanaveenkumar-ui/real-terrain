# Real Terrain — Crystal-Clear Hill Climb

A hill-climb driving game built for **maximum visual clarity**: no blur,
no low-quality upscaling, no fuzzy sprites. Everything is rendered at
full native resolution as crisp vector graphics.

## Play

Open `index.html` in any browser (or serve the folder, e.g.
`python3 -m http.server`), then press **START ENGINE**.

| Control | Action |
|---|---|
| `→` / `D` / `↑` / `W` | Gas |
| `←` / `A` / `↓` / `S` | Brake / reverse |
| In the air | Gas & brake rotate the jeep |
| `P` / `Esc` | Pause |
| `R` | Restart |
| Touch | On-screen GAS / BRAKE pedals |

Grab coins for score, pick up red fuel canisters to keep driving, and
don't land on the driver's head. Hills get steeper the farther you go.

## How the blur / low-quality problem was fixed

1. **HiDPI canvas rendering** — the canvas backing store is sized at
   `CSS size × devicePixelRatio` (up to 2.5×) and the 2D context is
   scaled by that factor, so every frame is rasterized at the screen's
   true native resolution instead of being stretched.
2. **100% vector graphics** — terrain, jeep, coins, sky, mountains and
   clouds are all drawn with paths, arcs and gradients. There are no
   bitmap images to upscale, so they're razor sharp at any size/zoom.
3. **Zero blur filters** — no CSS `filter: blur()` or
   `backdrop-filter: blur()` anywhere; menus use solid opaque panels.
4. **DOM HUD** — distance/coins/fuel/speed are real browser text,
   always rendered crisply, with high-contrast bold styling.
5. **Quality switch** — the `ULTRA HD / HD / PERFORMANCE` button cycles
   the pixel-ratio cap (2.5 / 1.5 / 1.0) and re-renders the canvas at
   the new resolution instantly.

## Files

- `index.html` — the entire game (HTML + CSS + JS), zero dependencies,
  works offline.
