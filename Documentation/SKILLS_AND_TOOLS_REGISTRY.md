# Skills and Tools Registry

**Maintained By:** `DIRECTOR` & `GAME_ARCHITECT`  
**Last Verified:** 2026-12-06  
**Compliance Rule:** Every skill and external tool used in production must have a verified source, known license, explicit cost/API-key status, and passing verification check before adoption.

---

## 1. Local Environment Tooling Audit (`x:\GAMES`)

| Tool | Observed Status | Path / Version | License & Cost | Notes / Action Required |
|---|---|---|---|---|
| **Unity CLI (`unity.exe`)** | Installed (outside sandbox) | `C:\Users\Kushw\AppData\Local\Unity\bin\unity.exe` | Proprietary (Unity Personal free up to \$200k trailing 12-mo revenue/funding) | Outside workspace sandbox (`x:\GAMES`); requires explicit user approval/unsandboxed run for `unity auth`, `unity license`, `unity projects create`, and `unity command`. |
| **Git** | Installed & verified | `git version 2.56.1.windows.2` | GPL-2.0 (Free) | Verified inside sandbox. Configure Unity `.gitignore` and optional Git LFS before first Unity commit. |
| **Python** | Installed & verified | `Python 3.12.10` | PSF License (Free) | Verified inside sandbox. Runs `asset_report.py`, `check_unity_project.py`, `check_unity_build_size.py`, and workflow scripts. |
| **Node.js** | Installed & verified | `C:\Program Files\nodejs\node.exe` | MIT License (Free) | Available for tooling/validation scripts if needed. |
| **Blender (DCC)** | **NOT INSTALLED** on `PATH` | — | GNU GPL v2+ (Free; exported `.fbx`/`.glb`/textures are 100% studio-owned) | **Required before Stage 2.** Needed for Image-to-3D mesh cleanup, retopology, UV unwrapping, LOD baking, rigging, and headless `bpy` export. |

---

## 2. Installed Antigravity Plugins & Skills

### 2.1 Official Unity Plugin (`antigravity-plugins-partners/plugin/unity`) — INSTALLED
- **Source:** Official Antigravity Marketplace (`antigravity-plugins-partners/plugin/unity`), installed locally.
- **License / Cost:** Free plugin; governs Unity 6 / 6.3 LTS (`6000.3`) workflows.
- **API Keys / Cloud:** Local CLI (`unity`) + optional Unity Cloud Services (sign-in requires user approval).
- **Entry Point Skill:** `using-unity` (`C:\Users\Kushw\.gemini\config\plugins\unity\skills\using-unity\SKILL.md`), indexing **33 official Unity skills** including:
  - `unity-cli` — Editor lifecycle, licensing, project creation, testing, `unity command` control.
  - `new-unity-project` — Paved project setup (URP, git, packages, visual baseline, craft floors).
  - `unity-package-management` — Safe UPM installs without hand-editing `manifest.json`.
  - `craft-game-floors` — 13-step craft baseline (art direction, lighting, camera, loop, feel, audio, shell, done gate).
  - `urp-postprocessing`, `shader-graph-create-custom-node`, `validate-urp-render-graph-renderer-feature`.
  - `create-ui`, `optimize-text-mesh-pro`, `localize-unity-project`.
  - `initialize-ai-navigation`, `fix-3d-physics-collisions`.
  - `optimize-audio`, `route-audio-to-mixer-groups`.
  - `unity-pipeline` (also installed standalone at `C:\Users\Kushw\.gemini\config\skills\unity-pipeline\SKILL.md`) — Live Editor/Player RPC control via `com.unity.pipeline` (`script run`, `script eval`, `test run`, `capture`).

### 2.2 Installed Local Unity & Game-Dev Skills (`C:\Users\Kushw\.agents\skills\`)
All skills below were inspected locally, require no paid API keys, and run with Python 3.10+ stdlib or Pillow:

