# KSP2 Redux mod API: observed reference

## Scope and evidence

This is a working reference for KSP2 **Redux** mod development, not an official or exhaustive API specification. It records APIs observed while building and testing a standalone mod against a local Redux installation. The exact KSP2, Redux SDK, Unity, and UI toolkit versions for that installation were not pinned; do not assume these signatures or assembly layouts apply to every release.

The compatibility change was confirmed in-game and the flight toolbar icon was observed. Other behavior described below is based on source and compilation; it should be checked in the target game runtime.

The examples are based on [Astrogation at commit `94adac1`](https://github.com/JavaSaBr/Astrogation/tree/94adac118e3197c64f005c3c728fb501b39f0692). They illustrate one mod's usage, not requirements for every mod.

Sections marked **Standalone .NET** describe that development layout. The runtime APIs and packaging examples elsewhere were observed in a standalone mod, but are not necessarily exclusive to standalone projects. Sections marked **Unity project** describe the Unity editor project layout.

## Project and dependencies

There are at least two project layouts:

| Layout | Dependency source | Build considerations |
| --- | --- | --- |
| Unity project | Unity packages, including `ksp2redux.sdk` when configured | Check `ProjectSettings/ProjectVersion.txt`, `Packages/manifest.json`, and the package lock. The editor and imported game data must be compatible. |
| Standalone .NET project | References to assemblies in a local game installation | Inspect the `.csproj` for the target framework, assembly paths, and post-build actions. Unity project file generation is not inherently required. |

### Standalone .NET: direct assembly references

One standalone project targets `netstandard2.1` and references `Assembly-CSharp.dll`, `Ksp2Redux.dll`, `UitkForKsp2.dll`, Harmony, and the Unity modules it uses from `<GameRoot>/KSP2_x64_Data/Managed/`. Those references are not an exhaustive dependency list. Some builds forward game types from `Assembly-CSharp.dll` to `Ksp2Redux.dll`; older projects may refer to different assembly names. Match references to the target installation instead of inferring an SDK version from a missing DLL. See the [example project](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/Astrogation.csproj).

### Unity project: SDK packages

For Unity projects, the observed scoped registry is `https://upm.ksp2redux.org` with scope `ksp2redux`. The SDK snapshot in the project manifest and lock file is separate from the KSP2 game version and the mod version.

## Mod metadata and installation

One observed SpaceWarp metadata format uses a `swinfo.json` file alongside the mod assembly under `<GameRoot>/Mods/<ModName>/`. Its fields include:

| Field | Observed use |
| --- | --- |
| `spec` | Metadata format version, for example `"2.0"`. |
| `mod_id`, `name`, `author`, `version`, `description` | Mod identity and release metadata. |
| `main_assembly` | Filename of the mod's entry assembly, for example `"ExampleMod.dll"`. |
| `ksp2_version` | Declared minimum and maximum game versions. |
| `dependencies` | Dependency IDs and version ranges; one mod declares `SpaceWarp2`. |
| `source`, `conflicts` | Source URL and declared conflicts. |

See the [example metadata](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/swinfo.json). Its version ranges describe that mod's declarations, not guaranteed compatibility for other mods. A separate repository `manifest.json` may exist; do not assume it is interchangeable with `swinfo.json` or that every loader uses it.

## Mod lifecycle and patching

- The observed entry class derives from `Redux.ExtraModTypes.KerbalMod` and overrides `OnPreInitialized()`, `OnInitialized()`, and `OnPostInitialized()`.
- The example creates its window and applies Harmony patches in `OnInitialized()`. It retains the Harmony instance and removes its patches during `OnDestroy()`.
- Treat game and UI objects as lifecycle-dependent: they may not exist during initialization or outside the relevant scene. The example creates its controller first and waits for flight HUD objects later.
- Harmony is used by this example, not established here as mandatory for all mods. Cleanup, initialization order, and any additional lifecycle hooks should be checked against the target Redux version.

Source: [mod entrypoint](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/src/Astrogation.cs).

Additional observed lifecycle hooks in another mod include `OnCampaignLoaded()` and `OnCampaignUnloading()` for campaign-scoped registration and cleanup (for example appbar buttons and campaign-time resource definition patching). `SWConfiguration.Bind(this)` and config attributes from `SpaceWarp2.API.Configuration` were used to expose runtime settings such as multipliers.

## UI Toolkit windows and flight AppBar

In the observed `UitkForKsp2.API` version, a programmatic window can be created with a supplied `VisualElement`:

```csharp
using UitkForKsp2.API;
using UnityEngine.UIElements;

var options = WindowOptions.Default;
options.WindowId = "ExampleModWindow";
var root = new VisualElement();
var panelRenderer = Window.Create(options, root);
// Add the mod's controls to root.
```

In that installation `Window.Create(options, root)` returns a `UnityEngine.UIElements.PanelRenderer`. The example attaches a `MonoBehaviour` to its `gameObject` and builds controls on the supplied root. A prior code path expected `rootVisualElement` on the returned object and did not compile against the installed API. Check the target toolkit version before using either pattern. Source: [window creation](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/src/ManeuverNodeWindow.cs).

For a flight toolbar button, the example uses `SpaceWarp2.UI.API.Appbar.Appbar.RegisterAppButton(label, id, sprite, callback)`, where the callback receives the open state. It waits until a flight HUD sprite is available before registering, and synchronizes a `KSP.UI.Binding.UIValue_WriteBool_Toggle` with its window state using a guard against feedback. Registration and scene-recreation semantics are not fully established here. Source: [AppBar controller](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/src/FlightAppBarController.cs).

For editable UI Toolkit fields, the example uses `TextField.isDelayed` and avoids refreshing the focused field while the user is editing. It applies edits on Enter or focus loss. Verify focus, commit, and scene-transition behavior in-game for the target Unity version; a successful compile alone does not establish it.

Unity objects can compare equal to `null` after their native object is destroyed. Revalidate cached UI objects and sprites across scene/UI recreation, and avoid repeated scene-wide searches after successful registration.

## Resource definitions, icons, and Addressables keys

Observed resource APIs from `KSP.Game` and `KSP.Sim.ResourceSystem` include:

- `GameManager.Instance.Game.ResourceDefinitionDatabase`
- `GetResourceIDFromName(string)`
- `GetDefinitionData(ResourceDefinitionID)`
- `UpdateCacheIfDirty(bool)` and `FreezeAndCacheDefinitionValues()` (observed via reflection/private surface)

In one mod, `resourceIconAssetAddress`, `isVisible`, and `isTweakable` were enforced for Food/Water/Oxygen at campaign load so stock UI panels could resolve icons and show resources consistently.

Important integration detail: `AssetProvider` lookups for `Sprite` keys can fail even when PNG assets exist if the key was not preloaded yet or key shape differs. Two key shapes were observed in logs for CommunityResources-style icons:

- short key, for example `CR_ICO_Water.png`
- full asset path key, for example `Assets/CommunityResources/Resource Icons/CR_ICO_Water.png`

Practical pattern: preload candidate sprite keys early in `OnInitialized()`, keep successful handles alive, then set `resourceIconAssetAddress` to a resolved loaded key. Treat private field/reflection paths (for example resource definition wrappers) as version-sensitive compatibility risk.

## Part modules and resource flow API (observed)

One gameplay mod uses `PartComponentModule` + `ModuleData` for simulation:

- `DataModules.TryGetByType(out TData)` in `OnStart()`
- `Part.RegisterModuleForUpdates(this)` / `Part.UnregisterModuleForUpdates(this)`
- `OnUpdate(double universalTime, double deltaUniversalTime)` for per-tick simulation
- `Game.Messages.Subscribe<TMessage>()` / `Unsubscribe<TMessage>()` for scene/gameplay events

Observed resource-container calls:

- `Part.PartOwner.ContainerGroup`
- `GetResourceStoredUnits(resourceID)`
- `GetResourceCapacityUnits(resourceID)`
- `AddResourceUnits(resourceID, units)`
- `RemoveResourceUnits(resourceID, units, deltaTime)`

This pattern was paired with formula data (`ResourceConverterFormulaDefinition`) populated by patch scripts and consumed by the module at runtime.

## Flight simulation and maneuver nodes

The following is an observed access path, not a guarantee that every intermediate object is available:

```text
GameManager.Instance.Game
  -> ViewController.GetActiveSimVessel()
  -> SpaceSimulation.FindSimObject(vessel.GlobalId)
  -> ManeuverPlan.ActiveNode
```

The example checks for missing game, simulation, vessel, and plan before using the active node. `ManeuverNodeData` exposes `BurnVector` and `Time` in the observed code. Its UI maps the burn vector's `z`, `y`, and `x` components to prograde, normal, and radial controls respectively; confirm coordinate conventions for the target API.

For time display, the example subtracts current universal time from `node.Time`. It reads `ViewController.universalTime`, falling back to `SpaceSimulation.UniverseModel.UniverseTime`. Its formatter treats durations as seconds and assumes six-hour Kerbin days and 426-day years; those are example formatter assumptions, not a verified universal calendar API.

The example updates nodes through the provider rather than only modifying a displayed copy:

- `GameManager.Instance.Game.SpaceSimulation.Maneuvers.UpdateChangeOnNode(node, delta, gizmoValues)` applies a burn-vector **change**, calculated from the requested vector and the existing vector.
- `Maneuvers.UpdateTimeOnNode(node, newTime, gizmoValues)` receives an absolute maneuver time in the example, which adds the entered countdown to current universal time.
- Validate finite values and appropriate bounds before calling game APIs. The valid game-specific limits and behavior for invalid or past values are not established by this example.

The example obtains gizmo values by finding `KSP.Map.Map3DView`, accessing its `ManeuverManager`, and reflecting the private `Map3DManeuvers._lookupGizmo` field. When unavailable it passes values from an empty dictionary; the implementation expects provider updates to continue but downstream gizmo refreshes may be absent. Private fields and scene-object lookups are version-sensitive: verify them for the target build and do not treat them as stable public API.

Sources: [window and active-node lookup](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/src/ManeuverNodeWindow.cs), [maneuver editor](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/src/ManeuverNodeEditor.cs), and [time formatter](https://github.com/JavaSaBr/Astrogation/blob/94adac118e3197c64f005c3c728fb501b39f0692/src/ManeuverTimeFormatter.cs).

## Build, packaging, and validation

### Standalone .NET: project build

- Inspect the `.csproj` build targets before running them: a normal build may copy files into the game installation. Prefer a documented no-deploy option for isolated checks.
- Build against the assemblies referenced by the project. Check the game's path and any required trailing separator without committing machine-specific paths.

### Shared considerations

- Build against the target game's assemblies or a compatible SDK snapshot. A passing build verifies API compatibility for the referenced assemblies, not runtime behavior.
- Package the files required by the particular mod. One standalone DLL-only example places its assembly and `swinfo.json` inside a named mod folder; this layout is not exclusive to standalone projects, and asset bundles and other dependencies require additional files.
- Test initialization, flight UI, node edits, focus handling, scene transitions, time warp, and save/load where relevant. Check runtime logs and distinguish in-game results from isolated .NET tests or unmeasured performance assumptions.

## Not yet specified

This reference still does not establish a complete loader schema, guaranteed lifecycle order across Redux versions, or official API stability guarantees. The examples above are observed implementations, not promises of forward compatibility. Add broader persistence/localization/asset-pipeline guarantees only when backed by versioned SDK documentation or verified implementations and identify the applicable versions.