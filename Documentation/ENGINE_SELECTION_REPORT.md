# Engine Selection Report

**Prepared By:** `GAME_ARCHITECT` & `OPTIMIZATION_ENGINEER`  
**Approved By:** `DIRECTOR`  
**Project Directive:** *"This game will be made in Unity."*  
**Target Baseline Machine:** Intel Core i5 (4th Gen), 16 GB RAM, Integrated Graphics (DX11 / Shader Model 5.0), ~500 GB Storage, Windows 10 64-bit.

---

## 1. Executive Decision

**Selected Engine:** **Unity 6.3 LTS (`6000.3`)** with **Universal Render Pipeline (URP — Forward Rendering Path)**.

This choice aligns with the Studio Executive directive ("This game will be made in Unity") **and** is independently validated by technical hardware analysis: Unity 6.3 LTS URP is the only modern AAA-capable 3D engine among the evaluated candidates that natively supports **DirectX 11 / Shader Model 5.0** on 4th-generation Intel integrated graphics while still scaling upward to modern dedicated GPUs.

---

## 2. Comparative Engine Evaluation

| Criterion | Unity 6.3 LTS (URP) | Unreal Engine 5 (5.8) | Godot 4 (4.7) |
|---|---|---|---|
| **Baseline Hardware Fit (i5 4th Gen + Integrated DX11 GPU)** | **PASS.** Native DirectX 11 (Feature Level 11_0, SM 5.0) support; URP Forward Renderer scales cleanly to low fill-rate & shared memory. | **FAIL.** Core UE5 features (Nanite, Lumen) require DX12 & Shader Model 6. Intel HD 4400/4600 lacks SM6/DX12 support and crashes or yields single-digit FPS. | **PARTIAL / CONSTRAINED.** Forward+ requires Vulkan/D3D12 (unsupported on Intel HD 4400/4600). Must fall back to OpenGL 3.3 Compatibility renderer with reduced 3D/open-world feature parity. |
| **Open-World Support** | Addressables, additive multi-scene streaming, Occlusion Culling, LODGroup, GPU Resident Drawer / Instancing, Jobs + Burst. | World Partition, HLOD, Data Layers (best-in-class on RTX GPUs, unusable on baseline iGPU). | Basic multi-scene loading; lacks mature built-in HLOD / open-world streaming tooling out of the box. |
| **Graphics Scalability (LOW / MED / HIGH)** | **Excellent.** Independent `UniversalRenderPipelineAsset` tiers swap shadow cascades, render scale, MSAA, SSAO, and post-processing per profile. | Scalability groups exist, but baseline overhead of deferred/SM6 pipeline remains too heavy for legacy iGPUs. | Forward+ vs Compatibility is a renderer split rather than seamless tier scaling on DX11 hardware. |
| **AI & Automation Workflows** | **Best Available.** Official Antigravity Unity Plugin (`33` skills), `unity` CLI, and `com.unity.pipeline` live Editor RPC (`script eval`, `test run`, `capture`). | No native Antigravity CLI/RPC bridge installed; heavy C++ UBT compile times on 4-core i5. | Good local CLI (`godot --headless`), strong GDScript skills, weaker 3D open-world toolchain on OpenGL 3.3. |
| **Asset Pipeline** | Native FBX, OBJ, Blend (via export), glTF/GLB (`glTFast`), Texture/Audio per-platform overrides. | FBX / USD / glTF; massive shader & DDC disk footprint against 500 GB storage constraint. | Best-in-class glTF 2.0 import, lightweight footprint. |
| **Licensing (2025–2026)** | **Unity Personal: Free** up to \$200k trailing 12-month revenue/funding (Runtime Fee canceled; splash screen optional in Unity 6). **Pro:** \$2,310/yr/seat above \$200k or for console builds. | **Free** up to \$1M gross product revenue; **5% royalty** above \$1M. | **MIT License (100% Free, 0% royalty).** |
| **Editor Hardware Overhead** | Moderate (~8 GB RAM recommended; responsive C# domain reloads with `.asmdef` partitioning). | Heavy (32 GB RAM & SSD + dedicated DX12 GPU strongly recommended; unviable on 4th-gen i5 iGPU). | Very light (~200 MB binary; fast iteration). |

---

## 3. Why Unity 6.3 LTS + URP Wins (and Trade-Offs Accepted)

### Technical Strengths for This Studio
1. **Hardware Compatibility Guarantee:** URP on DirectX 11 runs on Shader Model 5.0 integrated GPUs (e.g., Intel HD 4400/4600) when configured with the **Forward Renderer**, reduced shadow cascades, disabled SSAO/SSR on `LOW`, and baked/light-probe lighting.
2. **Scalable AAA Ceiling:** The same codebase and scene hierarchy can switch to `HIGH` URP settings (soft cascades, HDR bloom, ACES tonemapping, SSAO, higher LOD bias, denser foliage/NPC caps) on modern dedicated GPUs without maintaining two engines or two renderers.
3. **Storage & Iteration Discipline:** A 500 GB development drive cannot comfortably host multi-hundred-gigabyte UE5 engine symbols, DDC caches, and Megascans libraries. Unity 6.3 LTS + disciplined `.asmdef` assemblies fits cleanly and compiles rapidly on a 4-core Haswell i5.
4. **Autonomous Agent Control:** `unity-cli` + `com.unity.pipeline` allow agents to compile, execute EditMode/PlayMode tests, manipulate scenes/prefabs, and inspect `ProfilerRecorder` stats directly.

### Known Trade-Offs & Mitigations
- **Trade-Off 1 — URP vs HDRP:** HDRP is **explicitly rejected** because it targets high-end DX12/Vulkan hardware and breaks the low-end requirement. *Mitigation:* Achieve AAA atmosphere in URP using disciplined PBR materials, baked GI + Light Probes, height/distance fog, custom Shader Graph effects, and ACES color grading.
- **Trade-Off 2 — Manual Open-World Partitioning:** Unlike UE5 World Partition, Unity URP requires studio-built cell streaming. *Mitigation:* Build a deterministic Grid Cell Streaming Manager backed by **Addressables** and additive scenes (`TECHNICAL_ARCHITECTURE.md`).
- **Trade-Off 3 — Asset Store / Package Bloat:** Third-party Unity packs often ship unoptimized 4K textures and monolithic scripts. *Mitigation:* All assets pass `ASSET_STANDARDS.md` and `unity-build-size` audits before admission.

---

## 4. Engine Lock Policy
Unity 6.3 LTS (`6000.3`) + URP is **locked** for this project. No engine or render-pipeline switch (e.g., URP -> HDRP) may occur without a formal technical justification approved by `DIRECTOR` and the Studio Executive.