| Skill | Purpose | Key Dependencies / Scripts | Limitations / Notes |
|---|---|---|---|
| `unity-csharp-scripting` | MonoBehaviour patterns, `.meta`/GUID checks, compile/test flows | `scripts/check_unity_project.py` (Python 3.10+ stdlib) | Sandbox prevents executing scripts outside `x:\GAMES`; copy/invoke or approve when running against Unity project. |
| `unity-physics` | 3D PhysX / 2D physics, layers, raycasts, `FixedUpdate` | Text inspection + Unity CLI | Must never mix 2D and 3D physics components. |
| `unity-animation` | Animator state machines, blend trees, Avatar Masks, Humanoid IK | YAML `.controller` inspection + Unity CLI | Targets Mecanim/Animator (Timeline cutscenes not covered). |
| `unity-navmesh` | AI Navigation 2.0 (`NavMeshSurface`, `NavMeshAgent`, `NavMeshLink`) | Requires `com.unity.ai.navigation` | Legacy Navigation Bake tab is removed in Unity 6. |
| `unity-input-system` | `.inputactions` JSON, Action Maps, `PlayerInput`, control schemes | Requires `com.unity.inputsystem` | Never mix with legacy `UnityEngine.Input`. |
| `unity-scriptableobjects` | Config assets, event channels, runtime registries | Unity Editor / `.asset` serialization | Never store mutable Play-mode state in serialized fields. |
| `unity-build-pipeline` | Build Profiles, Mono vs IL2CPP, `link.xml`, headless `BuildPlayer` | Windows C++ toolchain needed for IL2CPP | CoreCLR in 6.7 beta is experimental; stay on Mono/IL2CPP for 6.3 LTS. |
| `unity-build-size` | Build Report parsing, texture/audio/glTF size audits | `scripts/build_report.py`, `scripts/check_unity_build_size.py` | Targets uncompressed MiB vs final archive/install size. |
| `create-game-assets` | Art direction briefs, asset manifests, provenance, raster QA | `scripts/asset_report.py`, `scripts/build_preview_sheet.py` (`Pillow>=10,<14`) | Scripts require Pillow installed in a `.venv` or via `uv`. |
| `game-ui-ux` | Anchors, safe areas, 1920x1080 scaling, gamepad focus stack | Engine-neutral rules | Pairs with Unity `create-ui`. |
| `audio-design` | Mixer bus graph, dB slider math, -24 LUFS target, ducking | Engine-neutral + Unity AudioMixer mappings | Loudness metering uses `ffmpeg` (`ebur128`) if installed. |
| `performance-optimization` | Frame-time budgeting, `ProfilerRecorder`, CPU vs GPU isolation | Unity Profiler / Frame Debugger | Never claim FPS without on-device profiling. |
| `save-systems` | Versioned JSON save files, atomic `.tmp` + `.bak` writes | Engine-neutral + C# pattern | Must serialize IDs/data, never live object references. |
| `game-ai` & `ai-behavior-trees-utility-ai` | FSM/BT/Utility selection, reactive composites, perception, steering | Engine-neutral architecture | Implemented in C# for Unity. |
| `dialogue-systems` | Branching Ink/Yarn/JSON dialogue graphs & localization IDs | Ink/Yarn or custom JSON runner | Requires dead-end & missing-ID validation. |
| `level-design` | Player metrics, key/ability gating, soft-lock checks | Engine-neutral + Unity scene validation | Enforces pacing before world blockout. |
| `camera-systems` | Follow, orbit, look-ahead, wall collision clipping prevention | Engine-neutral + Cinemachine 3 | Pairs with Unity `com.unity.cinemachine`. |
| `game-feel` | Trauma shake, hit-stop, easing, knockback | Engine-neutral juice rules | Applied after core loop works. |
| `game-docs` | One-page GDD, feature notes, link/status verification | Engine-neutral docs standard | Keeps docs synced to code. |
| `prototype-fast` | 1-hour greybox prototyping to validate fun before production | Engine-neutral methodology | Disposable code kept separate from production assemblies. |
| `steam-publish` / `itch-publish` | Storefront depot/channel uploads (`steamcmd` / `butler`) | External storefront CLI tools | **Requires explicit user approval** before any external upload. |

### 2.3 Built-in Antigravity Orchestration & Generation Capabilities
- `invoke_subagent` / `define_subagent` / `send_message` / `manage_subagents`: Native parallel/asynchronous specialist delegation.
- `image-generator` subagent: Generates/edits concept art, turnarounds, and reference sheets from briefs.
- `run-workflow` (`run_workflow` tool): Python orchestration (`parallel`, `pipeline`, `phase`) for batch audits and multi-angle reviews.
- `swarm` (`/swarm` / `/teamwork`): Available when explicitly invoked by the user.

---

## 3. Image-to-3D & 3D Asset Pipeline Evaluation

