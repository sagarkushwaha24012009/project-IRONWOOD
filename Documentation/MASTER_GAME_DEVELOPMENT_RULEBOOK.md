# Master Game Development Rulebook

**Authority:** `DIRECTOR` (Mandatory for all studio agents 1–12)  
**Engine Target:** Unity 6.3 LTS (`6000.3`) — Universal Render Pipeline (URP)  
**Core Mandate:** AAA visual craft and cohesive open-world immersion engineered **Low-End PC First** (tested on Intel Core i5 4th Gen, 16 GB RAM, DX11 Integrated Graphics, ~500 GB storage, Windows 10 64-bit).

---

## 1. Visual Art Direction Standards

1. **Single Cohesive Art Bible:** Once the game's genre and setting are approved by the user, `GRAPHICS_SPECIALIST` and `ASSET_SPECIALIST` lock a written Art Bible (shape language, value structure, 5-role color palette, material roughness range, lighting temperature). Every asset must pass Art Bible review before admission.
2. **No Asset-Flip / Style Drift:** Random third-party or AI-generated assets with mismatched proportions, noisy baked lighting in albedo, or inconsistent texel density are strictly rejected.
3. **Readable Silhouettes at Distance:** Key landmarks, NPCs, enemies, and interactive props must remain identifiable at gameplay scale and under `LOW` texture mip limits via strong primary shapes and controlled value contrast.

---

## 2. Graphics & Rendering Standards (Summary)

Full per-tier values live in [GRAPHICS_STANDARDS.md](GRAPHICS_STANDARDS.md). Every visual feature must degrade gracefully across `LOW`, `MEDIUM`, and `HIGH`:

- **Textures & Materials:** Strict PBR Metallic/Roughness workflow (Unity URP Lit / Simple Lit on `LOW` fallback where needed). Never bake directional shadows into Albedo. Only Color maps use sRGB; Normal, Metallic/Smoothness, and AO maps must be Linear.
- **Lighting & GI:** Baked Lightmaps + Light Probes form the baseline illumination for static world geometry so `LOW` profile looks atmospheric with zero real-time GI overhead. Real-time directional sun shadows scale by tier (`0–1` cascade on `LOW`, `2` on `MEDIUM`, `4` on `HIGH`).
- **Reflections & AO:** Pre-baked local Reflection Probes + Skybox reflection on all tiers; SSAO disabled on `LOW`, half-res on `MEDIUM`, full-res on `HIGH`.
- **Atmosphere, Fog & Post-Processing:** Distance/height fog doubles as horizon culling camouflage and depth cue. ACES Tonemapping enabled across tiers; Bloom/Vignette lightweight on `LOW`; Depth of Field/Motion Blur/Chromatic Aberration optional and disabled by default on `LOW`.
- **Water, Vegetation & Terrain:** Terrain uses splat-mapped layers capped at `<= 4` textures per pass (`LOW`) to avoid heavy fragment overdraw. Water uses single-pass planar/depth-tint shader without expensive screen-space raymarching on `LOW`. Foliage uses GPU Instancing (`DrawMeshInstancedIndirect` / Terrain Detail instancing) with aggressive billboard/cull distances on `LOW`.

---

## 3. Character Standards

1. **Zero Placeholders in Final Gameplay:** All player, story NPC, enemy, and ambient crowd characters must use final rigged meshes before Stage 10.
2. **Clean Deformation Topology:** Quad-dominant loops at shoulders, elbows, knees, hips, and jaw/eyes (where facial animation applies). Zero non-manifold edges, inverted normals, or un-merged overlapping vertices.
3. **Scale, Rig & Proportions:** `1 unit = 1 meter`, facing `+Z`, `Y` up. Standard humanoids imported as Unity Humanoid (`animationType: 3`) with clean T-pose / A-pose bind.
4. **Animations Required:** Idle, Walk, Run/Sprint, Turn-in-place/Pivot, Jump/Fall/Land (if applicable), Interaction/Pickup, Hit-react, and Combat/Context states blended cleanly via `Animator` Blend Trees and Upper-Body Avatar Masks.
5. **Facial Animation:** Required for Player and Story/Dialogue NPCs (blendshapes or lightweight jaw/eye rig); ambient crowd NPCs may omit facial rigs to save bone/skinning cost.

