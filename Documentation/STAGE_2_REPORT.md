# Stage 2 Report — Design & Technical Blueprint

**Compiled By:** `DIRECTOR` (integrating Specialist Agents 1–12)  
**Date:** 2026-12-06  
**Stage Status:** **STAGE 2 DOCUMENTATION COMPLETE — AWAITING USER REVIEW & STORY SELECTION**

---

## 1. Executive Summary
Stage 2 has translated your confirmed 1940s–1950s first-person open-world adventure direction into a complete, Blender-free, low-end-PC-first Unity 6 production blueprint. No full game production code or premature oversized maps have been started, all Stage 1 rulebooks remain intact, and no paid tools or Blender installations were triggered.

---

## 2. Deliverable Cross-Reference (11 Stage 2 Documents)

1. **Complete Game Design Document:** [GAME_DESIGN_DOCUMENT.md](GAME_DESIGN_DOCUMENT.md)
2. **World Design Proposal:** [WORLD_DESIGN_DOCUMENT.md](WORLD_DESIGN_DOCUMENT.md) — Compact `2.4 km × 2.4 km` valley (*Alderport*, *Oakridge Crossing*, *Copperhollow*, *Route 9* countryside) partitioned into `12 × 12` Addressable `200m` cells.
3. **Core Gameplay Specifications:** [GAMEPLAY_SYSTEMS.md](GAMEPLAY_SYSTEMS.md) — On-foot `CharacterController`, 5 vintage vehicles (`WheelCollider` + non-deforming modular damage), shops/money/economy loop, 3-tier NPC AI LOD, 3-level police heat, and period radio/audio design.
4. **First-Person Architecture:** [FIRST_PERSON_DESIGN.md](FIRST_PERSON_DESIGN.md) — Cinemachine 3 eye-rig, `FP_Arms` viewmodel, comfort/FOV/head-bob sliders, detailed 1940s vehicle cockpits, door entry/exit transitions, and optional cutscene framing evaluation.
5. **Three Original Story Concepts:** [STORY_CONCEPTS.md](STORY_CONCEPTS.md) — *Concept A: "The Ledger of Alderport"*, *Concept B: "Ashes on Route 9"*, *Concept C: "Chrome & Contraband"*.
6. **Visual Art Direction:** [VISUAL_ART_DIRECTION.md](VISUAL_ART_DIRECTION.md) — Semi-realistic 5-role period palette, PBR roughness rules, cheap DX11 alternatives (baked GI + Light Probes, analytic height fog, blob/cascade scaling), and `LOW`/`MEDIUM`/`HIGH` visual specs.
7. **Unity 6 Technical Architecture:** [UNITY6_TECHNICAL_ARCHITECTURE.md](UNITY6_TECHNICAL_ARCHITECTURE.md) — URP Forward rationale, 14-assembly `.asmdef` layout, Input System, Addressables streaming, atomic JSON save/load, and minimal UPM package list.
8. **Blender-Free Asset Pipeline:** [ASSET_GENERATION_PIPELINE.md](ASSET_GENERATION_PIPELINE.md) — `ProBuilder` + `Splines` + `Poly Haven/ambientCG` (CC0) + `Sketchfab CC0/CC BY` + `img2threejs` v2.0.1 (`Apache-2.0`) + `Adobe Mixamo` (free commercial FBX) + Unity `glTFast` & in-Unity `Mesh LOD` / `UnityMeshSimplifier`, with strict separation of free vs limited-free vs paid cloud AI tools.
9. **Low-End PC Feasibility Assessment:** [LOW_END_PC_STRATEGY.md](LOW_END_PC_STRATEGY.md) — Feasible on Intel Core i5 4th Gen / 16 GB RAM / DX11 iGPU provided strict fill-rate, draw-call, and `3×3` streaming cell discipline is enforced from day one.
10. **Performance Budget Proposal:** [PERFORMANCE_BUDGET.md](PERFORMANCE_BUDGET.md) — Provisional memory (`<= 4.0 GB` RAM on `LOW`), SetPass (`<= 180`), triangle (`<= 350k`), and `0 B` steady-state GC ceilings; concrete FPS targets explicitly withheld until Stage 2/3 hardware profiling.
11. **Stage 2 Report:** This document (`STAGE_2_REPORT.md`).

---

## 3. Technical Risks & Limitations Identified

| Risk | Impact | Mitigation Planned |
|---|---|---|
| **Intel HD 4400/4600 Fill-Rate & Shared RAM** | Heavy transparency, real-time shadows, or high render scale can tank FPS. | URP Forward, `0.8x` render scale on `LOW`, disabled SSAO/SSR, baked lightmaps, strict transparent overdraw limits. |
| **No Local Blender for Custom Mesh Repair** | Downloaded/AI `.glb` meshes may have messy pivots, missing LODs, or bloated embedded textures. | Wrap pivots in Unity Prefab roots, extract/compress textures in Unity, generate LODs via Unity `Mesh LOD` / `UnityMeshSimplifier`, use `ProBuilder` for clean architecture. |
| **Free-Tier Cloud AI Licensing Traps** | Tools like Tripo3D free tier prohibit commercial use or claim IP. | Strictly ban Tripo free tier; rely on `CC0`, `Apache-2.0` (`img2threejs`), `Mixamo`, `Hunyuan3D` (under license cap), or `CC BY 4.0` with manifest logging. |
| **Unity Editor & Hardware Verification Pending** | Exact Unity 6.3 LTS build availability, license status, and real machine iGPU model haven't been probed yet. | Verify `unity.exe` auth/license/editors and run a 1-cell greybox profiler capture before committing full-world production. |

---

## 4. Decisions Requiring User Approval Before Stage 3 / Production

1. **Select Story Concept (Mandatory):** Choose **Concept A** (*The Ledger of Alderport*), **Concept B** (*Ashes on Route 9*), **Concept C** (*Chrome & Contraband*), or request a custom blend.
2. **Cutscene Camera Preference:** Confirm whether brief story chapter intros/outros may use optional Cinemachine cinematic shots (while keeping 99% of gameplay strictly first-person), or if you want **100% unbroken first-person** even in cutscenes.
3. **Unity Project Initialization Approval:** Confirm whether I may run `unity auth status`, `unity license status`, and `unity editors list` outside the sandbox to verify your Unity 6 installation and initialize the clean `UnityProject/` + 1-cell greybox benchmark next.
