# Automated Testing & QA Harness (`Tests/`)

All Unity C# unit and integration tests will live in `UnityProject/Assets/Tests/` split into:
- `EditMode/` — Pure logic tests (streaming grid math, save migration, dialogue graph dead-end checks, inventory math, `.meta`/GUID checks).
- `PlayMode/` — Scene/component integration tests (player movement, collision layers, Addressables cell load/unload, save/load round-trips, quality tier switching).

### Verification Commands (Run on `UnityProject/` via `QA_ENGINEER`)
1. `python <skill>/scripts/check_unity_project.py UnityProject --json`
2. `unity command console status --project-path UnityProject`
3. `unity command test run --project-path UnityProject --mode all --async-tests true`
4. `python <skill>/scripts/check_unity_build_size.py UnityProject --platform Standalone --max-texture-size 2048`
