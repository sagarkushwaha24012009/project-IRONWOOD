# Studio Raw Assets & DCC Staging (`Assets/`)

This directory holds **editable source files** that do not ship raw into the Unity runtime build:
- `RawSource/Concepts/` — Concept art and orthographic turnarounds (`image-generator`).
- `RawSource/3D_Generated/` — Raw Image-to-3D outputs (TripoSR / TripoSG / Meshy) prior to cleanup.
- `RawSource/Blender/` — Master `.blend` files with full modifiers, high-poly sculpts, and rig controls.
- `RawSource/Audio/` — Uncompressed `.wav` master stems prior to Unity Vorbis/ADPCM compression.
- `RawSource/ASSET_MANIFEST.json` — Mandatory provenance, license, LOD, and QA check registry.

> **Unity Runtime Assets:** Once validated against [ASSET_STANDARDS.md](../Documentation/ASSET_STANDARDS.md), exported `.fbx`/`.glb`, `.png`/`.tga` textures, and audio files are imported into `UnityProject/Assets/Art/` and `UnityProject/Assets/Audio/`.