| Tool / Workflow | Execution Mode | Cost / Free Tier | Licensing & IP Terms | API Key Required? | Studio Verdict |
|---|---|---|---|---|---|
| **Blender (4.x LTS) + Headless Python (`bpy`)** | **Local** | **100% Free** | GNU GPL v2+; **all exported `.fbx`/`.glb`/textures are 100% studio-owned** with zero royalties. | No | **MANDATORY CORE DCC.** Used for retopology, UV unwrapping, PBR baking, LOD0–LOD3 decimation, rigging, and collision proxies. |
| **TripoSR / TripoSG (Open-Source)** | **Local** | **100% Free** | **MIT License** (weights & core repo; commercial use allowed, no attribution required). | No | **APPROVED LOCAL AI GENERATOR**—*if* developer machine has an NVIDIA CUDA GPU (>= 8 GB VRAM for TripoSG). Not runnable smoothly on Intel HD integrated graphics alone. |
| **Meshy AI** (`antigravity-plugins-partners/plugin/meshy`) | **Cloud** | Free: 100 credits/mo (~10 untextured Meshy 6 Lite downloads). Paid: ~\$10–\$20+/mo. | **Free tier = CC BY 4.0** (attribution required). **Paid tier = private commercial ownership**, no attribution. | **Yes** (Paid plans for API access; not on Free tier). | **OPTIONAL CLOUD GENERATOR (Not Installed).** Requires user approval before installing plugin, purchasing credits, or uploading concept images. |
| **Tripo3D Studio (Cloud)** | **Cloud** | Free: 200 credits/mo (restricted format export). Paid: ~\$5–\$110+/mo. | **Free tier = Tripo owns IP + attribution required.** Paid private models = commercial ownership. | **Yes** (API/paid credits). | **REJECTED FOR FREE TIER** due to IP ownership clause; **Paid tier only** with user approval. |
| **`img2threejs` Skill (v2.0.1)** | **Local** (`C:\Users\Kushw\.agents\skills\img2threejs\`, verified against `img2threejs-2.0.1.zip`) | **100% Free** | Apache-2.0 | No | **APPROVED ZERO-COST IMAGE-TO-3D PROP/CHARACTER PIPELINE.** Rebuilds reference images as procedural Three.js models (`forge/`) and supports terminal `--target glb` emission (`emit_target.py` + `img2` GLB plugin) for Blender/Unity cleanup and LOD generation. Note: built primarily for Unix/Node+Python3; requires Windows path/launcher verification before Stage 2 batch use. |
| **Free CC0 Libraries (Poly Haven, ambientCG, Kenney, Freesound CC0)** | **Local / Download** | **100% Free** | **CC0 (Public Domain)** | No | **APPROVED BASELINE MATERIALS, HDRIs & AUDIO.** Provides PBR materials, terrain/surface textures, sky HDRIs, and sound stems with zero licensing/attribution traps. |
| **Parametric / Modular Kitbashing in Blender + Unity ProBuilder** | **Local** | **100% Free** | Studio-owned | No | **PRIMARY WORLD & ARCHITECTURE PIPELINE.** Guarantees clean topology, shared trim sheets, instancing, and low-end GPU performance. |

### Selected 100% Free / Open-Source 3D Production Pipeline
*(Locked per Studio Executive directive to prioritize free repositories and zero-cost tools; paid cloud generators such as Meshy/Tripo Studio are excluded.)*
1. **Concept & Turnaround:** `image-generator` subagent creates orthographic/three-quarter concept sheets -> validated by `ASSET_SPECIALIST`.
2. **Base Mesh Acquisition (Zero-Cost Paths):**
   - *Path A (Procedural Image-to-3D — `img2threejs` v2.0.1):* Reconstruct props/objects/stylized characters from reference images via `img2threejs` (`Apache-2.0`), emitting `.glb` via the `--target glb` socket or Three.js GLB exporter for Blender ingestion.
   - *Path B (Modular Kitbashing & Sculpting — Blender + ProBuilder):* Primary pipeline for world architecture, terrain props, vehicles, and clean hero characters.
   - *Path C (Optional Local Open-Source AI — TripoSR/TripoSG, MIT):* Used only if a CUDA-capable GPU node is available locally.
   - *Path D (CC0 Baseline Packs):* Poly Haven / ambientCG / Kenney CC0 textures, HDRIs, and base assets—logged in `ASSET_MANIFEST.json`.
3. **Mandatory DCC Cleanup Gate (Blender):** Every generated, exported, or CC0 mesh **must** pass Blender retopology/decimation, UV unwrapping, PBR texture packing (Metallic/Smoothness/AO for URP), LOD0–LOD3 generation, and simplified box/capsule/convex collision proxy authoring before entering `UnityProject/Assets/`.
4. **Engine Import & Budget Audit:** Imported as `.fbx` or `.glb` (via `com.unity.cloud.gltfast` if GLB is used) and gated by `unity-build-size` and `ASSET_STANDARDS.md`.

---

## 4. Unavailable, Deferred, or Gated Integrations

| Item | Status | Reason / Limitation |
|---|---|---|
| **Paid Cloud 3D Generators (Meshy / Tripo Studio)** | **Excluded by Policy** | Excluded in favor of 100% free open-source/local tools (`img2threejs` v2.0.1, Blender, TripoSR/SG, CC0 libraries). |
| **Blender CLI** | **Not Installed** | Missing from local `PATH`; user installation of Blender LTS required before Stage 2 3D asset production. |
| **`img2` GLB Target Harness (`@img2threejs/img2`)** | **Unverified on Windows** | `img2threejs` v2.0.1 docs note macOS/Linux primary support (`python3`, symlinks); verify Node/Python execution on Windows in Stage 2 or use Three.js `GLTFExporter` -> Blender `.glb` bridge. |
| **Unity Editor Live Connection** | **Pending Project Creation** | `unity.exe` CLI exists outside sandbox; Unity Editor version, auth, and license status must be checked with user approval before Stage 2 project initialization. |
| **FFmpeg (`ebur128`) & Pillow (`uv`/`.venv`)** | **Unverified / Pending** | Optional helper dependencies for audio LUFS metering and `asset_report.py` PNG QA; install inside local `.venv` when entering Stage 2/8. |
