# Performance Budget Proposal — *Project Ironwood*

**Owners:** `OPTIMIZATION_ENGINEER`, `QA_ENGINEER`  
**Status:** Provisional Stage 2 Engineering Budgets *(To be calibrated against actual hardware telemetry in Stage 2/3 greybox benchmarks — no FPS promised before hardware measurement).*

---

## 1. Frame-Time Budget Split (Target Reference Ceilings)

When targeting playable responsiveness on `LOW` (e.g., aiming for smooth `30 FPS / 33.3 ms` floor or `60 FPS / 16.6 ms` ceiling once measured on the actual iGPU):

| Subsystem | Share of Frame Budget | Hard Engineering Rule |
|---|---|---|
| **Main-Thread Gameplay & Input** | `<= 15%` | `0 B` GC alloc per frame in steady state; cache all components in `Awake`. |
| **Physics (`FixedUpdate` + Vehicles)** | `<= 15%` | `0.02s` (`50 Hz`) fixed timestep (`maxAllowedTimestep` capped to prevent spiral of death); simplified colliders only. |
| **NPC AI & Traffic** | `<= 12%` | Budgeted via 3-tier AI LOD; staggered perception raycasts (`<= 4` agents raycasting per frame). |
| **Audio & UI** | `<= 5%` | Event-driven HUD (zero per-frame text formatting); pooled 3D audio emitters. |
| **Render Thread / Draw Submission** | `<= 20%` | Strict SetPass/Draw Call limits via SRP Batcher & instancing. |
| **GPU / Fragment & Shadow Pass** | **Dominant Constraint** | Governed by render scale (`0.8x` on `LOW`), no SSAO/SSR, minimal transparent overdraw. |

---

## 2. Scene & Geometry Budgets (Per Active Frame)

| Metric | `LOW` Ceiling | `MEDIUM` Ceiling | `HIGH` Ceiling |
|---|---|---|---|
| **Active Streaming Cells** | `3 × 3` (`600m × 600m`) | `5 × 5` (`1000m × 1000m` ext.) | `5 × 5` (`1000m × 1000m` ext.) |
| **Visible Triangles (Post-Occlusion & LOD)** | `<= 350,000` | `<= 750,000` | `<= 1,500,000` |
| **SetPass Calls / Material Batches** | `<= 180` | `<= 320` | `<= 500` |
| **Active Tier-0/1 NPCs** | `<= 10–12` | `<= 16–20` | `<= 26–32` |
| **Active Traffic Vehicles** | `<= 3–4` | `<= 6–8` | `<= 10–12` |
| **Active Real-Time Shadow-Casting Lights** | `1` (Sun only, 1 cascade or blob fallback) | `1` Sun (2 cascades) + `1` local | `1` Sun (4 cascades) + `2–4` local |
| **Active Pooled Particle Count** | `<= 150` | `<= 400` | `<= 900` |

---

## 3. Memory & Disk Budgets

| Resource Pool | `LOW` Runtime Ceiling | Notes |
|---|---|---|
| **Process Working Set (RAM)** | `<= 4.0 GB` | Safe inside 16 GB shared Windows 10 + iGPU pool. |
| **Resident Textures** | `<= 750 MB` | Enforced via `Mipmap Limit = 1–2`, BC7/DXT compression, cell unloading. |
| **Resident Meshes & Animations** | `<= 250 MB` | Enforced via `Mesh LOD`, `Optimal` anim compression, shared kits. |
| **Audio Resident Pool** | `<= 96 MB` | All radio/music `Streaming`; SFX `Vorbis`/`ADPCM` + `Force To Mono`. |
| **Standalone Install Size** | `<= 6 – 10 GB` | Well within 500 GB disk budget; audited via `unity-build-size`. |

---

## 4. Profiling & Automated Regression Gates
1. **Runtime Telemetry Overlay (`Studio.Performance`):** Uses `Unity.Profiling.ProfilerRecorder` to log CSV frame-time percentiles (`avg`, `p95`, `p99`), CPU/GPU split, GC allocs, and memory during automated camera flythroughs.
2. **Build Size Gate:** `check_unity_build_size.py` + `build_report.py` must show `0` uncompressed textures, `0` uncompressed `.glb` embedded textures, and `0` PCM music clips.
