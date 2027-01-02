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
  - Unity version + SDK snapshot currently in use, or note when these are not pinned or not applicable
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

- First identify the project type:
  - **Unity project:** `ProjectSettings/ProjectVersion.txt` and `Packages/manifest.json` identify the editor and packages. Check the `ksp2redux.sdk` version and lock file when present.
  - **Standalone .NET mod:** a maintained `.csproj` or `.sln` directly references game DLLs, often without `Assets/`, `Packages/`, or `ProjectSettings/`. Inspect the project file, target framework, references, build targets, and mod metadata. Do not convert it into a Unity project or require Unity project file generation just to build it.
- If an expected version is not recorded, say so; KSP2, Redux, SpaceWarp, and mod version numbers are distinct. An installed build is not necessarily the latest available.
- Verify tools needed by the detected project:
  - Unity Hub + matching Unity Editor version for Unity projects
  - .NET SDK for standalone builds and local CLI build checks
  - Git / GitHub CLI
  - Optional: `pwsh` if release scripts use PowerShell

### Find and update `ksp2redux.sdk`

- This section applies to Unity projects using the Unity Package Manager SDK. Standalone projects may instead compile directly against assemblies supplied by the target game installation.
- Check the current SDK version in:
  - `Packages/manifest.json` (`"ksp2redux.sdk": "<version>"`)
  - `Packages/packages-lock.json` (resolved version after Unity restores packages; the file may be ignored)
- Older projects may pin `ksp2community.ksp2unitytools` to a Git tag (for example `https://github.com/KSP2Redux/SDK.git#26w39a`). Check the dependency itself, not `project.info` or a UITK tag.
- Missing `KSP.*` types before game import do not establish SDK incompatibility. Verify the imported assemblies first, then compile without `-ignoreCompilerErrors`. If SDK code still references missing or forwarded game APIs, check compatibility. When migrating, **replace** the legacy Git dependency with `ksp2redux.sdk` rather than loading both.
- Ensure the KSP2 Redux scoped registry exists in `Packages/manifest.json`:
  - `url: https://upm.ksp2redux.org`
  - `scopes: ["ksp2redux"]`
- To discover available SDK snapshots, use Unity Package Manager:
  - `Window -> Package Manager -> Packages: My Registries`
  - select `ksp2redux.sdk` and review available versions
- Update by changing the version in `Packages/manifest.json`, then let Unity restore packages and refresh `packages-lock.json`.
- If compile/import APIs mismatch game data, move to a newer published SDK snapshot (example: `0.2.9-26w44a` -> `0.2.9-26w47a`).

### Linux machine setup notes

- Apply Unity editor setup and import guidance only when working with a Unity project.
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

### Standalone .NET mods targeting Redux

- Use the supplied game installation path when available; ask before searching user-specific Steam configuration. Inspect the `.csproj` for its path property or environment variable, default path, and whether it requires a trailing separator. Do not commit machine-specific paths.
- Check that referenced assemblies exist under the game's managed assemblies directory (for example `<GameRoot>/KSP2_x64_Data/Managed/`). A project may target older assembly names: if compiler errors say types are forwarded to `Ksp2Redux`, inspect the installed assemblies and update the project references to the matching game build rather than guessing an SDK version.
- API changes may remain after fixing references. Inspect the installed assembly's public API or its matching documentation and adjust callers narrowly. For example, an installed `UitkForKsp2` version may return a `PanelRenderer` from `Window.Create`; if it has no `rootVisualElement`, verify whether its `VisualElement` overload accepts a supplied root and use that root for the window.
- Before building, inspect post-build targets: they may automatically copy files into the game installation. Avoid overwriting an installed mod unless deployment is intended. For a compile-only check, `dotnet msbuild <ModName>.csproj -restore -target:ResolveReferences,Compile` can avoid the normal build/deploy target; pass the project-specific game path property as needed.
- For a full Release build without deployment, use an existing skip-deploy option if available. Otherwise, only after inspecting the project and MSBuild import order, use a temporary external targets file to override the identified deployment target for that build; verify no files were written to the game. Do not assume every project names its target `PostBuild`.
- Package the files required by the mod's installation instructions. For a simple DLL-only mod this may be `<ModName>/<ModName>.dll` plus `<ModName>/swinfo.json`; include any other required assets or dependencies. Check the destination before writing, verify archive contents and metadata, and do not assume Unity/ThunderKit staging paths apply.
- A successful compile or archive check does not prove runtime compatibility. Report the game/Redux build actually used when known, and separately call out pending in-game tests.

### Linux + Redux setup troubleshooting notes

- Compare the game's Unity player version (for example in `KSP2_x64_Data/globalgamemanagers`) with `ProjectSettings/ProjectVersion.txt`. If they differ, agree on the target before upgrading the project or changing packages.
- Check the project's setup runner before using these commands. For `ReduxAutomatedSetup` templates, inspect `Assets/ThunderKitSettings/` with Unity closed:
  - `ThunderKitSettings.asset`: some runners only use `-redux-ksp2` if `GamePath` is empty. Clear a stale path locally; do not commit installation paths.
  - `ImportConfiguration.asset`: a completed `configurationIndex` can report `import-done|` without importing anything. If the game package is missing and restarting from scratch, reset the index to `-1` and clear stale `redux-setup-status.txt`. Preserve the status file between phases.
  - If `Get Bitness` is Windows-only, confirm the game is 64-bit and `Is64Bit` is set before disabling that step on Linux.

