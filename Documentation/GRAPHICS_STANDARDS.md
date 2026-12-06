# Graphics & Scalability Standards (URP)

**Owner:** `GRAPHICS_SPECIALIST` & `OPTIMIZATION_ENGINEER`  
**Render Pipeline:** Unity 6.3 LTS Universal Render Pipeline (URP) — **Forward Renderer** (DX11 SM 5.0 baseline compatible).

---

## 1. Independent Configurable Graphics Profiles

The player can select `LOW`, `MEDIUM`, or `HIGH` at any time in Settings (plus individual sub-toggles where appropriate). All three profiles share the same Art Bible and lighting intent—scaling cost, not breaking readability.

| Setting | LOW (Low-End / Baseline iGPU) | MEDIUM (Mid-Range PC) | HIGH (High-End PC) |
|---|---|---|---|
| **Target GPU Class** | Integrated Graphics (Intel HD 4400/4600, Vega iGPU, DX11) | Entry/Mid Dedicated GPU (GTX 1050 Ti / 1650 / RX 570) | Modern Dedicated GPU (RTX 2060+ / RX 6600+) |
| **Rendering Path** | URP Forward | URP Forward | URP Forward / Forward+ (evaluated per feature cost) |
| **Render Scale** | `0.75` – `0.85` (FSR 1.0 / STP upscaling if supported on DX11, else bilinear) | `1.0` | `1.0` |
| **Anti-Aliasing** | None or FXAA (low cost) | FXAA / 2x MSAA | 4x MSAA or TAA (if motion vectors enabled) |
| **Texture Mipmap Limit** | `1` (Half-res) or `2` (Quarter-res fallback) | `1` (Half-res) or `0` (Full on 4GB+ VRAM) | `0` (Full-res) |
| **Texture Filtering** | Bilinear / Anisotropic `2x` | Trilinear / Anisotropic `4x` | Trilinear / Anisotropic `8x` |
| **Main Directional Shadows** | Disabled or `512–1024`, `1` Cascade, Hard shadows, `25–35m` dist | `1024–2048`, `2` Cascades, Soft PCF, `60m` dist | `2048–4096`, `4` Cascades, Soft PCF, `120m` dist |
| **Additional Point/Spot Lights** | Max `1–2` per object (Vertex/Per-pixel hybrid), **no real-time local shadows** | Max `4` per object, selective local shadows | Max `8` per object, local shadows enabled |
| **Global Illumination** | Baked Lightmaps + Light Probes only | Baked Lightmaps + Light Probes | Baked Lightmaps + Adaptive Probe Volumes / Light Probes |
| **Reflections** | Skybox + Sparse Baked Reflection Probes (128px) | Baked Reflection Probes (256px) | High-res Reflection Probes (512px) + subtle SSR if budgeted |
| **Ambient Occlusion (SSAO)** | **OFF** (rely on baked AO maps + lightmaps) | **Half-Res SSAO** (low sample count) | **Full-Res SSAO** |
| **Volumetric / Fog Effects** | Exponential Height/Distance Fog (analytic, cheap) | Distance Fog + soft light shafts / particles | Distance Fog + volumetric/god-ray pass |
| **Post-Processing** | ACES Tonemapping + basic Color Grading only | ACES + subtle Bloom + Vignette | ACES + Bloom + Vignette + subtle DoF (cutscenes) |
| **LOD Bias & Max LOD** | `LOD Bias: 0.6` · `Max LOD: 1` (skips hero LOD0 on distant props) | `LOD Bias: 1.0` · `Max LOD: 0` | `LOD Bias: 1.5` · `Max LOD: 0` |
| **Vegetation & Clutter** | Short fade distance (`35m`), no wind vertex shader on distant grass, sparse density (`30%`) | Medium fade (`70m`), wind shader enabled, density (`65%`) | Long fade (`120m+`), full wind + grass shadows, density (`100%`) |
| **Particle Budget** | Max `30%` emitter spawn rate, soft particles OFF | `65%` spawn rate, soft particles ON | `100%` spawn rate, full collisions/lit particles |
| **NPC & Traffic Density** | `40%` active density | `70%` active density | `100%` active density |

---

## 2. Shader & Material Rules (DX11 SM 5.0 Safe)

1. **SRP Batcher Compatibility:** All custom Shader Graph and HLSL shaders **must** be SRP Batcher compatible (`CBUFFER_START(UnityPerMaterial)`). Non-compatible shaders break batching and spike CPU render thread times.
2. **Shader Variant Stripping:** Aggressively strip unused URP keyword combinations (e.g., unused Lightmap modes, Detail maps, Deferred variants, unused Fog modes) to prevent multi-minute compile hitches and bloated RAM usage on 16 GB systems.
3. **Zero Unlit Neon / Flat Plastic Look:** Follow `craft-game-floors` lighting standards—key directional light angled (`30°–55°` pitch), complementary sky/ground ambient hemisphere, subtle rim separation, and realistic PBR roughness contrast (`0.2` wet/metal vs `0.85` stone/fabric).
4. **Water & Transparency Discipline:** Avoid stacking multiple full-screen transparent overdraw layers (dust + fog planes + water + glass) because Intel HD integrated GPUs are strictly fill-rate / memory-bandwidth bound.
