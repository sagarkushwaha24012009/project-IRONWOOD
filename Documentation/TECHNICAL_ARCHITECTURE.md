# Technical Architecture

**Owner:** `GAME_ARCHITECT`  
**Engine:** Unity 6.3 LTS (`6000.3`) — Universal Render Pipeline (URP, Forward Path)  
**Scripting Runtime:** C# 9 / .NET Standard 2.1 (Mono for fast dev iteration; IL2CPP optional for final release builds)  
**Target OS:** Windows 10/11 64-bit (DX11 baseline)

---

## 1. Unity Project & Studio Directory Layout

```text
x:\GAMES\
├── Agents\                         # 13 Studio Agent Charters (DIRECTOR + Agents 1-12)
├── Documentation\                  # Rulebook, GDD, Architecture, Standards, Roadmap, Logs
├── Assets\                         # Raw DCC source (.blend, concept PNGs, WAV masters) — NOT shipped
├── Source\                         # Architecture notes & external tool scripts
├── Tests\                          # Test plan & CI verification scripts
├── Builds\                         # Versioned standalone player builds (Low/Med/High verified)
├── Reports\                        # Readiness, QA, Profiler, and Build Size reports
└── UnityProject\                   # (Created in Stage 2 after Concept Lock)
    ├── Assets\
    │   ├── Art\                    # Models, Textures, Materials, Shaders, Characters
    │   ├── Audio\                  # AudioMixers, Clips, Snapshots
    │   ├── Data\                   # ScriptableObjects (Design, AI, Narrative, QualityProfiles)
    │   ├── Prefabs\                # Modular world kits, Player, NPCs, Props, UI
    │   ├── Scenes\
    │   │   ├── Boot.unity          # Persistent Core Systems & Addressables init
    │   │   ├── MainMenu.unity      # Shell UI & Graphics Profile selector
    │   │   └── World\              # Streamed additive grid cells (Cell_X_Z.unity)
    │   ├── Scripts\                # Partitioned by .asmdef assemblies (see §2)
    │   ├── Settings\URP\           # URP Assets & Renderers (Low, Medium, High)
    │   └── Tests\                  # EditMode & PlayMode test assemblies
    ├── Packages\                   # Managed strictly via unity-package-management
    └── ProjectSettings\            # Single-writer locked to GAME_ARCHITECT / DIRECTOR
```

---

## 2. Modular Assembly Definition (`.asmdef`) Architecture

To prevent circular dependencies and keep C# compile times fast on a 4th-gen Core i5, all runtime and editor code is split into strict assemblies:

| Assembly | Dependencies | Responsibility |
|---|---|---|
| `Studio.Core` | (None — Leaf) | Event channels (`ScriptableObject`), Object Pooling, Service Locator / Boot, Math/Geometry utilities, Quality Profile data contracts. |
| `Studio.Persistence` | `Studio.Core` | Crash-safe atomic JSON save/load (`.tmp` + `.bak`), save versioning & migrations, settings serialization. |
| `Studio.WorldStreaming` | `Studio.Core`, `Unity.Addressables`, `Unity.ResourceManager` | Grid cell coordinate math, async additive scene loading/unloading, occlusion/distance activation, player-position hysteresis. |
| `Studio.Audio` | `Studio.Core` | AudioMixer controller, dB slider math, pooled 3D audio emitter, adaptive music state machine, voice ducking. |
| `Studio.Input` | `Studio.Core`, `Unity.InputSystem` | Action map switching (`Player` / `UI`), input buffering, deadzones, rebinding persistence. |
| `Studio.Gameplay` | `Studio.Core`, `Studio.Input`, `Studio.Audio`, `Studio.Persistence`, `Unity.Cinemachine` | Player controller, camera rig, interaction, combat, inventory, progression. |
| `Studio.AI` | `Studio.Core`, `Unity.AI.Navigation` | 3-tier AI LOD manager, Behavior Tree / Utility runner, staggered perception raycasts, NPC schedules, traffic splines. |
| `Studio.Narrative` | `Studio.Core`, `Studio.Persistence` | Dialogue graph runner, localization key resolver, quest state machine. |
| `Studio.UI` | `Studio.Core`, `Studio.Input`, `Studio.Persistence` | Screen stack (Title, HUD, Pause, Settings, Inventory, Dialogue), gamepad focus manager, event-driven HUD bindings. |
| `Studio.Performance` | `Studio.Core`, `Studio.WorldStreaming`, `Studio.AI` | `ProfilerRecorder` telemetry overlay, dynamic budget enforcement, quality tier applier (`LOW`/`MEDIUM`/`HIGH`). |
| `Studio.Editor` | All runtime assemblies (Editor-only) | Asset validators, scene cell builders, automated build scripts (`BuildPipeline`), LOD/material checkers. |

