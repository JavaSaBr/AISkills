---
name: prepare-for-ksp2-mod-dev
description: Prepare a Kerbal Space Program 2 mod repo for development and analyze its architecture, dependencies, and change risks before implementation.
---

# Prepare for KSP2 mod development

Use this skill when you need to onboard into a KSP2 mod repository, set up a working local environment, and identify where to implement or debug a change safely.

## 0) Create AGENTS.md first (mandatory for new mods)

- For any new mod repo, create a root `AGENTS.md` before deep work.
- Keep it short and practical so future context refreshes are fast.
- Include at minimum:
  - Unity version + SDK snapshot currently in use
  - top-level project layout (code, definitions, pipelines, utilities, logs)
  - canonical build/deploy command(s) and expected artifact path
  - known platform-specific hooks/workarounds (especially Linux/headless)
  - release/version bump touchpoints (all files that must stay in sync)
- Keep file paths mod-agnostic with placeholders where possible (for example `Assets/<ModName>/...`) and add concrete examples when helpful.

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
- Install Visual Studio Code (or another supported IDE) and wire it into Unity:
  - Install VS Code on Linux (for example `sudo snap install code --classic`).
  - Install Unity IDE integration package for your editor (for VS Code: `com.unity.ide.vscode`).
  - In Unity: `Edit -> Preferences -> External Tools`, set External Script Editor to VS Code (example path: `/snap/bin/code`).
  - Regenerate project files, then run `Assets -> Open C# Project` once.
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

### Progress checklist (validated in practice)

- Tooling verification:
  - Unity Hub/CLI detected and usable.
  - Required Unity editor patch installed (example: `6000.6.8f1`).
  - .NET SDK detected (`dotnet --list-sdks`).
- Redux setup verification:
  - Automated setup reaches `redux-setup-status.txt = done|`.
  - If compile errors mention missing editor APIs from game assemblies, check SDK snapshot compatibility and update `ksp2redux.sdk` to a matching published snapshot when needed.
- Build verification expectations:
  - A successful Unity batch open/compile does **not** guarantee `.csproj` generation.
  - `dotnet build <solution>.sln` requires generated `.csproj` files; if missing, open in Unity GUI and generate IDE project files first.
  - On first run in a new editor patch, accept Unity software terms once in GUI to avoid headless startup blockers.

### Issue -> resolution quick reference

- **`dotnet` missing on Linux**
  - Install .NET SDK from Microsoft Ubuntu docs, then verify with `dotnet --list-sdks`.
- **Missing `.csproj` files / no buildable solution from CLI**
  - Install and configure an IDE in Unity (for example VS Code + `com.unity.ide.vscode`), set External Script Editor, regenerate project files, then use generated `.csproj` builds.
- **KSP2/Redux API compile mismatches after game/editor update**
  - Align `ksp2redux.sdk` with a newer published snapshot compatible with the imported game data (example migration: `0.2.9-26w44a` -> `0.2.9-26w47a`).
- **Redux import loop with Windows-only steps on Linux**
  - Disable the failing importer step (for example `Get Bitness`) and rerun setup.
- **ThunderKit path errors using Windows paths on Linux**
  - Fix machine-specific paths (for example `GamePath`) and replace Windows separators in manifest staging paths where needed.
- **Deploy pipeline appears stuck in headless mode**
  - Prefer a dedicated batch runner script to execute deploy deterministically:
    - For example: `Assets/Utilities/Editor/RunDeployPipeline.cs`
    - Run with Unity batch mode and your project’s execute method (for example `-executeMethod Utilities.Editor.RunDeployPipeline.Execute`).
  - Verify completion in ThunderKit pipeline log assets (`Assets/ThunderKitSettings/Logs/Deploy to Zip File/Log *.asset`) and confirm entries for:
    - `StageAssemblies`
    - `Zip`
    - `Finished execution`
- **`Assembly-CSharp*.dll` FileNotFound during deploy/build steps**
  - Root cause is usually tooling assumptions (ThunderKit/SDK legacy assembly copy hooks), not mod assembly naming.
  - Use a project-level compatibility hook to auto-materialize legacy files before compile:
    - For example: `Assets/Utilities/Editor/EnsureLegacyAssemblyCSharp.cs`
    - Hook points: `CompilationPipeline.compilationStarted` and `EditorApplication.delayCall`
    - Source: `Packages/**/Assembly-CSharp*.dll`
    - Target: `Library/ScriptAssemblies/Assembly-CSharp*.dll`
  - This replaces manual one-off copying and keeps clean/headless runs stable.
- **Addressables metadata missing in final zip (`catalog.json`, `catalog.hash`, `settings.json`, `AddressablesLink/link.xml`)**
  - Cause: `StageAddressablesGroups` stages Windows bundle output, while metadata files may be generated under `Library/com.unity.addressables/aa/Linux` on Linux hosts.
  - Fix: add a dedicated pipeline job to copy metadata files into `Deploy/<mod>/addressables` before `StageAssemblies`/`Zip`:
    - For example: `Assets/Utilities/Editor/StageAddressablesMetadata.cs`
    - Insert this job in your deploy pipeline asset (for example `Assets/<ModName>/Pipelines/Deploy to Zip File.asset`) after `StageAddressablesGroups`.
  - Verify in `Assets/ThunderKitSettings/Logs/Deploy to Zip File/Log *.asset` that the stage reports copied metadata files and zip includes all expected addressables metadata entries.
- **Bundle version bump before release**
  - Keep mod version consistent across all release metadata files:
    - `Assets/<ModName>/swinfo.json` (`"version"`)
    - `Assets/<ModName>/<ModName>.asset` (`version`)
    - `Assets/<ModName>/Pipelines/Build for Editor Manifest.asset` (`Version`)
    - `Assets/<ModName>/Pipelines/Build for Player Manifest.asset` (`Version`)
    - `Assets/<ModName>/Pipelines/Deploy to Zip File Manifest.asset` (`Version`)
    - (Example: replace `<ModName>` with `KerbalLifeSupportSystem`.)
  - Use a patch bump for fixes/workarounds only (for example `0.8.0` -> `0.8.1`), then rebuild the deploy zip.
  - Verify the bundled `swinfo.json` inside `Deploy/<mod>.zip` contains the bumped version.
- **Fallback packaging when zip step does not complete**
  - Stage:
    - `ThunderKit/Libraries/<ModAssembly>.dll` (+ optional `.pdb`)
    - `Assets/<ModName>/Copied/*`
    - `Assets/DoNotDistribute/aa/*` into `Deploy/<mod>/addressables`
    - (Example: `<ModAssembly>` can match `<ModName>` but confirm per repo.)
  - Archive `Deploy/<mod>` into `Deploy/<mod>.zip`.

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

