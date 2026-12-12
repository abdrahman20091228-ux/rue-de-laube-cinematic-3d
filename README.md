# Rue de l'Aube — Twilight After the Storm (AAA Three.js WebGL2)

A photorealistic, single-file WebGL2 3D cinematic scene of a rain-drenched historic Parisian cobblestone street corner during deep blue hour just after a heavy storm.

## Live Preview
- **GitHub Pages:** https://abdrahman20091228-ux.github.io/rue-de-laube-cinematic-3d/
- **Single-file offline/local open:** Download [`index.html`](./index.html) and open directly in any modern browser (PBR textures load automatically from GitHub/jsDelivr CDN with built-in multi-CDN fallback).

## Key Visual & Technical Features
- **Tactile PBR Materials & Custom GLSL Shaders (Zero Plastic):**
  - 43 high-resolution WebP PBR texture maps (`albedo`, `normal`, `roughness`, `ao`, `height`) covering worn Parisian cobblestones, wet Yorkstone flagstones, weathered limestone, aged brick, wet mansard slate, antique oak cabinetry/parquet, Venetian lime plaster, weathered burgundy awning canvas, antique leather bookcases, and Barbizon artwork.
  - Custom GLSL **Steep Parallax & Wet Puddle Shader** combining planar mirror reflections, raindrop concentric ripples with directional Fresnel glints, and **Valve/UE5 Geometric Specular Anti-Aliasing (`dFdx`/`dFdy`)** to eliminate grazing pixel sparkle.
  - Custom GLSL **Masonry Weathering & Damp Base Shader** with crevice occlusion and vertical splash darkening.
- **360° Walk-In Corner *Café Librairie* & Watertight Parisian Street:**
  - Gently curving cobblestone lane framed by 3–4 story Parisian townhouses with wrought-iron Juliet balcony scroll medallions, carved doorway keystones, standing-seam zinc mansard roofs, terracotta chimney stacks, and a lit side alley vanishing into twilight mist.
  - Full 3D interior *Café Librairie* featuring floor-to-ceiling antique bookcases, rolling wooden library ladder with brass rail & hooks, fluted cast-iron column, waxed oak bar counter, vintage dual-group cast-iron & brass espresso machine, glowing frosted table candles, milk-glass pendants, framed Barbizon oil painting & *Quai des Grands-Augustins* sepia etching, and outdoor Carrara marble bistro tables.
- **Cinematic Post-Processing & Black-Screen Resilience:**
  - ACES Filmic tone mapping, restrained HDR `UnrealBloomPass`, subtle 35mm chromatic aberration, vignette, and 24fps film grain.
  - Hardened WebGL2 pipeline (`samples: 0` HalfFloat FBO probe, non-blocking `gl.fenceSync` GPU pacing, multi-CDN fallback, and Frame-0 pixel self-heal).

## Controls
| Input | Action |
| :--- | :--- |
| **`C`** or **Free Cam button** | Toggle between 15-second Cinematic Dolly and 360° Free-Cam |
| **Click + Drag** | Orbit / look around (auto-switches to Free-Cam) |
| **`W` `A` `S` `D` / Arrow Keys** | Fly freely through the street, side alley, or inside the café |
| **`Q` / `E`** | Descend / ascend |
| **`Shift`** | Boost flight speed |
| **`1` – `5`** | Jump to curated camera bookmarks (1: Street Hero, 2: Puddle Glide, 3: Café Close-Up, 4: Inside Café Librairie, 5: Elevated Alley Overview) |

## Deterministic Offline Rendering API
For clean frame-by-frame offline capture at locked `1920×1080` with zero HUD clutter:
```js
window.renderAt(seconds); // Deterministic 0.0–15.0s timeline, hides HUD automatically
```
