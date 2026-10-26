# Core

The small pieces every other area builds on: the log tag, paths, the command line, reflection
into other mods, Harmony hooks, and the catalogue of what ReDefinition assumes about other mods.

## Start here

| File | Read it for |
|---|---|
| [`src/Core/ForeignAssumptions.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs) | The catalogue: every assumption about another mod's code, with its fingerprints |
| [`src/Core/ForeignAssumption.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs) | One assumption, its `ForeignState`, and what `WhenChanged` does |
| [`src/Core/ForeignCode.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs) | `ForeignCode.Fingerprint`, a method's instructions read as a hash |
| [`src/Core/HarmonyHooks.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs) | `HarmonyHooks.Install` and `HarmonyHooks.Safely` for patches of other mods |
| [`src/Core/TypeLookup.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/TypeLookup.cs) | `TypeLookup.Find`, another mod's type by full name |

## What it does

- `ForeignAssumptions` lists what ReDefinition relies on in other mods. A class asks
  `ForeignAssumption.Holds` before it relies on one.
- `ForeignCode` and `TypeLookup` read other mods' assemblies by reflection and IL, free of Unity.
- `CompiledGetter` reads another mod's field or property without boxing every frame.
- `CompatibilityLog` limits each kind of warning to three lines, so a repeated failure cannot
  flood `KSP.log`.
- `Log.Tag` starts every line ReDefinition writes into `KSP.log`.
- `PluginData`, `CaptureFolder` and `CommandLine` find the settings folder, the capture folders
  and the `-redefinition` switches.
- `TexturePixels` reads the pixels of a sprite whose texture is not readable.

## What it uses and what uses it

It uses no other area. Every area but Fsr3 uses it. Diagnostics reports on the assumptions.

## Rules of the area

- Core names no other area ([`tests/ReDefinition.Tests/ArchitectureTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs)).
- `ForeignAssumption`, `ForeignAssumptions`, `ForeignCode`, `TypeLookup` and `CompiledGetter`
  stay free of Unity. [`tools/checks/check_foreign_code.ps1`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_foreign_code.ps1) loads them outside the game.
- A new fingerprint goes into `ForeignAssumptions` only after you have read the new code of the
  other mod. Until then a changed build of that mod reads as `ForeignState.Changed`.
- `ForeignCode` and `TypeLookup` do not throw. What they cannot read counts as not there.
- A `WhenChanged.Fallback` assumption has a class that asks `ForeignAssumption.Holds` before it
  relies on it ([`src/Core/ForeignAssumptions.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumptions.cs)).

179 elements in 12 files, 100.0 % documented.

**Used by:** [add-on](src), [Api](src-Api), [Dashboard](src-Dashboard), [Diagnostics](src-Diagnostics), [Engineer](src-Engineer), [Hud](src-Hud), [Menu](src-Menu), [Modules](src-Modules), [Probe](src-Probe), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Scaling](src-Scaling), [Scenery](src-Scenery), [Settings](src-Settings), [Ui](src-Ui), [Upscaler](src-Upscaler), [Vendor](src-Vendor), [Window](src-Window)

| File | What it is |
|---|---|
| [CaptureFolder.cs](src-Core-CaptureFolder.cs) | Where the probes, tests and dumps write their files: ReDefinitionCaptures beside KSP\_x64.exe, and in it a folder of their own, never the folder itself. |
| [CommandLine.cs](src-Core-CommandLine.cs) | The game's command line as ReDefinition reads it: the -redefinition switches that start a probe, a profiler or a test scene, none of which a player gives. |
| [CompatibilityLog.cs](src-Core-CompatibilityLog.cs) | Warnings from the classes that adjust other mods at run time. |
| [CompiledGetter.cs](src-Core-CompiledGetter.cs) | Another mod's field or property, read through a compiled getter where it is read every frame: FieldInfo.GetValue and PropertyInfo.GetValue box a value type each call, and cost a reflection call besides. |
| [ForeignAssumption.cs](src-Core-ForeignAssumption.cs) | One thing ReDefinition takes for granted about another mod's code, what it names and what it reads out of it, and how far that is checked. |
| [ForeignAssumptions.cs](src-Core-ForeignAssumptions.cs) | Everything ReDefinition takes for granted about other mods' code, in one place: each with what it names, the code it was checked against, and what happens where that changed (ForeignAssumption). |
| [ForeignCode.cs](src-Core-ForeignCode.cs) | Another mod's compiled code read as instructions: a fingerprint of a method, and the string literals a method loads. |
| [HarmonyHooks.cs](src-Core-HarmonyHooks.cs) | The Harmony plumbing every hook into KSP or another mod goes through. |
| [Log.cs](src-Core-Log.cs) | The tag every line ReDefinition writes into KSP.log begins with. |
| [PluginData.cs](src-Core-PluginData.cs) | ReDefinition's settings folder, GameData/ReDefinition/PluginData: its own settings.cfg (OwnSettings) and bundled.cfg (BundledSettings). |
| [TexturePixels.cs](src-Core-TexturePixels.cs) | Pixels of textures that need not be readable, read back through a render texture. |
| [TypeLookup.cs](src-Core-TypeLookup.cs) | Another mod's type by its full name, from whatever assemblies are loaded. |
