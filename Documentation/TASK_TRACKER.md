# Studio Master Task Tracker

**Maintained By:** `DIRECTOR`  
**Legend:** `DONE` | `IN_PROGRESS` | `PENDING` | `BLOCKED`

---

## Stage 1 — Pre-Production & Studio Foundation

| ID | Task | Owner | Status | Verification / Notes |
|---|---|---|---|---|
| S1-01 | Inspect workspace & local tools | `DIRECTOR` | `DONE` | `x:\GAMES` inspected; Git, Python, Node, `unity.exe` located; `blender` missing from PATH. |
| S1-02 | Audit multi-agent & skill capabilities | `DIRECTOR` | `DONE` | Verified `using-unity` (33 skills), `unity-pipeline`, and local `.agents/skills`. |
| S1-03 | Establish Main Director + Agents 1–12 charters | `DIRECTOR` | `DONE` | 13 files created under `Agents/`. |
| S1-04 | Research Image-to-3D & Unity skills (`SKILLS_AND_TOOLS_REGISTRY.md`) | `ASSET_SPECIALIST`, `GAME_ARCHITECT` | `DONE` | Licensing, API keys, and free-tier constraints verified. |
| S1-05 | Author `ENGINE_SELECTION_REPORT.md` | `GAME_ARCHITECT`, `OPTIMIZATION_ENGINEER` | `DONE` | Unity 6.3 LTS URP Forward selected and validated for DX11 iGPU. |
| S1-06 | Author `MASTER_GAME_DEVELOPMENT_RULEBOOK.md` & standards docs | `DIRECTOR`, Leads | `DONE` | Rulebook, Asset, Graphics, Performance, and Architecture docs created. |
| S1-07 | Create `DEVELOPMENT_ROADMAP.md` & `INITIAL_STUDIO_READINESS_REPORT.md` | `DIRECTOR` | `DONE` | Stage 1–10 plan and readiness report completed. |
| S1-08 | **User Decision:** Select game genre, setting, story, & gameplay concept | **User (Executive)** | `DONE` | Confirmed: 1940s-50s America, First-Person Open-World Adventure (Mafia II/GTA style), multi-town, semi-realistic, Unity 6, low-end PC, Blender-free. |
| S1-09 | **User Environment:** Confirm Blender status & Unity CLI auth/license | **User (Executive)** | `IN_PROGRESS` | Blender removed as dependency (not working on PC); Unity CLI auth/license check pending user approval. |

## Stage 2 — Game Design, Technical Blueprint & Prototyping

| ID | Task | Owner | Status | Verification / Notes |
|---|---|---|---|---|
| S2-01 | Author GDD, World Design, Gameplay, First-Person, & 3 Story Concepts | `GAME_DESIGNER`, `WORLD_DESIGNER`, `STORY_SPECIALIST`, `ANIMATION_SPECIALIST` | `DONE` | Created/updated `GAME_DESIGN_DOCUMENT.md`, `WORLD_DESIGN_DOCUMENT.md`, `GAMEPLAY_SYSTEMS.md`, `FIRST_PERSON_DESIGN.md`, `STORY_CONCEPTS.md`. |
| S2-02 | Author Visual Art Direction, Unity 6 Architecture, Blender-Free Asset Pipeline, Low-End Strategy, & Performance Budget | `GRAPHICS_SPECIALIST`, `GAME_ARCHITECT`, `ASSET_SPECIALIST`, `OPTIMIZATION_ENGINEER`, `QA_ENGINEER` | `DONE` | Created `VISUAL_ART_DIRECTION.md`, `UNITY6_TECHNICAL_ARCHITECTURE.md`, `ASSET_GENERATION_PIPELINE.md`, `LOW_END_PC_STRATEGY.md`, `PERFORMANCE_BUDGET.md`, `STAGE_2_REPORT.md`. |
| S2-03 | **User Decision:** Select Story Concept (A/B/C), Cutscene Camera policy, & Unity CLI auth check | **User (Executive)** | `PENDING` | Required before initializing `UnityProject/`. |
| S2-04 | Create Unity 6.3 LTS URP project (`UnityProject/`) + `.asmdef` + `URP_Low/Med/High` + Git | `GAME_ARCHITECT`, `GRAPHICS_SPECIALIST` | `PENDING` | Blocked on S2-03. |
| S2-05 | Test Blender-free asset pipeline (`ProBuilder` + `glTFast` + `img2threejs`/CC0/Mixamo) | `ASSET_SPECIALIST` | `PENDING` | — |
| S2-06 | Build 1-cell greybox benchmark & record i5 4th-gen iGPU telemetry | `OPTIMIZATION_ENGINEER`, `QA_ENGINEER` | `PENDING` | Calibrates concrete FPS targets in `PERFORMANCE_TARGETS.md`. |

## Stages 3–10 — High-Level Milestone Queue

| Stage | Milestone | Status |
|---|---|---|
| Stage 3 | Core Gameplay & Closed Loop | `PENDING` |
| Stage 4 | Open-World Layout & Addressables Streaming | `PENDING` |
| Stage 5 | Production Characters & Animation | `PENDING` |
| Stage 6 | Scalable 3-Tier NPC & World AI | `PENDING` |
| Stage 7 | Story, Quests, Dialogue & Save System | `PENDING` |
| Stage 8 | Graphics, Weather, Audio & UI/UX Polish | `PENDING` |
| Stage 9 | Low/Med/High Profiling & Build Size Optimization | `PENDING` |
| Stage 10 | Full QA Regression & Standalone Windows Release | `PENDING` |
