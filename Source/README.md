# Source Architecture Mapping (`Source/`)

In Unity 6.3 LTS, all compiled C# source lives inside `UnityProject/Assets/Scripts/` organized by `.asmdef` assemblies as defined in [TECHNICAL_ARCHITECTURE.md](../Documentation/TECHNICAL_ARCHITECTURE.md):

- `Studio.Core`
- `Studio.Persistence`
- `Studio.WorldStreaming`
- `Studio.Audio`
- `Studio.Input`
- `Studio.Gameplay`
- `Studio.AI`
- `Studio.Narrative`
- `Studio.UI`
- `Studio.Performance`
- `Studio.Editor` (Editor-only)

This top-level `Source/` folder is reserved for **external pipeline scripts** (e.g., headless Blender `bpy` cleanup/LOD export scripts and `AgentScripts/` builders run via `unity command script run`).
