# Stage 3 Prototype Implementation Plan — Alderport Vertical Slice

**Owners:** `DIRECTOR`, `GAME_DESIGNER`, `PROGRAMMER`, `WORLD_DESIGNER`  
**Project Root:** `UnityProject/ProjectIronwood`  
**Story Context:** *The Ledger of Alderport* (1947 — Frankie Marchetti)

---

## 1. Vertical Slice Scope (Strictly Bounded)

This prototype validates that all foundational gameplay, vehicle, economy, mission, NPC, audio, UI, and save/load systems integrate cleanly in Unity 6 URP without building the full three-town world yet.

### Vertical Slice Area ("Alderport Pier 4 Block")
- **Historical Street:** 120m brick-lined waterfront street (*Mercer Quay*) with sidewalks, streetlamps, bollards, and harbor barrier.
- **Building Exterior + Accessible Interior:** *Marchetti Motors & Dockside Diner* (modular ProBuilder exterior with awning/signage + walkable interior counter/doorway).
- **First-Person Player:** Frankie Marchetti (`CharacterController`, walk/jog/sprint/crouch/jump, stamina, `IInteractable` raycast, HUD).
- **Interactive NPC:** *Sal's Dock Foreman — Lou "Knuckles" Moretti* (standing outside/by the diner; `IInteractable` dialogue trigger).
- **Vintage Vehicle:** *1947 Mercer Six Sedan* (enter/exit `[E]`, smooth seat transition, first-person cockpit with steering wheel + speedometer, `WheelCollider` drive physics, headlights `[L]`, horn `[H]`).
- **Shop Interaction:** *Diner / Auto Counter* (`IInteractable` shop UI allowing purchases like *Hot Coffee* `$2` or *Engine Tune Kit* `$25`, deducting wallet balance).
- **Opening Mission ("First Run for Bellini"):**
  1. Talk to **Lou Moretti** at Mercer Quay to activate the job.
  2. Enter the **1947 Mercer Six** and drive to the **Pier 4 Cargo Drop** marker.
  3. Pick up the **Harbor Manifest Parcel** (`IInteractable`) and deliver it back to Lou.
  4. Receive **$50.00** reward -> purchase supplies at the Shop -> Save (`F5` / Pause Menu) & Reload (`F9` / Load) verifying state persistence.

---

## 2. Modular Assembly & Agent Ownership Plan

| Module (`.asmdef`) | Lead Agent | Core Types Implemented in Stage 3 |
|---|---|---|
| `ProjectIronwood.Core` | `GAME_ARCHITECT` | `IInteractable`, `GameEvents`, `ObjectPool<T>`, `ServiceLocator` |
| `ProjectIronwood.Input` | `PROGRAMMER` | `InputReader` (Input System `OnFoot` / `Vehicle` / `UI` maps, sensitivity config) |
| `ProjectIronwood.Player` | `PROGRAMMER`, `ANIMATION_SPECIALIST` | `FirstPersonController`, `FirstPersonCameraRig`, `PlayerInteractor`, `PlayerVitals` |
| `ProjectIronwood.Vehicles` | `PROGRAMMER`, `ANIMATION_SPECIALIST` | `VintageVehicleController`, `VehicleSeatInteractable`, `VehicleCockpitRig` |
| `ProjectIronwood.Economy` | `PROGRAMMER`, `GAME_DESIGNER` | `PlayerWallet`, `ShopCatalogSO`, `ShopInteractable` |
| `ProjectIronwood.AI` | `NPC_AI_SPECIALIST` | `NpcInteractable`, `NpcLookAtIdle`, `NpcPopulationCap` |
| `ProjectIronwood.Narrative` | `STORY_SPECIALIST`, `PROGRAMMER` | `MissionDefinitionSO`, `MissionManager`, `SimpleDialogueController` |
| `ProjectIronwood.Persistence` | `PROGRAMMER` | `SaveSystem` (versioned JSON + `.tmp`/`.bak` validation) |
| `ProjectIronwood.Audio` | `AUDIO_SPECIALIST` | `AudioBusController` (dB slider math, pooled footstep/engine SFX) |
| `ProjectIronwood.Performance` | `OPTIMIZATION_ENGINEER` | `GraphicsProfileManager` (`LOW`/`MEDIUM`/`HIGH`), `RuntimeTelemetryOverlay` (`ProfilerRecorder`) |
| `ProjectIronwood.UI` | `PROGRAMMER` | `SliceHudController` (reticle, prompt, money, stamina, mission, shop, pause/save) |
| `ProjectIronwood.Editor` | `GAME_ARCHITECT`, `GRAPHICS_SPECIALIST`, `WORLD_DESIGNER` | `VerticalSliceSceneBuilder`, `GraphicsProfileBuilder`, `ProjectBuildScript` |
| `ProjectIronwood.Tests.EditMode` & `PlayMode` | `QA_ENGINEER` | Automated unit & integration tests verifying all 12 Stage 3 acceptance criteria |