**Hard Rule:** `Studio.Gameplay`, `Studio.AI`, `Studio.Narrative`, and `Studio.UI` **never** directly reference each other's concrete classes—they communicate through `Studio.Core` ScriptableObject event channels and interfaces.

---

## 3. Approved Core UPM Packages

| Package ID | Purpose | Notes |
|---|---|---|
| `com.unity.render-pipelines.universal` | URP rendering, Volume framework, Shader Graph | Installed by `3D URP` template. |
| `com.unity.inputsystem` | Modern input actions, gamepad + KBM rebinding | Set `Active Input Handling = Input System Package (New)`. |
| `com.unity.cinemachine` | Smooth third/first-person camera rigs & impulse shake | Core camera system. |
| `com.unity.ai.navigation` | Component-based `NavMeshSurface`, `NavMeshAgent`, `NavMeshLink` | Replaces legacy Bake window. |
| `com.unity.addressables` | Memory-safe async world cell, audio, and asset streaming | Essential for 16 GB RAM + shared iGPU memory ceiling. |
| `com.unity.localization` | String & Asset tables for dialogue/UI | Added before authoring narrative strings. |
| `com.unity.pipeline` | Agent CLI/RPC control (`unity command`, `test`, `capture`) | Dev/Editor tooling only; stripped from release builds. |

---

## 4. Core Architectural Systems

### 4.1 Open-World Streaming & Memory Model
- **Grid Cell Partitioning:** World divided into uniform square cells (e.g., `128m x 128m` or `256m x 256m`, finalized during Stage 2 greybox profiling).
- **3-Ring Loading Radius (Configurable per Profile):**
  - *Active Ring (Loaded + Active):* Player's cell + immediate neighbors (3x3 on `LOW`, 5x5 on `MEDIUM`/`HIGH`).
  - *Impostor / HLOD Horizon Ring:* Lightweight merged proxy meshes + low-res textures representing distant landmarks/terrain silhouettes at near-zero draw-call cost.
  - *Unloaded Zone:* Fully released via `Addressables.UnloadSceneAsync` + scheduled `Resources.UnloadUnusedAssets()` only at safe transition boundaries (never mid-combat).

### 4.2 Quality Profile Runtime Architecture (`LOW` / `MEDIUM` / `HIGH`)
A single `GraphicsProfileController` applies coordinated settings when the user changes quality or launches on auto-detected hardware:
1. Switches `QualitySettings.SetQualityLevel(tierIndex, applyExpensiveChanges: true)` -> swaps the active URP Asset (`URP_Low`, `URP_Medium`, `URP_High`).
2. Updates `QualitySettings.globalTextureMipmapLimit` (`2` for LOW / quarter-res or `1` for half-res, `1` for MEDIUM, `0` for HIGH).
3. Updates `QualitySettings.lodBias` and `QualitySettings.maximumLODLevel`.
4. Broadcasts `OnQualityProfileChanged(QualityTier)` via `Studio.Core` event channel so `WorldStreaming`, `NPC_AI_SPECIALIST` density caps, VFX particle caps, and foliage draw distances adjust immediately.

### 4.3 Persistence & Crash-Safe Save System
- **Format:** Versioned JSON (`{ "version": 1, "timestampUtc": "...", ... }`) stored in `Application.persistentDataPath/Saves/`.
- **Atomic Write Sequence:** Write `slot_N.json.tmp` -> flush -> copy existing `slot_N.json` to `slot_N.json.bak` -> atomic move/replace `slot_N.json.tmp` -> `slot_N.json`.
- **Serialized Scope:** Player transform & cell ID, inventory item IDs + quantities, quest graph state dictionary, NPC schedule/world flags, user graphics/audio/rebind preferences (separate `settings.json`).

### 4.4 Deterministic Pooling & Zero-GC Hot Loops
- Global `PoolManager` in `Studio.Core` pre-warms projectiles, VFX bursts, audio emitters, AI agents, and UI floating widgets during scene load.
- **Forbidden in `Update()` / `FixedUpdate()`:** `Instantiate`, `Destroy`, `GetComponent` (cache in `Awake`), LINQ allocations, string concatenation, `Camera.main` lookups, and `FindObjectOfType`.
