# 3D & 2D Asset Standards

**Owner:** `ASSET_SPECIALIST`  
**Co-Reviewers:** `OPTIMIZATION_ENGINEER`, `GRAPHICS_SPECIALIST`

---

## 1. Coordinate System, Units & Pivots

- **Scale:** `1 Unity unit = 1.0 meter` (author in Blender in meters, apply scale `(1, 1, 1)` before export).
- **Axes:** `+Z` forward, `+Y` up, `+X` right (standard Unity left-handed orientation upon FBX/GLB import; verify forward direction in Unity Inspector).
- **Pivots:**
  - *Characters / Props / Trees / Buildings:* Bottom-center at `(0, 0, 0)` resting on ground plane.
  - *Doors / Hinges / Turrets / Wheels:* Exact rotational axis origin.
  - *Modular Architecture Kits:* Corner or grid-aligned origin matching `0.5m` / `1m` / `2m` / `4m` snapping.

---

## 2. Geometry & Topology Budgets (Target Guidelines)

*Exact per-asset budgets will be tuned after Stage 2 greybox benchmarking, starting from these safe low-end-friendly ceilings:*

| Asset Category | LOD0 Max Triangles | LOD1 / LOD2 / LOD3 | Collision Proxy |
|---|---|---|---|
| **Hero / Player Character** | 15,000 – 25,000 | LOD1: 50% · LOD2: 25% | CapsuleCollider + simplified bone hitboxes |
| **Story NPC** | 10,000 – 18,000 | LOD1: 50% · LOD2: 20% | CapsuleCollider |
| **Ambient Crowd NPC** | 4,000 – 8,000 | LOD1: 50% · LOD2: 15% (impostor/cull) | CapsuleCollider |
| **Vehicle (Drivable / Hero)** | 15,000 – 30,000 | LOD1: 50% · LOD2: 20% | Compound BoxColliders + WheelColliders |
| **Modular Building Piece** | 500 – 4,000 | LOD1: 40% · LOD2: merged HLOD | BoxCollider(s) |
| **Hero Prop / Interactive** | 1,000 – 5,000 | LOD1: 50% · LOD2: 20% | Box / Capsule / simplified Convex Hull |
| **Small Clutter / Prop** | 100 – 800 | Culled aggressively on `LOW` | None (non-blocking) or single Box/Sphere |
| **Tree / Large Foliage** | 2,000 – 6,000 | LOD1: 45% · LOD2: Cross-billboard | Trunk CapsuleCollider only |

### Mesh Gate Rules
- Zero internal hidden faces, zero non-manifold geometry, zero inverted normals, zero unapplied scale/rotation transforms.
- Every mesh with `> 300` triangles in the open world must have a `LODGroup` with at least `LOD0`, `LOD1`, and `Cull` (or `LOD2`/`Billboard`).

---

## 3. Texture, UV & Material Standards

- **Dimensions:** Strictly powers of two (`256`, `512`, `1024`, `2048`), multiples of 4 for BC7/DXT block compression. **4K (`4096`) textures are forbidden** for runtime props/terrain due to 16 GB shared iGPU memory constraints (reserved only for skyboxes/UI atlases if justified).
- **Texel Density:** Consistent target across world kits (e.g., `512 px/m` for hero props/characters, `256 px/m` for environment kits).
- **UV Channels:**
  - `UV0`: Non-overlapping unwrapped islands with `>= 4 px` padding at target resolution (trim sheets/tilables permitted on modular kits).
  - `UV1`: Clean non-overlapping lightmap UVs (either authored or Unity-generated with sufficient pack margin).
- **Channel Packing (Unity URP Lit):**
  - `Albedo (RGB) + Alpha/Cutout (A)` — **sRGB ON**
  - `Normal Map (Tangent Space, OpenGL/DirectX consistent)` — **sRGB OFF, Type = Normal Map**
  - `Mask Map (R = Metallic, G = Occlusion, B = Detail/Unused, A = Smoothness)` — **sRGB OFF**
- **Material Consolidation:** Target `1` material slot per prop (`<= 2–3` for complex characters/vehicles). Use trim sheets and texture atlases for modular architecture.

---

## 4. Image-to-3D & Provenance Manifest Gate

Every asset imported into `UnityProject/Assets/Art/` must be logged in `Assets/RawSource/ASSET_MANIFEST.json`:

```json
{
  "assetId": "prop_lantern_01",
  "category": "Prop",
  "sourceKind": "ai_assisted_retopo | blender_authored | licensed_pack",
  "tool": "Blender 4.x / TripoSR / Meshy",
  "license": "Studio-Owned | CC0 | Commercial-Paid",
  "attributionRequired": false,
  "lodCount": 3,
  "hasCollisionProxy": true,
  "maxTextureSize": 1024,
  "technicalChecksPassed": true
}
```

- **Zero Uncleaned AI Meshes:** Raw triangle-soup outputs from Image-to-3D tools are **strictly prohibited** in Unity scenes. They must pass Blender decimation/retopology, UV unwrap, texture baking, and scale/pivot normalization first.
- **2D / UI Raster QA:** All 2D icons, HUD graphics, and textures with alpha transparency must pass `create-game-assets/scripts/asset_report.py --require-alpha` (prevents fake checkerboards and edge halos).
