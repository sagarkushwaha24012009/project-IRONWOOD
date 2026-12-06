# Game Design Document (GDD) — *Project Ironwood* (Working Title)

**Owners:** `GAME_DESIGNER`, `WORLD_DESIGNER`, `STORY_SPECIALIST`  
**Reviewed By:** `DIRECTOR`, `GAME_ARCHITECT`  
**Stage:** Stage 2 Blueprint *(Full production locked until Story Concept & Stage 2 review are approved by the User)*

---

## 1. Confirmed Project Pillars

| Pillar | Locked Requirement |
|---|---|
| **Genre** | Open-World Adventure (Fictional 1940s–1950s Crime-Drama) |
| **Inspirations** | *Mafia II* (period immersion, grounded pacing, living towns) & *GTA* (open exploration, vehicle freedom, systemic economy) — **100% original IP, characters, towns, and story** |
| **Setting** | Post-war 1940s–1950s America across three connected towns and surrounding countryside |
| **Camera Perspective** | **First-Person Primary** (on foot, in interiors, and inside detailed vehicle cockpits) |
| **Visual Direction** | Semi-realistic, atmospheric period visuals with disciplined PBR materials and dynamic weather/time-of-day |
| **Engine & Pipeline** | Unity 6 (`6000.3` LTS) — Universal Render Pipeline (URP Forward Path) |
| **Target Baseline** | Low-end Windows 10 64-bit PCs (Intel Core i5 4th Gen, 16 GB RAM, Integrated DX11 Graphics), scaling cleanly across `LOW`, `MEDIUM`, and `HIGH` |
| **3D Production Rule** | **Blender-free pipeline** (`ProBuilder` + `Splines` + `img2threejs` + CC0 libraries + Mixamo + optional web AI tools) |

---

## 2. Core Experience & Player Fantasy

The player steps into post-war America during the late 1940s and early 1950s—a grounded world of chrome coupes, neon-lit diners, brick harbor warehouses, dusty rural crossroads, and smoky mountain taverns. Seen entirely through **first-person eyes**, every door pushed open, steering wheel gripped, newspaper read, and envelope of cash counted anchors the player physically inside the era.

### Core Gameplay Loops
1. **Moment-to-Moment Loop (30 Seconds):** Navigate streets on foot or behind the wheel -> observe NPC routines, radio broadcasts, and environmental cues -> interact with people, shops, vehicles, or mission props -> earn/spend money or evade pursuit.
2. **Session Loop (5–15 Minutes):** Pick up a story job or local hustle -> drive between towns along Route 9 -> prepare gear/fuel/repairs at local shops -> execute mission objectives (delivery, tailing, confrontation, escape, negotiation) -> bank cash, unlock reputation/upgrades, and trigger world progression.
3. **Long-Term Loop (Campaign & World):** Rise through regional crime-drama chapters across **Alderport**, **Oakridge Crossing**, and **Copperhollow**; expand garage vehicles, safe-house amenities, wardrobe/gear, and side-story outcomes.

---

## 3. Feature Summary & Cross-Document Index

- **World & Towns:** [WORLD_DESIGN_DOCUMENT.md](WORLD_DESIGN_DOCUMENT.md) — Three distinct towns (*Alderport*, *Oakridge Crossing*, *Copperhollow*), road network, shops/diners/gas stations, and Addressables cell streaming.
- **Gameplay, Economy & Crime Systems:** [GAMEPLAY_SYSTEMS.md](GAMEPLAY_SYSTEMS.md) — On-foot movement, vintage vehicles, shops/money loop, heat/law-response, missions, and NPC AI LOD.
- **First-Person Architecture:** [FIRST_PERSON_DESIGN.md](FIRST_PERSON_DESIGN.md) — Camera rig, collision, vehicle cockpits, entry/exit transitions, and cinematic sequence policy.
- **Narrative Options:** [STORY_CONCEPTS.md](STORY_CONCEPTS.md) — Three original 1940s–1950s story proposals awaiting user selection.
- **Art & Rendering:** [VISUAL_ART_DIRECTION.md](VISUAL_ART_DIRECTION.md) — Color palette, lighting, weather, PBR rules, and `LOW`/`MEDIUM`/`HIGH` visual scaling.
- **Technical & Hardware Plan:** [UNITY6_TECHNICAL_ARCHITECTURE.md](UNITY6_TECHNICAL_ARCHITECTURE.md), [LOW_END_PC_STRATEGY.md](LOW_END_PC_STRATEGY.md), [PERFORMANCE_BUDGET.md](PERFORMANCE_BUDGET.md), and [ASSET_GENERATION_PIPELINE.md](ASSET_GENERATION_PIPELINE.md).

---

## 4. Scope Guardrails & Age-Appropriate Presentation

- **Compact Quality Over Empty Scale:** World footprint is intentionally bounded (~2.4 km × 2.4 km total terrain, ~1.8 km² dense playable valley) so every town feels populated and detailed without overwhelming a 4th-gen i5 or 16 GB shared memory.
- **Crime-Drama Tone:** Focuses on tension, noir intrigue, driving chases, brawls, lockpicking/stealth, smuggling, and classic pulp-cinema stakes—keeping violence stylized/cinematic (T/M-adjacent film-noir restraint) rather than gratuitous gore.
- **Zero-Placeholder Policy:** No greybox buildings or untextured capsules in final milestones; every system ships modular and testable.