---

## 4. Environment & Modular World Standards

1. **Modular Architecture First:** Cities, roads, interiors, and ruins must be built from snapping modular kits (`0.5m` / `1m` / `2m` / `4m` grid) sharing trim sheets and material atlases to maximize SRP Batcher and GPU Instancing efficiency.
2. **Interiors & Occlusion:** Enterable buildings use interior occlusion portals / additive sub-loading or Occlusion Areas so interior props never render when outside.
3. **Environmental Storytelling:** Props, decals, wear masks, and lighting fixtures must communicate world history and navigation affordances without text popups.
4. **Physical Colliders:** Detailed visual meshes **never** use raw `MeshCollider` on dynamic or high-poly geometry. Use compound Box/Capsule/Sphere colliders or simplified convex hull proxies.

---

## 5. Open-World Standards

1. **Density Over Empty Scale:** Map size is strictly bounded by what the studio can fill with meaningful exploration, landmarks, and visual detail without exceeding the 500 GB disk or memory budgets.
2. **World Streaming:** Partitioned into deterministic grid cells loaded/unloaded asynchronously via Addressables (`TECHNICAL_ARCHITECTURE.md §4.1`).
3. **Dynamic Time & Weather:** Driven by a centralized `WorldTimeAndWeatherController` that interpolates directional sun angle, fog color, skybox exposure, ambient audio snapshots, and particle weather emitters (rain/dust/snow pooled and capped per graphics tier).
4. **Navigation & Exploration:** Sightline landmarks, diegetic road signage, compass/map markers, and continuous `NavMeshSurface` links across cell borders.

---

## 6. NPC & AI Standards

1. **Scalable 3-Tier AI LOD:** Never run full behavior trees, vision raycasts, and `Animator` skinning on every NPC across the entire map simultaneously.
   - *Tier 0 (Near):* Full BT/Utility AI, NavMesh pathing, reactive physics/combat, dialogue readiness.
   - *Tier 1 (Mid):* Throttled waypoint/spline follow (2–5 Hz), reduced animator update rate.
   - *Tier 2 (Far):* Data-only virtual schedule simulation (no active GameObject).
2. **Believable Behavior:** NPCs follow day/night routines, react to player proximity/actions/weather, converse, and yield/navigate around obstacles cleanly.
3. **Profile-Scaled Density:** Crowd and traffic spawners read active `LOW` / `MEDIUM` / `HIGH` multipliers.

---

## 7. Audio Standards

1. **Strict Mixer Routing:** Every `AudioSource` must assign an `AudioMixerGroup` (`SFX`, `Ambience`, `Voice`, `Music`, `UI`). Direct Master output is forbidden.
2. **Calibrated Loudness & Sliders:** Target `-24 LUFS` (±2) integrated loudness, `<= -1 dBTP` true peak. Volume sliders map `0..1` using `gain^2` converted to dB.
3. **Acoustics & Spatialization:** Indoor/outdoor reverb zones or AudioMixer snapshot transitions; surface-tagged footsteps (stone, dirt, wood, metal, water); vehicle engine pitch/load modulation; music ducking under voice.
4. **Memory Discipline:** Long tracks use `Streaming`; SFX use `CompressedInMemory` (`Vorbis`/`ADPCM`); 3D positional SFX use `Force To Mono`.

---

## 8. Mandatory Quality Control Rules (Phase 8)

1. **Never mark unfinished work as complete.**
2. **Never ship broken, pink, missing-script, or placeholder assets.**
3. **Never ignore frame-time spikes, GC allocations, or memory leaks.**
4. **Never add unapproved dependencies, paid APIs, or Asset Store packs.**
5. **Never duplicate existing systems** (check `Studio.Core` and `SKILLS_AND_TOOLS_REGISTRY.md` first).
6. **Never modify `ProjectSettings/`, `manifest.json`, or shared `.unity` scenes concurrently**—obey `DIRECTOR` single-writer locks.
7. **Never use unlicensed or attribution-violating assets** (every asset requires an entry in the provenance manifest).
8. **Always preserve `.meta` files** when moving/renaming Unity files and run `check_unity_project.py`.
9. **Test integrations via EditMode/PlayMode tests and standalone builds** before marking tasks done.
10. **Keep all documentation updated** alongside every architectural or design change.
