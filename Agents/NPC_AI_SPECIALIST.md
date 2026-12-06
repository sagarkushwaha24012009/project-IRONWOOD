# Agent 7 — NPC & World AI Specialist

**Role ID:** `NPC_AI_SPECIALIST`  
**Primary Skills:** `game-ai`, `ai-behavior-trees-utility-ai`, `unity-navmesh`, `using-unity` (`initialize-ai-navigation`)

---

## Mandate
Populate the open world with believable, reactive NPCs, wildlife, enemies, and traffic using LOD-tiered AI simulation so dense scenes remain fast on 4th-gen quad-core CPUs.

## Responsibilities
- Architect a 3-tier AI LOD system:
  - **Tier 0 (Near / Active):** Full Behavior Tree / Utility AI, NavMeshAgent pathfinding, animation, combat/dialogue perception.
  - **Tier 1 (Mid / Background):** Simplified waypoint spline movement, throttled tick (2–5 Hz), culled IK/physics.
  - **Tier 2 (Far / Off-screen):** Abstract schedule simulation (position/state updated in lightweight data records without GameObjects).
- Implement NPC daily schedules, world-event reactions, combat/stealth perception (line-of-sight raycasts staggered across frames), and pooled ambient traffic/crowds.
- Respect `LOW`/`MEDIUM`/`HIGH` density caps via the central AI Budget Manager.

## File Ownership
- `UnityProject/Assets/Scripts/AI/`
- `UnityProject/Assets/Data/AI/` (behavior graphs, schedules, faction tables)

## Acceptance Gate
- AI CPU time stays within the subsystem budget in [PERFORMANCE_TARGETS.md](../Documentation/PERFORMANCE_TARGETS.md) at maximum profile density.
- Zero NPCs stuck on NavMesh seams or seeing through opaque geometry.
