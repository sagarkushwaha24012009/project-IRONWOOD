# Low-End PC Feasibility & Optimization Strategy

**Owners:** `OPTIMIZATION_ENGINEER`, `QA_ENGINEER`, `GAME_ARCHITECT`  
**Target Baseline Machine:** Intel Core i5 (4th Generation), 16 GB RAM, Integrated Graphics (DX11 / Shader Model 5.0), ~500 GB Storage, Windows 10 64-bit.

---

## 1. Honest Hardware Feasibility Assessment

| Hardware Subsystem | Real-World Bottleneck on 4th-Gen i5 + iGPU | Architectural Mitigation |
|---|---|---|
| **Integrated GPU (e.g., Intel HD 4400 / 4600)** | Very low fill-rate, limited shader ALU throughput, no dedicated VRAM (shares slow DDR3 system RAM), DX11 SM 5.0 max. | **URP Forward Renderer**, `0.8x` render scale on `LOW`, zero SSAO/SSR/volumetrics on `LOW`, baked lightmaps + Light Probes, capped transparent overdraw, `0–1` shadow cascade or cheap contact blob shadows. |
| **CPU (4-Core / 4-Thread Haswell)** | Limited main-thread single-core headroom; heavy `Update()` loops, unbatched draw calls, or synchronous scene loads cause stutter. | **SRP Batcher + GPU Instancing** (keep SetPass calls low), **3-tier AI LOD** (only Tier-0 ticks full BT/NavMesh), staggered raycasts, `Addressables` 1-cell/frame async streaming, zero-GC hot paths. |
| **System RAM (16 GB Shared)** | OS (~3.5 GB) + iGPU dynamic allocation + Unity assets must coexist comfortably without disk paging. | `3×3` cell streaming (`200m` cells), `globalTextureMipmapLimit = 1–2` on `LOW`, compressed BC7/DXT textures, `Streaming` music/radio, explicit `Addressables` unload on distant cells. |
| **Storage (~500 GB)** | Cannot bloat workspace or final install with uncompressed 4K textures or huge engine caches. | Max `1K`/`2K` textures, `glTFast` external compressed textures, Vorbis/ADPCM audio, ProBuilder modular reuse. |

**Feasibility Verdict:** **FEASIBLE with disciplined architectural boundaries.** A 1940s–1950s multi-town open-world game will run smoothly on this hardware *only* if built around compact streamable cells, baked lighting, instanced modular kits, and strict `LOW`-tier fill-rate discipline—**not** by bolting optimization onto an unrestrained open world at the end.

---

## 2. Ten-Point Mandatory Performance Engineering Stack

1. **URP Forward + Independent Quality Assets (`URP_Low`, `URP_Medium`, `URP_High`):** Swapped cleanly via `QualityProfileController` without restarting the game.
2. **Baked Lighting + Light Probes:** Static town buildings, roads, and terrain bake into compressed lightmaps; moving cars and NPCs sample Light Probes (near-zero runtime GPU cost).
3. **Umbra Occlusion Culling + Aggressive Distance Culling:** Baked per `200m` cell so buildings block alley/interior draw calls; small props cull at `25m–40m` on `LOW`.
4. **LODs Everywhere (`Mesh LOD` / `LODGroup` + HLOD Impostors):** Distant towns render merged low-triangle silhouettes (`< 20` draw calls) until the player drives within active streaming range.
5. **Texture Compression & Mipmap Streaming:** Mandatory BC7/DXT5/DXT1 compression (`4×4` block dimensions), `globalTextureMipmapLimit` scaled per profile, zero uncompressed `.glb` embedded textures in builds.
6. **Object Pooling (`PoolManager`):** Pre-warmed pools for traffic cars, Tier-0/1 NPCs, rain/smoke/impact VFX, audio emitters, and UI markers.
7. **3-Tier NPC & Traffic Simulation:** Tier 0 (`<= 35m`, full), Tier 1 (`35–90m`, throttled 2–4 Hz), Tier 2 (`> 90m`, virtual data records).
8. **Addressables World Streaming (`12 × 12` Grid):** Hysteresis boundaries prevent load/unload ping-ponging when crossing town borders.
9. **Draw-Call Consolidation:** Modular trim sheets, shared URP Lit/Simple Lit materials, SRP Batcher compatibility verified on all shaders, GPU Instancing on trees/fences/lamps.
10. **Continuous Profiling Gate:** `ProfilerRecorder` telemetry + standalone `Development` build tests on the target i5 4th-gen machine before approving any new world district or vehicle system.

---

## 3. Verification Policy (No Unmeasured FPS Claims)
- **No FPS number is promised prior to testing.**
- In Stage 2/3, `OPTIMIZATION_ENGINEER` will build a 1-cell representative town benchmark (*Alderport Main Street + 4 cars + 10 NPCs + Rain*) and capture `Avg ms`, `p95 ms`, `CPU Main ms`, `Render Thread ms`, `GPU ms`, and `Peak Working Set RAM` on the actual test machine with VSync off before locking final FPS targets.
