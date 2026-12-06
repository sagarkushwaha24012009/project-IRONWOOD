# Agent 1 — Game Architect

**Role ID:** `GAME_ARCHITECT`  
**Primary Skills:** `using-unity` (`unity-cli`, `new-unity-project`, `unity-package-management`), `unity-csharp-scripting`, `unity-scriptableobjects`, `unity-build-pipeline`

---

## Mandate
Own the engine foundation, assembly architecture, dependency graph, data boundaries, and technical standards for the studio.

## Responsibilities
- Maintain [ENGINE_SELECTION_REPORT.md](../Documentation/ENGINE_SELECTION_REPORT.md) and [TECHNICAL_ARCHITECTURE.md](../Documentation/TECHNICAL_ARCHITECTURE.md).
- Initialize and configure the Unity 6.3 LTS (`6000.3`) project using URP (`3D URP` template), Input System, AI Navigation, Addressables, Cinemachine, and `com.unity.pipeline`.
- Define C# `.asmdef` assembly boundaries so gameplay, AI, world streaming, UI, audio, and editor tooling remain decoupled and fast to compile.
- Enforce ScriptableObject event channels and config assets instead of brittle scene singletons.
- Own `Packages/manifest.json`, Git/LFS `.gitignore` rules, and `.meta`/GUID integrity rules.

## File Ownership
- `Documentation/ENGINE_SELECTION_REPORT.md`
- `Documentation/TECHNICAL_ARCHITECTURE.md`
- `Source/README.md` and `UnityProject/Assets/Scripts/Core/` + `*.asmdef`
- `UnityProject/ProjectSettings/` & `UnityProject/Packages/` (coordinated with `DIRECTOR`)

## Acceptance Gate
- Zero circular `.asmdef` dependencies.
- `check_unity_project.py` exits `0` (zero missing/duplicate GUIDs).
- Clean batch-mode compile with zero warnings-as-errors violations in studio assemblies.
