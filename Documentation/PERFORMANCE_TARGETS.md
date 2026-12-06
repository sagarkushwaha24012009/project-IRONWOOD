# Performance Targets & Telemetry Protocol

**Owner:** `OPTIMIZATION_ENGINEER` & `QA_ENGINEER`  
**Mandatory Policy:** *"Never promise a specific FPS without actual testing."* All concrete frame-rate and frame-time targets below become binding **only** after Stage 2 greybox benchmarking on the target hardware.

---

## 1. Initial Development Test Machine (Baseline)

| Component | Specification | Key Engineering Constraint |
|---|---|---|
| **CPU** | Intel Core i5 (4th Generation — Haswell, 4 cores / 4 threads typical) | Strict main-thread script, physics, animation, and render-submit limits; avoid single-thread bottlenecks. |
| **RAM** | 16 GB System Memory (shared between OS, CPU, and iGPU) | Must reserve memory headroom for Windows 10 + Unity runtime + iGPU shared VRAM allocation. |
| **GPU** | Integrated Graphics (e.g., Intel HD 4400 / 4600, DX11 / SM 5.0, no dedicated VRAM) | Severely fill-rate, pixel-shader, and memory-bandwidth limited. Minimal overdraw, low shadow cost, reduced render scale on `LOW`. |
| **Storage** | ~500 GB | Keep total repo + Unity `Library/` + builds compact; compress textures/audio cleanly; avoid bloated raw asset caches. |
| **OS** | Windows 10 64-bit | Target DX11 (`StandaloneWindows64`). |

---

## 2. Provisional Subsystem Budgets (Pre-Benchmark Design Ceilings)

These provisional ceilings guide Stage 2–3 architecture and will be calibrated against real `ProfilerRecorder` captures in Stage 2:

### 2.1 Memory Budget (`LOW` Profile Active Runtime Target)
- **Total Process Working Set (Standalone Build):** Target `<= 3.5 – 4.5 GB` peak on `LOW` (leaving generous OS + iGPU shared pool headroom inside 16 GB RAM).
- **Textures (Resident Pool):** Target `<= 600 – 900 MB` on `LOW` (enforced via `globalTextureMipmapLimit`, Addressables cell unloading, and BC7/DXT compression).
- **Meshes & Animations:** Target `<= 300 MB` resident.
- **Audio:** Streaming for music/ambience; `<= 100 MB` resident SFX/voice pools.

### 2.2 Frame-Time Split & Rendering Ceilings (Provisional — Pending Hardware Measure)
- **Goal:** Establish repeatable benchmark scenes (*Open Vista*, *Dense City/Market*, *Combat + Weather*) in Stage 2 and record `Avg ms`, `p95 ms`, `p99 ms`, CPU Main Thread ms, Render Thread ms, and GPU Frame Time ms with VSync disabled.
- **Provisional `LOW` Draw-Call & Geometry Guardrails:**
  - SetPass Calls: Target `<= 150–250` per frame (via SRP Batcher + atlasing + GPU Instancing).
  - Visible Triangles (post-occlusion & LOD): Target `<= 250k – 450k` per frame on `LOW`.
  - Shadow Casters: Strictly culled/disabled or single low-res cascade on `LOW`.
  - GC Allocation in Steady-State Gameplay: **`0 B` per frame** in `Studio.Gameplay` and `Studio.AI` hot loops.

---

## 3. Mandatory Optimization Techniques (Built-In From Day 1)

1. **LODGroup & HLOD Impostors:** Every world asset >300 tris uses LOD transitions; distant cells render merged proxy geometry.
2. **Occlusion Culling & Frustum Culling:** Umbra Occlusion Culling baked per world cell; aggressive distance culling by object size category (small clutter culled early).
3. **Mipmap Streaming / Texture Mip Limits:** Unity Texture Mipmap Streaming enabled for large world texture pools + global mip limit scaled by `LOW`/`MEDIUM`/`HIGH`.
4. **Object Pooling:** Central `PoolManager` for projectiles, VFX, audio sources, decals, and Tier-0/Tier-1 NPCs.
5. **Collision Optimization:** Layer Collision Matrix pared down to required pairs; simplified primitive/convex colliders; staggered raycasts for AI perception.
6. **World Partitioning (Addressables):** Async additive scene streaming with hysteresis bounds to avoid load/unload thrashing.
7. **Profiling & Build Size Gates:**
   - Runtime `ProfilerRecorder` (`CPU Main Thread Frame Time`, `CPU Render Thread Frame Time`, `GPU Frame Time`, `GC Allocated In Frame`, `System Used Memory`).
   - `unity-build-size` `check_unity_build_size.py` + `build_report.py` executed at every milestone.

---

## 4. Benchmark Telemetry Record *(To Be Populated in Stage 2)*

| Build / Date | Hardware | Profile | Benchmark Scene | Avg Frame ms | p95 ms | CPU Main ms | GPU ms | Peak RAM (GB) | Status |
|---|---|---|---|---|---|---|---|---|---|
| *TBD (Stage 2 Greybox)* | i5 4th Gen + iGPU | LOW | Greybox Cell 01 | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |
| *TBD (Stage 2 Greybox)* | i5 4th Gen + iGPU | MEDIUM | Greybox Cell 01 | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |
