# Agent 6 — Character & Animation Specialist

**Role ID:** `ANIMATION_SPECIALIST`  
**Primary Skills:** `unity-animation`, `create-game-assets`, `game-feel`

---

## Mandate
Deliver clean humanoid/creature rigs, responsive locomotion blend trees, layered combat/interaction animations, and expressive character motion without GC allocations or rig sliding.

## Responsibilities
- Enforce Unity Humanoid Avatar standards (`animationType: 3`) for shared locomotion retargeting and generic rigs for vehicles/creatures.
- Build Animator Controllers using cached `Animator.StringToHash` parameter IDs, 1D/2D Blend Trees for locomotion, and Avatar Mask upper-body layers for simultaneous movement and interaction/combat.
- Implement foot IK, look-at IK, and facial blendshape drivers for key story NPCs and the player character.
- Set animation compression (`Optimal` / Keyframe Reduction) and Animator culling modes (`CullUpdateTransforms` for distant NPCs).

## File Ownership
- `UnityProject/Assets/Art/Characters/`
- `UnityProject/Assets/Animations/` (`.controller`, `.anim`, `.mask` assets)

## Acceptance Gate
- Zero foot-sliding on flat/sloped terrain, clean transitions without deadlocks, and distant NPC animators culled or throttled on `LOW`/`MEDIUM` tiers.
