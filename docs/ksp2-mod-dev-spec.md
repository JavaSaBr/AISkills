# KSP2 Redux mod API: observed reference

## Scope and evidence

This is a working reference for KSP2 **Redux** mod development, not an official or exhaustive API specification. It combines observations from standalone and Unity projects with the installed game's API documentation. Do not assume these signatures or assembly layouts apply to every release.

The standalone examples are based on [Astrogation at commit `94adac1`](https://github.com/JavaSaBr/Astrogation/tree/94adac118e3197c64f005c3c728fb501b39f0692). Its compatibility change and flight toolbar icon were confirmed in-game; the exact game and toolchain versions were not pinned.

The content-only example is [CommunityResources at commit `d157689`](https://github.com/JavaSaBr/CommunityMods/tree/d15768965fa59ee59cb6f5688430a03d156e1e3b/Assets/CommunityResources) (Unity `6000.6.8f1`, `ksp2redux.sdk` `0.2.9-26w47a`). These are project pins, not a game version. Unless noted, runtime behavior still needs in-game verification.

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

Additional observed lifecycle hooks in another mod include `OnCampaignLoaded()` and `OnCampaignUnloading()` for campaign-scoped registration and cleanup (for example appbar buttons and scene-level subscriptions). `SWConfiguration.Bind(this)` and config attributes from `SpaceWarp2.API.Configuration` were used to expose runtime settings such as multipliers.

Keep transient state (vessel references, cached rows, pending UI updates) separate from saved simulation state. In KerbalLifeSupportSystem (KLSS) `0.8.4`, campaign load and unload reset these caches. A `Game.Messages.PersistentSubscribe<GameLoadFinishedMessage>` handler also resets them after a load attempt, including quickload; unsubscribe on campaign unload. Do not replace restored crew history or restart elapsed timers when clearing caches.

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

### PatchManager Lua: create or patch a resource

CommunityResources ships Lua scripts under `Patches/`, localization and Addressables without a runtime mod DLL or `main_assembly`. Its editor C# projects do not implement resource consumption. The installed game's `Ksp2Redux.xml` documents `PatchManager.Resources.ResourcesLuaModule` as `PM.Resources` in Lua.

- `PM.Resources:NewResource(name, callback)` queues a new plain resource. The callback receives `ResourceUserData`, which exposes the definition's inner `data` fields directly as `r.<field>`, not `r.data.<field>`.
- `PM.Resources:Patch(patchName)` registers a patch **named within the mod**, not a resource selector. It matches every resource by default. Use `:Named("Water")` for an exact target or `*` and `?` for wildcard matching, then `:Do(callback)` to change only the intended fields.

**Confirmed in flight with a CommunityResources `0.3.2+` test build:** Water appeared with its icon in the consumables panel. The stock definition already had an icon address and `NonStageable = false`. The following patch in `Patches/liquids.lua` overrides both fields without changing Water's physical properties, flow mode or the separate WasteWater resource:

```lua
PM.Resources:Patch("MakeWaterNonStageable"):Named("Water"):Do(function(r)
    r.NonStageable = true
    r.resourceIconAssetAddress = "Assets/CommunityResources/Resource Icons/CR_ICO_Water.png"
end)
```

`NonStageable` excludes a resource from staging; the game documents `KSP.UI.Flight.NonStageableResourcesUI` as the corresponding HUD panel. The flag neither selects a sprite nor implements consumption. If a resource appears without an icon, check the installed Lua patch and the sprite key in the shipped Addressables catalog separately.

For new resources, see [the Oxygen definition and Lua helpers](https://github.com/JavaSaBr/CommunityMods/tree/d15768965fa59ee59cb6f5688430a03d156e1e3b/Assets/CommunityResources/Copied/Patches) in `gasses.lua` and `libraries/`:

| Fields | Observed use |
| --- | --- |
| `displayNameKey`, `abbreviationKey` | Localization keys for the name and short label. |
| `massPerUnit`, `volumePerUnit`, `specificHeatCapacityPerUnit`, `costPerUnit` | Per-unit properties, not consumption rates. |
| `flowMode`, `transferMode` | Mod-local `require("flowmode")` and `require("transfermode")` helpers supply constants such as `FM_STACK_PRIORITY_SEARCH` (`4`) and `TM_PUMP` (`1`). These helpers are not `PM.Resources` methods. |
| `NonStageable`, `resourceIconAssetAddress` | Oxygen and Food set the flag and use full Addressables sprite keys. Preserve the field casing. |
| `vfxFuelType` | Examples include `"Pressurized"` for Oxygen and `"NoFuel"` for Food. |

### Native HUD icon preloading with `ui_sprite`

**Confirmed in flight:** Food, Water and Oxygen displayed their icons in the consumables panel with Life Support's sprite preloading and campaign-time resource overrides disabled. CommunityResources handled this through Lua and Addressables alone, without a runtime DLL.

In the tested Redux build, `LoadUIAssets` calls `AssetProvider.LoadByLabel<UnityEngine.Sprite>` with `ui_sprite`. The flight HUD's `ResourceInfoDataContext` then calls `AssetProvider.Get<UnityEngine.Sprite>` with `resourceIconAssetAddress` to retrieve an already loaded sprite. The **label** controls preloading; the **address** selects the icon. The separate `preload` label loads GameObjects, not sprites.

1. In the resource provider's Unity project, register the `ui_sprite` label and assign it to each icon entry. Include addresses and labels in the group's catalog.
2. Set `resourceIconAssetAddress` to the exact sprite address. CommunityResources uses the full Water path shown above. The filename `CR_ICO_Water.png` alone produced `InvalidKeyException` because it was not a registered key.
3. Rebuild Addressables and verify that `ui_sprite` includes a `UnityEngine.Sprite` at each expected address in the packaged catalog. A `Texture2D` entry alone is insufficient. Test in flight without consumer-side preloading so it cannot mask a missing label.

### Runtime C# resource lookup (optional compatibility layer)

Observed resource APIs from `KSP.Game` and `KSP.Sim.ResourceSystem` include:

- `GameManager.Instance.Game.ResourceDefinitionDatabase`
- `GetResourceIDFromName(string)`
- `GetDefinitionData(ResourceDefinitionID)`
- `UpdateCacheIfDirty(bool)` and `FreezeAndCacheDefinitionValues()` (observed via reflection/private surface)

Life Support previously preloaded sprites in `OnInitialized()` and attempted to override `resourceIconAssetAddress`, `isVisible` and `isTweakable` at campaign load. These were compatibility workarounds, not requirements for consuming resources. After provider-side fixes were validated, the workaround was removed and the consumer mod relied on provider ownership (`CommunityResources >= 0.3.2`) for icon registration/loading.

Recommendation: treat consumer-side resource-definition mutation as a short-term diagnostic path only; prefer provider-side Lua + Addressables fixes for durable behavior.

### Flight HUD: stale amounts versus missing rows

**Observed in flight with KLSS `0.8.4` targeting `ksp2redux.sdk` `0.2.9-26w47a`.** The part menu, Consumables values and panel layout have different update paths. Check which one failed before changing a resource definition.

- **Visible rows, frozen bars:** On an idle landed vessel or EVA suit with no active resource processes, direct container writes changed stored amounts without refreshing the HUD. The part menu listens to `ResourceContainer.ContentsChanged`; the HUD listens to `ResourceFlowRequestManager.RequestsUpdated`. After actual consumption, KLSS queues a refresh for the active vessel and calls `vessel.GetControlOwner().PartOwner.ResourceFlowRequestManager.NotifyResourceAmountsChanged()` in `LateUpdate`, once per frame across parts and warp steps. Include the final change to zero. A rounded label such as `<0.01 t` can remain unchanged even when the bar works.
- **Only the first two rows visible after returning to the main menu:** In the same game process, the second direct-to-flight load still had five entries in the `NonStageableResources` data-context list and all three custom supplies still had `NonStageable = true`. PatchManager's `NonStageableResourcesUIController`, which expands the panel beyond two rows, was missing. Switching vessels or launching a new one did not restore it. An amount refresh does not resize the panel.

**Verified workaround for the missing controller:** Register a `SpaceWarp2.API.Loading.SaveLoad` campaign action in `OnPreInitialized()`. `CampaignPhase.Content` runs before the first vessel selection; `OnCampaignLoaded()` was too late on the tested direct-to-flight path. The example uses `PatchManager.Resources` and `UnityEngine`. Pass the mod's own ID as `ModGuid`.

```csharp
SaveLoad.AddCampaignLoadAction(ModGuid, "Restore consumables HUD", CampaignPhase.Content, complete =>
{
    try
    {
        if (UnityEngine.Object.FindAnyObjectByType<NonStageableResourcesUIController>(FindObjectsInactive.Include) == null)
            new ResourcesModule().Load();
    }
    catch (System.Exception e)
    {
        UnityEngine.Debug.LogException(e);
    }
    finally
    {
        complete();
    }
});
```

In the inspected build, `ResourcesModule.Load()` creates the controller if absent. Recheck its implementation on SDK upgrades; this is not a general requirement for resource mods. Avoid duplicating controllers or hard-coding the panel hierarchy and dimensions.

To reproduce, compare a fresh launch with an autosave made by exiting to the menu, then load directly into flight **without restarting**. Check the rows, switch vessels and test consumption under warp. Use Unity's `Player.log` for both loads: `Ksp2-2.log` stopped at the first campaign unload in these tests. Compare `[PatchManager] Updating the Non-Stageable Resource UI` against the bound row count and controller presence.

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
- `AddResourceUnits(resourceID, units)` takes an absolute quantity and returns the amount accepted, limited by free capacity.
- `RemoveResourceUnits(resourceID, rate, deltaTime)` applies elapsed time and returns the amount actually removed. The two-argument overload takes an absolute quantity.

This pattern was paired with formula data (`ResourceConverterFormulaDefinition`) populated by patch scripts and consumed by the module at runtime.

For time warp, derive proportional outputs from actual input consumption, not requested units. Do not multiply by elapsed time twice. If a positive constant rate exhausts a supply mid-step, its depletion time is `stepStartUT + consumedUnits / rate`, not the end of the step. For transfers, distinguish the amount accepted by the destination from the amount the source had available.

In the inspected Redux build, `KerbalLocationChanged` fires after roster membership changes. Use the event's Kerbal identity rather than indexing the old roster. For EVA, the suit has its own container group; on boarding, use the actual destination vessel, which may differ from the departure vessel. Check that transfers preserve crew-specific timestamps and penalties.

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

### Unity project: content-only ZIP

For CommunityResources, building with `-buildTarget Win64` on Linux put the catalog and Windows bundles together where the SDK's `StageAddressablesGroups` expected them. ThunderKit `9.4.3`'s `Pipeline.BatchModeExecutePipeline` exits with code `1` even after successful execution. Check the latest pipeline log for `Finished execution` and inspect the newly generated archive rather than relying on the exit code alone.

The ZIP contains `swinfo.json`, `Patches/`, `localizations/` and `addressables/` at its root. Extract into `<GameRoot>/mods/CommunityResources/` without nesting another mod directory. Compare both the installed version and patch contents with the archive: two test builds can share a version number.

### Shared considerations

- Build against the target game's assemblies or a compatible SDK snapshot. A passing build verifies API compatibility for the referenced assemblies, not runtime behavior.
- Package the files required by the particular mod. One standalone DLL-only example places its assembly and `swinfo.json` inside a named mod folder; this layout is not exclusive to standalone projects, and asset bundles and other dependencies require additional files.
- Test initialization, flight UI, node edits, focus handling, scene transitions, time warp, and save/load where relevant. Check runtime logs and distinguish in-game results from isolated .NET tests or unmeasured performance assumptions.
- Remove temporary per-tick sampling, UI probes and diagnostic-only state before release. Keep actionable errors and player notifications. Rebuild the distribution archive after cleanup and verify its contents, not just the local build output.

## Not yet specified

This reference still does not establish a complete loader schema, guaranteed lifecycle order across Redux versions, or official API stability guarantees. The examples above are observed implementations, not promises of forward compatibility. Add broader persistence/localization/asset-pipeline guarantees only when backed by versioned SDK documentation or verified implementations and identify the applicable versions.