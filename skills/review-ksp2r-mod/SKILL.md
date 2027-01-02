---
name: review-ksp2r-mod
description: Review KSP2 Redux mods for correctness, data validity, performance, and compatibility, with evidence-backed findings.
---

# Review a KSP2 Redux mod

Use this skill when reviewing a KSP2 Redux mod or a scoped change. Focus on the user's requested concerns, especially performance and data validity. Report actionable defects rather than implementing fixes unless asked.

## 1) Establish scope and context

- Identify whether the review covers the whole mod, a change, or specific functionality. Inspect the working-tree state and applicable project instructions; preserve existing changes.
- Determine whether the repository is a Unity project or a standalone .NET mod. Identify the target game/Redux version if recorded, dependencies, build and test commands, and any automatic deployment side effects. Do not assume an installed build is the latest or a missing version is known.
- Map only the relevant paths from input or configuration through simulation, state changes, persistence, and UI. Consider actual mod layers; not every mod has gameplay modules, patches, localization, or assets.

## 2) Review data and behavior

- Trace values to their consumers and check units, precision, rates, bounds, and assumptions. For simulation code, consider time steps and time warp, per-second versus per-day rates, crew scaling, stored versus free capacity, zero denominators, and positive/negative resource flows where applicable.
- Review input parsing, validation, and formatting together: empty and partial edits, culture and decimal separators, round trips, rounding, integer overflow, `NaN`/infinity, range checks, and invalid or stale values reaching game APIs.
- Check state consistency across active vessel/node changes, save/load, scene changes, paused simulation, missing components, and lifecycle cleanup where relevant. Check whether displayed data is derived from the same authoritative state used for updates.
- For UI anomalies (missing rows/icons/labels), first identify UI ownership (stock panel vs this mod vs another mod) and verify the defect in the owner path before attributing blame.
- For UI editing, check whether frame refreshes overwrite focused fields, whether changes are committed at the intended time, and whether formatting or step calculations lose meaningful precision.
- Trace both direct edits and increment/decrement controls through validation and commit paths. Check focus changes and active vessel or node switches so pending input cannot update the wrong state.
- Verify API and asset assumptions against the targeted Redux/Unity version when possible. Treat reflection, private fields, object names, and fallback paths as compatibility risks only when a concrete failure can be explained.

### Resource definitions and stock HUD icons

- Distinguish the resource provider from mods that consume it. A content-only provider can ship Lua patches and Addressables without a runtime DLL. For `PM.Resources:Patch(...)`, the argument names the patch; check `:Named(...)` or other filters because the default matches every resource.
- Separate a missing consumables row from a missing sprite. For rows, inspect the effective definition (`NonStageable`, `isVisible`, `isTweakable`, abbreviation), vessel/EVA container capacity and relevant formulas. `NonStageable` does not select the icon or implement consumption.
- For icons, check **both** the preload label and lookup address. In the [observed Redux HUD flow](../../docs/ksp2-mod-dev-spec.md#native-hud-icon-preloading-with-ui_sprite), `ui_sprite` preloads sprites; `preload` targets GameObjects. Verify the packaged catalog includes a `UnityEngine.Sprite` under `ui_sprite` at the exact `resourceIconAssetAddress`. A PNG or `Texture2D` alone is insufficient. Do not assume a filename aliases a full asset path.
- Check whether a consumer's manual preloading or campaign-time overrides mask a provider defect. Before recommending removal, verify that supported provider versions supply the required keys and labels. A failed fallback lookup alone does not prove that the HUD failed to render.

## 3) Review performance

- Identify work in per-frame, fixed-update, simulation, and per-vessel/part loops. Trace frequency and scaling with active vessels, parts, resources, and UI elements.
- Look for avoidable scene-wide searches, repeated reflection, repeated parsing/formatting and allocations, redundant UI updates, logging, and duplicate expensive calculations. Consider whether caching requires invalidation when scenes or objects change.
- Check Unity's destroyed-object "fake null" behavior when caching UI objects, sprites, and other `UnityEngine.Object` references across scene or UI recreation.
- Distinguish an identifiable repeated cost from a measured bottleneck. Use profiling or representative measurements when available; do not claim a particular frame-rate impact without evidence.

## 4) Validate safely

- Check existing tests and reproduce high-confidence cases with the smallest practical test. For pure logic, isolated checks may be sufficient; distinguish results from the actual Unity/game runtime.
- Include relevant boundary cases, such as zero, negative and non-finite numbers, large inputs, multiple locales, changing simulation state, and time-warp transitions. Use only cases applicable to the code under review.
- For cross-mod integrations, capture and cite runtime logs that show who emitted the failing call (for example `AssetProvider` sprite key failures) and whether the key belongs to this mod or a dependency.
- When investigating stale assets, compare installed patches and catalogs with the intended archive, not just version numbers. If an isolated test setup is available, check the flight HUD on a vessel carrying the resource with consumer workarounds disabled.
- Inspect build and test targets before running them: a build may deploy into the game installation. Avoid changing game files or persistent project files during a review; use temporary test artifacts and clean them up.
- Record what was actually tested, the runtime and game version if known, and any missing tooling, profiling, or in-game validation. Do not present an unverified assumption as a reproduced defect.

## 5) Report findings

- List confirmed or high-confidence findings first, ordered by severity. For each, cite the precise file and line, describe the triggering conditions and concrete impact, and suggest a focused direction for correction when useful.
- When evidence shows the symptom is outside the reviewed mod, report it explicitly as an external limitation/dependency issue with the proof trail, instead of filing it as an internal defect.
- Separate data-validity/correctness findings from performance costs when that improves clarity. Avoid speculative issues, style comments, and claims that depend on unverified game behavior; clearly label any material uncertainty.
- If no issues are found, say so and state meaningful coverage gaps. Finish with the checks performed and any outstanding runtime or profiling limitations.
