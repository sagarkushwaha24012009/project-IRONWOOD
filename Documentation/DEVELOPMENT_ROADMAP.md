# Master Development Roadmap

**Owner:** `DIRECTOR`  
**Tracking Sync:** Paired with [TASK_TRACKER.md](TASK_TRACKER.md) and [DEVELOPMENT_LOG.md](DEVELOPMENT_LOG.md).  
**Rule:** A stage cannot advance until every exit criterion is verified by `QA_ENGINEER` and approved by `DIRECTOR`.

---

## Stage 1 — Pre-Production & Studio Foundation *(CURRENT STAGE)*
- **Lead:** `DIRECTOR`, `GAME_ARCHITECT`
- **Deliverables:**
  - 13 Studio Agent charters (`Agents/`).
  - `SKILLS_AND_TOOLS_REGISTRY.md` & `ENGINE_SELECTION_REPORT.md`.
  - `MASTER_GAME_DEVELOPMENT_RULEBOOK.md`, `TECHNICAL_ARCHITECTURE.md`, `ASSET_STANDARDS.md`, `GRAPHICS_STANDARDS.md`, `PERFORMANCE_TARGETS.md`.
  - `GAME_DESIGN_DOCUMENT.md` (template awaiting user concept selection).
  - `INITIAL_STUDIO_READINESS_REPORT.md`.
- **Exit Gate:** All studio docs verified; user approves game genre, setting, story direction, and gameplay concept; Blender LTS & Unity Editor access confirmed.

## Stage 2 — Visual & Technical Prototyping
- **Lead:** `GAME_DESIGNER`, `GRAPHICS_SPECIALIST`, `ASSET_SPECIALIST`, `GAME_ARCHITECT`
- **Deliverables:**
  - Completed `GAME_DESIGN_DOCUMENT.md` & Art Bible.
  - Initialized Unity 6.3 LTS URP project in `UnityProject/` with `.asmdef` skeleton, Git/LFS, and `com.unity.pipeline`.
  - Concept art + 1–2 hero asset tests through the Image-to-3D -> Blender cleanup -> Unity URP pipeline.
  - 1-cell greybox benchmark scene (`URP_Low`, `URP_Medium`, `URP_High` configured) profiled on the target i5 4th-gen iGPU machine to lock measurable FPS/ms baselines.
- **Exit Gate:** `check_unity_project.py` passes; hero asset meets topology/LOD/UV gates; baseline hardware telemetry recorded in `PERFORMANCE_TARGETS.md`.

## Stage 3 — Core Gameplay
- **Lead:** `PROGRAMMER`, `GAME_DESIGNER`, `ANIMATION_SPECIALIST`
- **Deliverables:**
  - New Input System (`Player` + `UI` maps), player movement/locomotion controller, Cinemachine camera rig.
  - Core interaction, inventory, and primary combat/action mechanics.
  - Complete closed playable greybox loop (`craft-game-floors` Floor 7: verb, goal, pressure, win/lose, restart).
- **Exit Gate:** EditMode & PlayMode tests pass; 0 console errors; playable loop verified in standalone dev build.

## Stage 4 — World Development
- **Lead:** `WORLD_DESIGNER`, `ASSET_SPECIALIST`, `OPTIMIZATION_ENGINEER`
- **Deliverables:**
  - Macro world map, biomes, modular settlement/road kits, key interiors, and landmarks.
  - Addressables grid cell streaming + HLOD horizon impostors + Occlusion Culling bakes.
  - Cross-cell `NavMeshSurface` baking and traversal soft-lock verification.
- **Exit Gate:** Seamless streaming traversal across cells without memory leaks or hitches above budget; zero unreachable regions.

## Stage 5 — Character Production
- **Lead:** `ASSET_SPECIALIST`, `ANIMATION_SPECIALIST`
- **Deliverables:**
  - Production player character + NPC archetypes + vehicles/creatures (with LOD0–LOD3 & clean Humanoid/Generic rigs).
  - Blend tree locomotion, upper-body Avatar Mask layers, IK, and facial blendshapes for story characters.
- **Exit Gate:** Zero placeholder characters in gameplay; zero foot sliding; distant animator culling verified.

## Stage 6 — AI Systems
- **Lead:** `NPC_AI_SPECIALIST`, `QA_ENGINEER`
- **Deliverables:**
  - 3-tier AI LOD manager, daily NPC schedules, dynamic world-event reactions, combat/stealth AI, and ambient traffic/crowds.
  - Profile-driven density scaling (`LOW` / `MEDIUM` / `HIGH`).
- **Exit Gate:** Worst-case crowded area stays within AI CPU budget; zero NavMesh deadlocks or X-ray perception bugs.

## Stage 7 — Story & Missions
- **Lead:** `STORY_SPECIALIST`, `PROGRAMMER`
- **Deliverables:**
  - Main questline, side missions, branching dialogue graphs with localization keys, and faction/relationship tracking.
  - Crash-safe atomic save/load system covering player, world, inventory, and quest states.
- **Exit Gate:** All dialogue graphs pass dead-end checks; save/load round-trip PlayMode tests pass across mission states.

## Stage 8 — Graphics, Audio & UI/UX Polish
- **Lead:** `GRAPHICS_SPECIALIST`, `AUDIO_SPECIALIST`, `PROGRAMMER`
- **Deliverables:**
  - Dynamic weather & time-of-day lighting, water/foliage shaders, ACES color grading, and VFX pooling.
  - Complete AudioMixer (`-24 LUFS`, ducking, adaptive music, surface footsteps).
  - Responsive, gamepad-navigable UI stack (Title, HUD, Pause, Map/Inventory, Settings with live profile switching).
- **Exit Gate:** `craft-game-floors` Visual Scorecard >= 3/5 on all axes across all 3 profiles; zero unrouted `AudioSource`s.

## Stage 9 — Optimization & Scalability Hardening
- **Lead:** `OPTIMIZATION_ENGINEER`, `QA_ENGINEER`
- **Deliverables:**
  - Full `ProfilerRecorder` benchmark sweeps across `LOW`, `MEDIUM`, and `HIGH` on target hardware (including Intel Core i5 4th Gen / iGPU).
  - `unity-build-size` audit, texture/audio compression verification, memory leak soak test (30+ min continuous traversal).
- **Exit Gate:** All measured frame-time, memory, and build-size targets met on standalone Release/Dev builds.

## Stage 10 — QA, Compatibility & Release
- **Lead:** `QA_ENGINEER`, `DIRECTOR`
- **Deliverables:**
  - Full regression pass, soft-lock sweep, compatibility verification, clean standalone Windows x64 build (`Builds/`), and release notes / provenance disclosure.
- **Exit Gate:** Zero P0/P1 bugs, 100% automated tests passing, verified clean build launch, and final Director sign-off.
