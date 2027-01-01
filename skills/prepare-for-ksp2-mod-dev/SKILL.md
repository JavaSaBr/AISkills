---
name: prepare-for-ksp2-mod-dev
description: Prepare a Kerbal Space Program 2 mod repo for development and analyze its architecture, dependencies, and change risks before implementation.
---

# Prepare for KSP2 mod development

Use this skill when you need to onboard into a KSP2 mod repository, set up a working local environment, and identify where to implement or debug a change safely.

## 1) Confirm scope and baseline

- Identify the user goal (bug fix, feature, balance change, compatibility update).
- Note platform constraints (Linux, Windows, CI runner, game build).
- Capture the current repository state (`git status`, branch, uncommitted changes).

## 2) Establish toolchain requirements

- Read `ProjectSettings/ProjectVersion.txt` to pin the required Unity Editor version.
- Read `Packages/manifest.json` to identify SDK and package dependencies (for example `ksp2redux.sdk`).
- Verify required local tools:
  - Unity Hub + matching Unity Editor version
  - .NET SDK (for local CLI build checks once project files exist)
  - Git / GitHub CLI
  - Optional: `pwsh` if release scripts use PowerShell

### Linux machine setup notes

- Prefer package-manager installs over manual binaries so updates remain manageable.
- Install Unity Hub (and use its CLI flow to install the exact Unity Editor version required by the repo):
  - https://docs.unity.com/en-us/hub/install-hub-linux
- Install .NET from Microsoft’s official Ubuntu instructions:
  - https://learn.microsoft.com/en-us/dotnet/core/install/linux-ubuntu-install?tabs=dotnet11&pivots=os-linux-ubuntu-2604
- Verify installation with:
  - `dotnet --info`
  - `dotnet --list-sdks`
- Verify Unity Hub/CLI installation with:
  - `unityhub --version`
  - `unity --version`
  - `unity editors`
- Confirm the Unity version from `ProjectSettings/ProjectVersion.txt` appears in `unity editors` output before starting work.
- If the repo does not pin an SDK with `global.json`, use a current LTS SDK by default and add side-by-side SDKs only when tooling compatibility requires them.

### Linux + Redux setup troubleshooting notes

- When importing KSP2 into the editor, expect a two-phase setup (`import` then `pipeline`) and track it via `redux-setup-status.txt`.
- If setup loops or stalls, check `Logs/Editor.log` for the current import step and exception.
- Common blockers and fixes:
  - **Stale game path** in `Assets/ThunderKitSettings/ThunderKitSettings.asset` (often a Windows path): set `GamePath` to your local KSP2 install directory.
  - **Editor/player version mismatch** (for example editor `6000.6.0` vs game player `6000.6.8`): install/use a matching Unity editor patch version before continuing.
  - **Windows-only import step on Linux** (`Get Bitness`): disable that importer when it throws OS compatibility errors.
- Keep any local, machine-specific setup edits isolated and review them before commit.

## 3) Prepare project files for code tooling

- Open the project in the required Unity version once.
- Ensure Unity generates `.csproj` files from `.asmdef` definitions.
- If `dotnet build` fails due to missing `.csproj`, treat it as an environment setup blocker, not a code error.
- If setup requires it, run the Redux automated import in batch mode and verify `redux-setup-status.txt` reaches `done|` before attempting CLI builds.

## 4) Analyze mod structure before changes

Map the code and content layout:

- **Plugin entrypoint**: mod bootstrap, config values, global constants.
- **Gameplay modules**: part modules and data modules controlling simulation logic.
- **Patch layer**: Lua/definition patches that inject resources, modules, and formulas.
- **UI layer**: monitor/planner controllers, entry rendering, countdown formatting.
- **Localization**: notification and UI text keys.

Produce a quick dependency map:

1. Config value -> runtime logic usage
2. Resource constants -> converter formulas -> consumption/output execution
3. Simulation state -> UI projections/notifications

## 5) Validate behavior assumptions

Before editing, verify units and formulas:

- Per-day vs per-second rates
- Crew scaling and multipliers
- Acceptance thresholds (formula-level vs per-resource)
- Recycler offsets and zero/negative net-consumption cases
- Container semantics (stored, capacity, free capacity)

Flag likely fault patterns:

- Division by zero in remaining-time calculations
- Using total capacity instead of remaining capacity
- Threshold checks against wrong source
- Duplicated/unused mapping logic that can desync behavior

## 6) Plan and execute minimal safe change

- Limit edits to directly affected files and coupled call sites.
- Keep behavior-compatible naming and patterns already used in the repo.
- Remove dead code only when clearly tied to the fix.
- Avoid broad refactors during bug-only tasks.

## 7) Verify and report

- Run the smallest relevant validation (targeted build/check/tests).
- If tooling is unavailable, state the exact blocker and what is needed next.
- Summarize:
  - what changed
  - why it fixes the issue
  - what was validated
  - any remaining risk or follow-up checks in Unity/game runtime

