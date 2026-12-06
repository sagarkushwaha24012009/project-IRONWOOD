# Blender-Free Asset Generation & Integration Pipeline

**Owner:** `ASSET_SPECIALIST`  
**Mandatory Constraint:** **Blender is NOT working on the user's PC and must NOT be a required dependency.** Zero paid subscriptions or unknown executables may be introduced.

---

## 1. Studio Strategy Without Blender

To ship high-quality, cohesive 1940s–1950s semi-realistic assets directly into **Unity 6** without local Blender:
1. **Modular Architecture & Interiors -> Build Inside Unity (`ProBuilder` + `Splines` + CC0 PBR Materials).**
2. **Props, Furniture, Tools & Stylized/Semi-Real Objects -> `img2threejs` v2.0.1 + Free CC0 Libraries + Selective Free-Tier Web Generators.**
3. **Characters & Animations -> Free CC0 Base Humanoids / Free-Tier Web Generators + Adobe Mixamo (100% Free Commercial Auto-Rigging & Animations).**
4. **Vehicles -> Free CC0 / Sketchfab CC0 Vintage Car Kits or Open-Source Procedural/Web Meshes + Unity Prefab Assembly (Detachable Wheels/Doors/Dashboards).**
5. **LODs & Optimization Inside Unity -> Unity 6 Native `Mesh LOD` (6.2+) / `LODGroup` + Open-Source MIT `UnityMeshSimplifier` (no external DCC needed!).**

---

## 2. Evaluation of Blender-Free Asset Tools & Services

| Category / Tool | Workflow | Cost & Tier Limits | Commercial License? | API Key / Account? | Studio Role |
|---|---|---|---|---|---|
| **Unity ProBuilder + Splines** (`com.unity.probuilder`, `com.unity.splines`) | Native in-Unity modeling, UV box/planar mapping, road/fence/curb extrusion | **100% Free** (included with Unity) | Studio-owned | No | **PRIMARY** for all buildings, storefronts, interiors, roads, bridges, docks, and collision geometry. |
| **Poly Haven & ambientCG** | Web download of PBR texture sets (`1K`/`2K` PNGs), HDRIs, and CC0 models (`.fbx`/`.glb`) | **100% Free, Unlimited** | **CC0 (Public Domain)** — zero attribution | No | **PRIMARY** for realistic 1940s brick, wood, asphalt, fabric, metal, cobblestone, and environment props. |
| **Kenney / Quaternius** | Free modular low/mid-poly packs (`.fbx`/`.glb`) | **100% Free** | **CC0 (Public Domain)** | No | Useful for background props, greyboxing, and secondary clutter. |
| **Sketchfab (Filtered strictly to `Downloadable` + `CC0` / `CC BY`)** | Curated `.glb`/`.fbx` vintage cars, streetlamps, signs, jukeboxes, telephones | **100% Free** (filter strictly by license) | **CC0** (no attr.) or **CC BY 4.0** (attribution logged in manifest) | Free account | **PRIMARY** source for complex vintage hero props & 1940s–1950s car base models without Blender! |
| **`img2threejs` v2.0.1** (Local Repo / Skill) | Concept image -> procedural Three.js model -> `--target glb` / Three.js `GLTFExporter` -> Unity `glTFast` | **100% Free** (local) | **Apache-2.0** (output studio-owned) | No | **APPROVED** for custom hero props, street furniture, signs, tools, and stylized props from concept art. |
| **Adobe Mixamo** | Upload `.fbx`/`.obj` humanoid -> auto-rig + download 30fps Unity `.fbx` animations | **100% Free** | **Royalty-free commercial games** (cannot redistribute raw `.fbx` standalone) | Free Adobe ID | **PRIMARY** for character rigging & locomotion/combat/interaction animation clips (`Animation Type: Humanoid`). |
| **Tencent Hunyuan3D** (Hosted Space / Open Weights) | Web image/text-to-3D `.glb` export (limited free web credits, or local if CUDA GPU added later) | **Free** (web quota limits) | **Tencent Hunyuan Community License** (free commercial use under 1M MAU; check terms) | Free account | **APPROVED** for generating individual static 1940s props/statues/clutter as `.glb` into Unity `glTFast`. |
| **Meshy (Web)** | Cloud image/text-to-3D `.glb`/`.fbx` | **Limited Free** (~100 credits/mo; restricted downloads). Paid ~\$20/mo. | Free = **CC BY 4.0**; Paid = private commercial. | Account; API paid | **LIMITED-FREE FALLBACK ONLY** (log CC BY 4.0 attribution; do NOT subscribe without approval). |
| **Tripo3D (Web)** | Cloud image/text-to-3D | Free credits exist. Paid plans required for commercial. | **Free Tier = NON-COMMERCIAL / Tripo IP.** | Account | **DO NOT USE FREE TIER FOR COMMERCIAL ASSETS** (prohibited by licensing rule). |
| **Hyper3D Rodin (Web)** | Cloud high-fidelity 3D | Trial preview only; Paid ~\$30+/mo. | Paid required for commercial. | Account | **EXCLUDED** unless user approves paid plan later. |

---

## 3. End-to-End Unity Import & Conversion Pipeline (No Blender)

1. **Format Delivery into Unity:**
   - `.fbx` -> Native Unity Model Importer.
   - `.glb` / `.gltf` (from `img2threejs`, Sketchfab, Poly Haven, Hunyuan3D) -> **`com.unity.cloud.gltfast`**.
   - **Important `glTFast` Low-End Rule:** Never ship huge uncompressed embedded textures inside `.glb` files. Use `unity-build-size`'s checker (`gltf-embedded-texture`) or import/extract textures to Unity `.png` Texture Importer assets so BC7/DXT compression and `globalTextureMipmapLimit` apply cleanly!
2. **Pivot & Scale Normalization Inside Unity (Without Blender):**
   - If a downloaded `.glb`/`.fbx` has an off-center pivot or wrong scale, wrap it inside a clean **Prefab root GameObject** (`Model_PivotRoot`), adjust the child mesh local offset/rotation/scale once, and attach simplified **Box/Capsule Colliders** on the root Prefab.
3. **LOD Generation Inside Unity:**
   - Use Unity 6 **Mesh LOD** (where supported by active 6000.x release) or **MIT-licensed `UnityMeshSimplifier`** Editor tool to generate `LOD0` / `LOD1` / `LOD2` directly inside the Unity Editor, saving clean `.asset` meshes for `LODGroup`.
4. **Texture & Material Alignment:**
   - Standardize every imported mesh onto studio **URP Lit / Simple Lit** materials using `1K`/`512` compressed textures (`Normal Quality` BC7/DXT5) so materials batch cleanly under SRP Batcher.
5. **Provenance Gate (`ASSET_MANIFEST.json`):**
   - Every external model/texture/audio file records exact URL, tool, license (`CC0`, `CC BY 4.0`, `Mixamo`, `Apache-2.0`), attribution text (if any), and technical verification status.