Example from the project root, with `UNITY` set to the editor executable and `KSP2` to the game directory. Omit `-quit`: the runner exits after each phase.

```sh
"$UNITY" -batchmode -nographics -projectPath "$PWD" -redux-run-setup \
  -redux-ksp2="$KSP2/KSP2_x64.exe" -ignoreCompilerErrors -disable-assembly-updater
```

Before relaunching, check for `import-done|` **and** the expected imported game assemblies (for example `Packages/KSP2_x64/Ksp2Redux.dll`). Run the data pipeline in a fresh editor process without suppressing compiler errors:

```sh
"$UNITY" -batchmode -nographics -projectPath "$PWD" -redux-run-setup -disable-assembly-updater
```

Verify `done|` in the status file, `Finished execution` in the latest ThunderKit import log (for example `Assets/ThunderKitSettings/Logs/ImportKsp2ToEditor/`), and the expected outputs. For stalls, inspect the Unity editor log (use `-logFile` to choose a path). Review generated project, package and ThunderKit settings changes before committing.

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
  - Build the generated solution (`dotnet build <solution>.sln` or `dotnet build <solution>.slnx` with a compatible SDK). If `.csproj` files are missing, generate IDE project files in Unity first. This checks C# compilation, not packaging.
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
    - `StageAssemblies` only if the pipeline stages a mod assembly; for content-only mods check the configured stages such as `StageFolder`, `StageGeneratedTextAssets` and `StageAddressablesGroups`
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
- **Stock UI shows resource abbreviations (`O2`, `FD`) instead of icons**
  - This is usually not a localization bug; these abbreviations come from resource definitions (for example CommunityResources patch keys).
  - Check `resourceIconAssetAddress` in effective resource definitions and confirm the icon key exists in loaded Addressables catalogs.
- **`AssetProvider is unable to Get asset of type UnityEngine.Sprite ... hasn't been loaded yet` for resource icons**
  - Root cause is often load timing or key-shape mismatch, not missing PNG files.
  - Preload resource icon sprites early (during mod initialization) and keep handles alive.
  - Support both key formats when integrating CommunityResources-style assets:
    - short key (example: `CR_ICO_Water.png`)
    - full asset path key (example: `Assets/CommunityResources/Resource Icons/CR_ICO_Water.png`)
  - After preload, assign the resolved key back into `resourceIconAssetAddress` for each relevant resource.
- **One consumable (commonly Water) missing from stock consumables panel while others appear**
  - Treat as a resource-definition state/cache issue first, not only UI rendering.
  - At campaign load, enforce for each LS input resource:
    - `isVisible = true`
    - `isTweakable = true`
    - `resourceIconAssetAddress` set to a preloaded icon key
  - If direct definition-data writes do not stick, update the resource-definition wrapper/cache representation and force cache refresh/freeze through available API methods.
- **Bundle version bump before release**
  - Keep mod version consistent across all release metadata files:
    - `Assets/<ModName>/swinfo.json` (`"version"`)
    - The actual metadata asset, e.g. `Assets/<ModName>/swinfo.asset` or `Assets/<ModName>/<ModName>.asset` (`version`)
    - `Assets/<ModName>/Pipelines/Build for Editor Manifest.asset` (`Version`)
    - `Assets/<ModName>/Pipelines/Build for Player Manifest.asset` (`Version`)
    - `Assets/<ModName>/Pipelines/Deploy to Zip File Manifest.asset` (`Version`)
    - (Example: replace `<ModName>` with `KerbalLifeSupportSystem`.)
  - Use a patch bump for fixes/workarounds only (for example `0.8.0` -> `0.8.1`), then rebuild the deploy zip.
  - Verify the bundled `swinfo.json` inside `Deploy/<mod>.zip` contains the bumped version.
- **Fallback packaging when zip step does not complete**
  - Stage:
    - `ThunderKit/Libraries/<ModAssembly>.dll` (+ optional `.pdb`) only for mods with a runtime assembly
    - Generated metadata such as `swinfo.json` if not already in the copied files
    - `Assets/<ModName>/Copied/*`
    - `Assets/DoNotDistribute/aa/*` into `Deploy/<mod>/addressables`
    - (Example: `<ModAssembly>` can match `<ModName>` but confirm per repo.)
  - Archive `Deploy/<mod>` into `Deploy/<mod>.zip`.

## 3) Prepare project files for code tooling

- For Unity projects, open the project in the required Unity version once and ensure Unity generates `.csproj` files from `.asmdef` definitions.
- If a Unity project's `dotnet build` fails due to missing generated `.csproj` files, treat it as an environment setup blocker, not a code error. If needed, run the Redux automated import and verify `redux-setup-status.txt` reaches `done|` first.
- For standalone .NET mods, use the existing project file and matching game assemblies; Unity-generated project files and Redux editor import are not prerequisites.

## 4) Analyze mod structure before changes

Map the code and content layout:

- Identify which layers actually exist; a standalone UI mod may have no gameplay modules, patches, localization, or asset pipeline.
- **Content-only Unity mods** may have editor `.asmdef` files but no runtime plugin. Trace Lua patches (for example `Copied/Patches/`) to localization keys and icon addresses in Addressables groups. Verify these assets in the package rather than expecting a mod DLL.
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

