# Standalone Builds (`Builds/`)

Versioned Windows x64 (`StandaloneWindows64`) builds generated via `BuildPipeline.BuildPlayer` or `unity build`:
- `Dev_LowEnd_Profile/` — Development build with Profiler enabled for Intel Core i5 4th Gen / iGPU telemetry.
- `Release_RC/` — Release Candidate builds (Mono or IL2CPP) verified for size, zero console errors, and `LOW`/`MEDIUM`/`HIGH` runtime switching.

> Never commit `Builds/` binaries to Git; track build metadata and `BuildReport` summaries in `Reports/`.
