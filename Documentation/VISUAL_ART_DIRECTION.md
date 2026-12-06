# Visual Art Direction — 1940s–1950s Semi-Realistic America

**Owners:** `GRAPHICS_SPECIALIST`, `ASSET_SPECIALIST`  
**Rendering Target:** Unity 6 (`6000.3` LTS) — URP Forward Renderer

---

## 1. Visual Identity & Atmospheric Pillars

- **Aesthetic Target:** Semi-realistic period Americana inspired by *Mafia II* film-noir warmth and post-war industrial grit—prioritizing **strong lighting mood, clean silhouette readability, and cohesive PBR material contrast** over raw polygon bloat.
- **5-Role Period Color Palette:**
  1. *Primary Surfaces (Muted Earth & Masonry):* Warm weathered brick (`#6E3E2E`), aged limestone/stucco (`#9E9382`), dark wet asphalt (`#2C3034`), timber clapboard (`#7C6855`).
  2. *Foliage & Countryside:* Desaturated pine/oak olive (`#46583B`), dry autumn grass ochre (`#8A7648`).
  3. *Period Chrome & Vehicles:* Deep burgundy, navy, cream, hunter green, taxi yellow, brushed steel/chrome accents.
  4. *Warm Practical Lights (Interior / Night Anchors):* Tungsten amber (`#FFB066`), diner neon coral/teal (`#E85D4A` / `#4CA6A8`).
  5. *Sky & Atmosphere:* Crisp golden afternoon haze (`#D8B78E`), overcast industrial slate (`#788492`), deep moonlit harbor indigo (`#1D293B`).

---

## 2. PBR Material & Texture Standards

- **Texture Budget Discipline:**
  - *World Trim Sheets & Architecture:* `1024×1024` (downsampled to `512×512` via mip limits on `LOW`).
  - *Hero Vehicles & Main Character Arms/NPCs:* `1024×1024` to `2048×2048` max (`HIGH` only for `2048`).
  - *Small Props:* `256×256` – `512×512`.
- **Semi-Realistic Roughness Separation:** Avoid uniform plastic shine! Distinguish matte brick/wool (`Smoothness 0.1–0.25`), lacquered 1940s car paint (`0.75–0.9`), brushed chrome (`0.85`), and rain-dampened cobblestone (`0.65–0.85` via weather wet-map scalar).
- **Zero Baked Directional Shadows in Albedo:** Lighting comes from Unity Lightmaps, Light Probes, and directional/local lights so time-of-day shifts never look painted-on.

---

## 3. Cheap Alternatives to Expensive AAA Rendering

Because Intel integrated graphics cannot run ray tracing, Lumen, SSR, or dense volumetric fog:

| AAA Feature (Too Expensive) | Studio Semi-Realistic Alternative (URP DX11 Safe) |
|---|---|
| **Real-Time Global Illumination / Lumen** | **Baked Lightmaps (Static World) + Light Probes (Dynamic Cars/NPCs)** + Hemisphere Sky/Ground Ambient gradient. |
| **Screen-Space Reflections (SSR) on Wet Roads** | **Baked Reflection Probes + Roughness-Driven Wetness Scalar** on road materials + planar mirror toggle disabled on `LOW`. |
| **Raymarched Volumetric Fog / Clouds** | **Analytic Exponential Height/Distance Fog** + additive transparent billboard light cones under streetlamps at night (zero raymarching). |
| **High-Res Real-Time Point-Light Shadows Everywhere** | Only the **Sun/Moon Directional Light** casts shadows on `LOW` (or soft blob/contact decals under cars/NPCs); streetlamps use cheap unshadowed range-culled lights + emissive glow sprites. |
| **Dense Tessellated Foliage & Grass** | **Crossed-Card GPU-Instanced Grass Clusters** with alpha cutout (`LOW`: 30% density, 35m fade; `HIGH`: 100%, 100m+). |
| **Heavy Multi-Pass Post-Processing** | Single-pass URP Uber-Post: **ACES Tonemapping + Lift/Gamma/Gain Color Grading + Subtle Vignette** (`LOW`), adding Bloom (`MEDIUM`) and subtle DoF (`HIGH`). |

---

## 4. Dynamic Time-of-Day, Weather & Post-Processing Profiles

- **Time-of-Day States:** *Dawn Mist*, *Midday Sun*, *Golden Hour* (signature warm *Mafia II*-inspired look), *Dusk Neon*, *Night*. Driven by rotating directional light + blending skybox tint, fog color, and streetlamp emissive/light activation curves.
- **Weather States:** *Clear*, *Overcast*, *Light Rain* (wet road roughness scalar + pooled screen-local rain particle box around player + distant thunder SFX), *Harbor Fog* (tightens far clip + enhances atmosphere while naturally boosting FPS!).

### Profile Summary (`LOW` / `MEDIUM` / `HIGH`)
- **`LOW`:** `0.8x` render scale, FXAA/Off AA, `Mipmap Limit 1`, `0–1` shadow cascade (`25m` or character blob shadows), SSAO OFF, Bloom OFF, ACES Tonemapping ON, 30% foliage/particles, 40% NPCs.
- **`MEDIUM`:** `1.0x` render scale, FXAA/2x MSAA, `Mipmap Limit 0/1`, `2` shadow cascades (`60m`), Half-res SSAO, subtle Bloom ON, 65% foliage/particles, 70% NPCs.
- **`HIGH`:** `1.0x` render scale, 4x MSAA / TAA, `Mipmap Limit 0`, `4` shadow cascades (`120m`), Full-res SSAO, Bloom + Cutscene DoF + enhanced wet reflections, 100% foliage/particles/NPCs.
