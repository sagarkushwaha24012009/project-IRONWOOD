# Unity 6 Technical Architecture

**Owner:** `GAME_ARCHITECT`  
**Engine:** Unity 6.3 LTS (`6000.3`)  
**Render Pipeline:** Universal Render Pipeline (URP — Forward Path)

---

## 1. Render Pipeline Recommendation: Why URP Forward?

| Pipeline Option | DX11 iGPU (Intel HD 4400/4600) | Scalability (`LOW`->`HIGH`) | Verdict |
|---|---|---|---|
| **URP (Forward Renderer)** | **Fully Supported** (DX11 SM 5.0, SRP Batcher, low bandwidth) | Excellent (`URP_Low` / `Med` / `High` assets) | **SELECTED.** Optimal balance of semi-realistic PBR quality and low-end compatibility. |
| **URP (Deferred Renderer)** | Poor on iGPUs (heavy G-buffer memory bandwidth & MSAA loss) | Moderate | Rejected for `LOW`/`MEDIUM`; Forward supports cheaper MSAA/FXAA and lower VRAM bandwidth. |
| **HDRP** | **Unsupported / Unplayable** (SM 5.0/DX12 targets dedicated GPUs) | High-end only | **Rejected.** Violates mandatory low-end PC requirement. |
| **Built-In Render Pipeline** | Supported | Legacy; deprecated trajectory in Unity 6.5+ | **Rejected.** Lacks modern URP Volume/Shader Graph/SRP Batcher workflow. |

---

## 2. Project Folder & Assembly (`.asmdef`) Structure

```text
UnityProject/
├── Assets/
│   ├── Art/
│   │   ├── Characters/          # Mixamo/GLB Humanoid characters & FP_Arms
│   │   ├── Environment/         # ProBuilder prefabs, modular buildings, road kits
│   │   ├── Vehicles/            # 5 vintage chassis + interior dashboards
│   │   ├── Materials/           # Shared PBR trim sheets & URP Lit/SimpleLit mats
│   │   ├── Shaders/             # SRP-Batcher-safe Shader Graph & HLSL
│   │   └── Textures/            # Albedo (sRGB), Normal (Linear), MaskMap (Linear)
│   ├── Audio/
│   │   ├── Mixers/              # MasterAudioMixer (Music/MusicDuck/SFX/Ambience/UI/Voice)
│   │   ├── Radio/               # Streaming 1940s-50s tracks
│   │   └── SFX/                 # Mono 3D footsteps, engines, doors, impacts
│   ├── Data/                    # ScriptableObjects (Items, Vehicles, Quests, AI, Quality)
│   ├── Prefabs/
│   ├── Scenes/
│   │   ├── Boot.unity
│   │   ├── MainMenu.unity
│   │   ├── Interiors/           # Streamed interior sub-scenes
│   │   └── World/               # 12x12 Addressable cells (Cell_00_00..Cell_11_11)
│   ├── Scripts/
│   │   ├── Core/                # Studio.Core.asmdef (EventChannels, Pool, Boot, Interfaces)
│   │   ├── Input/               # Studio.Input.asmdef (Player/UI/Vehicle action maps)
│   │   ├── Camera/              # Studio.Camera.asmdef (FP rig, Cinemachine transitions)
│   │   ├── Player/              # Studio.Player.asmdef (CharacterController, stamina, interaction)
│   │   ├── Vehicles/            # Studio.Vehicles.asmdef (WheelCollider, cockpit, traffic)
│   │   ├── AI/                  # Studio.AI.asmdef (3-tier AI LOD, schedules, police heat)
│   │   ├── Economy/             # Studio.Economy.asmdef (Wallet, shops, inventory, garages)
│   │   ├── Narrative/           # Studio.Narrative.asmdef (Missions, checkpoints, dialogue)
│   │   ├── Persistence/         # Studio.Persistence.asmdef (Atomic JSON save/load)
│   │   ├── WorldStreaming/      # Studio.WorldStreaming.asmdef (Addressables grid & HLOD)
│   │   ├── Audio/               # Studio.Audio.asmdef (Mixer dB control, radio, footsteps)
│   │   ├── UI/                  # Studio.UI.asmdef (HUD, Pause, Map, Shop, Settings)
│   │   ├── Performance/         # Studio.Performance.asmdef (Quality tiers, ProfilerRecorder)
│   │   └── Editor/              # Studio.Editor.asmdef (Validators, BuildPipeline scripts)
│   ├── Settings/URP/            # URP_Low.asset, URP_Medium.asset, URP_High.asset + Volumes
│   └── Tests/                   # EditMode/ & PlayMode/ test assemblies
├── Packages/manifest.json
└── ProjectSettings/
```

---

## 3. Core System Architectures (Modular & Zero-Cycle)

| System | Technical Design |
|---|---|
| **Scene & World Streaming** | `Boot.unity` stays persistent (`Core`, `Persistence`, `Audio`, `UI`, `WorldStreamer`). `WorldStreamer` tracks player cell `(x,z)` with hysteresis (`20m` buffer) and streams `200m × 200m` Addressable cells (`3×3` on `LOW`, `5×5` on `MED/HIGH`). |
| **Input System** | `com.unity.inputsystem` (`Active Input Handling = 1`). Three Action Maps in `InputSystem_Actions.inputactions`: `OnFoot`, `Vehicle`, `UI`. Dynamic rebinding saved to `settings.json`. |
| **Camera System** | Single `MainCamera` + `CinemachineBrain`. Priority switching between `CM_FirstPersonFoot`, `CM_FirstPersonVehicle`, and optional `CM_StoryCutscene`. |
| **Player & Interaction** | `CharacterController` + `InteractionDetector` (`Physics.Raycast` against `Interactable` layer) invoking `IInteractable` (`DoorInteractable`, `VehicleDoorInteractable`, `ShopCounterInteractable`, `NpcInteractable`). |
| **Vehicle Framework** | `VehicleController` (`Rigidbody` + 4 `WheelCollider`s + `AntiRollBar` + `CockpitDashboardUpdater`) + lightweight `TrafficAgent` spline follower (`Unity.Splines`) sharing visual chassis prefabs with stripped physics for AI traffic. |
| **NPC Architecture** | `NpcPopulationDirector` manages `ScheduleRecord`s across towns, promotes/demotes NPCs across **Tier 0 / Tier 1 / Tier 2**, and integrates `PoliceHeatDirector` (3-level wanted state). |
| **Mission & Economy** | `MissionGraphRunner` loads `MissionAsset` (`ScriptableObject` steps + checkpoint snapshots). `WalletService` + `InventoryService` + `ShopCatalogSO` handle currency, food, fuel, repairs, clothes, and pawn items. |
| **Save / Load** | `SaveManager` serializes `SaveGameData` (`version: 1`) as JSON via atomic `.tmp` -> `.bak` -> `.json` replace in `Application.persistentDataPath/Saves/`. |
| **UI & Localization** | `UI Toolkit` or `uGUI` (`1920×1080` Scale With Screen Size, Match `0.5` / Expand) structured as a Screen Stack (`HUD` <- `Pause` <- `Settings` / `Shop` / `Dialogue`), 100% gamepad navigable and driven by `Studio.Core` event channels. |
| **Graphics Settings** | `QualityProfileController` swaps `QualitySettings` level (`LOW`/`MEDIUM`/`HIGH`), `globalTextureMipmapLimit`, `lodBias`, and fires `OnQualityTierChanged` to scale NPCs, particles, and streaming ring. |

---

## 4. Minimal Approved UPM Package List
- `com.unity.render-pipelines.universal` (Rendering & Volume post-processing)
- `com.unity.inputsystem` (Input & rebinding)
- `com.unity.cinemachine` (First-person & transition cameras)
- `com.unity.ai.navigation` (`NavMeshSurface` & `NavMeshAgent`)
- `com.unity.addressables` (World cell & audio/asset streaming)
- `com.unity.probuilder` (Blender-free modular architecture & interiors)
- `com.unity.splines` (Roads, sidewalks, traffic paths)
- `com.unity.cloud.gltfast` (Importing `.glb`/`.gltf` assets from `img2threejs` & web AI/CC0 tools)
- `com.unity.localization` (Dialogue & UI string tables)
- `com.unity.pipeline` (Dev/Editor automation only)
