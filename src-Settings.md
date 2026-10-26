# Settings

The store and the registrations: it reads each bundled mod's registration, reaches the mod's
settings, keeps the values the player chose, and applies graphics profiles.

## Start here

| File | Read it for |
|---|---|
| [`src/Settings/BundledSettings.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs) | The static entry the rest of ReDefinition calls: the mods, `Set`, `Release`, `RestoreBackup`, `ReapplyStored`. |
| [`src/Settings/BundledStore.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs) | The hand-over: what reaches a mod, when, and how a value lasts (`InModFiles`, `PerSave`, `AtEveryStart`). |
| [`src/Settings/ModRegistry.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs) | Reading the `MOD_SETTINGS` nodes from the GameDatabase, and which registration wins. |
| [`src/Settings/RegisteredMod.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs) | A mod built from its registration: member paths, behaviours, dropped settings. |
| [`src/Settings/ModBehaviour.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs) | The steps a behaviour can override, and the table of names a registration may give. |
| [`src/Settings/ProfileApplier.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs) | A graphics profile carried out as many rows set at once. |
| [`src/Settings/SettingsEdit.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs) | What the settings window edits, and *Apply* as a series of steps. |

## What it does

- `ModRegistration` and `ModRegistry` turn registration nodes into data; `RegisteredMod` turns
  that data into a bundled mod with settings, dialogs and key bindings.
- `MemberPath` reads and writes another mod's members through reflection.
- The classes in [`src/Settings/Behaviours`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/src/Settings/Behaviours) answer for what a member path cannot reach. The
  `ModBehaviours.known` table names eight; `ProvidedSettings` loads one a mod brings itself.
- `BundledStore` keeps the values, the values from before ReDefinition and the waiting hand-overs.
  `BundledFile` and `BundledLedger` hold that data, and `bundled.cfg` is its file.
- `BundledSettingsAddon` hands the values over at every scene change, in step with the mods' own
  per-scene applies.
- `ModDefaults`, `ModProfiles`, `GraphicsProfile` and `ProfileApplier` give the defaults and the
  profiles. `Requirements` lays what mods need of a setting over both.
- `WindowLayout` decides which row shows in which tab. `SettingsEdit` is the window's model.
- `KeyCombination` and `KeptBindings` hold key bindings, and `KspReset` is KSP's own reset.

The area is a stop on [A setting's path](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-setting.md) and on
[Startup and scenes](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-startup.md). The store is explained in
[The settings store](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-setting.md), and a new setting is added as in
[Add a setting](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/howto-add-a-setting.md).

## What it uses and what uses it

It uses Core, Proxy, Raytracing and Vendor. Api, Diagnostics, Modules, Probe, Upscaler and Window
use it, and so do the files directly under `src/`.

## Rules of the area

- A registration from outside `ReDefinition/` in GameData takes precedence over ReDefinition's
  own of the same name (`ModRegistry.ReadSources`).
- A registration names a behaviour only from `ModBehaviours.known`, or by a type name with a dot,
  which `ProvidedSettings` loads ([`src/Settings/ModBehaviour.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs)).
- A mod that is not installed is skipped without a word. A missing member leaves out that setting
  only, and a missing `needs` or `required` member leaves out the mod
  ([`src/Settings/RegisteredMod.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs)).
- Registrations and profiles are read only once `ModRegistry.Ready` is true, so that ModuleManager's
  patches have applied ([`src/Settings/ProfileLibrary.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileLibrary.cs)).
- `Requirements` is enforced with the bundling on, except for a rule `ModBehaviour.HeldAtRunTime`
  names ([`src/Settings/Requirements.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs)).
- `SettingsEdit`, `BundledLedger` and `SettingValues` use no game UI, so tests run them without the
  game. Only `KeyCombination.Pressed`, `Held` and `Released` need it
  ([`src/Settings/KeyCombination.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs)).
- `BundledSettingsAddon` subscribes at the start of the game and TUFX at the end of loading. KSP
  fires the last subscriber first, so ReDefinition's handlers run after TUFX's in the same frame
  ([`src/Settings/BundledSettingsAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs)).

1102 elements in 41 files, 100.0 % documented.

**Uses:** [Api](src-Api), [Core](src-Core), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Vendor](src-Vendor)

**Used by:** [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Probe](src-Probe), [Upscaler](src-Upscaler), [Window](src-Window)

| File | What it is |
|---|---|
| [ApplyWindow.cs](src-Settings-ApplyWindow.cs) | When a change to a setting takes effect. |
| [DistantObjectBehaviour.cs](src-Settings-Behaviours-DistantObjectBehaviour.cs) | Distant Object Enhancement /L (SKL 1.0 or GPL-2.0; Rubber Ducky, MOARdV, TheDarkBadger, LisiasT) Its settings are the singleton DistantObject.Settings.Instance, whose groups are plain objects with public fields, kept per save. |
| [EveBehaviour.cs](src-Settings-Behaviours-EveBehaviour.cs) | RaymarchedCloudsQualityManager is fed from the EVE\_RAYMARCHED\_CLOUDS\_QUALITY node: Apply builds one object per child node of its configs, and PostApplyConfigNodes copies the first object's values into private statics and rebuilds the clouds. |
| [FireflyBehaviour.cs](src-Settings-Behaviours-FireflyBehaviour.cs) | Its registration reaches its settings through ModSettings.I's indexer; what a path cannot say is here. |
| [KspBehaviour.cs](src-Settings-Behaviours-KspBehaviour.cs) | KSP's own settings (KSP 1.12.5, decompiled): what their registration cannot say in data. |
| [ParallaxKeywordsBehaviour.cs](src-Settings-Behaviours-ParallaxKeywordsBehaviour.cs) | Parallax's texture blending and ambient occlusion are shader keywords of the six terrain materials each body makes once as the game loads (ParallaxTerrainBody.LoadInitial) and every quad shares. |
| [ParallaxScatterBehaviour.cs](src-Settings-Behaviours-ParallaxScatterBehaviour.cs) | Scatter density and distance are baked into every scatter while its configs load (PerformNormalisationConversions): range times the distance, population times the density, the originals kept. |
| [ParallaxTessellation.cs](src-Settings-Behaviours-ParallaxTessellation.cs) | Parallax's tessellation edge length for the time the upscaler runs. |
| [ProvidedSettings.cs](src-Settings-Behaviours-ProvidedSettings.cs) | A behaviour a mod brings itself. |
| [ScattererBehaviour.cs](src-Settings-Behaviours-ScattererBehaviour.cs) | Its main settings are a MainSettingsReadWrite on Scatterer.Instance (mainSettings), loaded in every scene's Awake from the Scatterer\_config node in the GameDatabase (loadMainSettings). |
| [TufxBehaviour.cs](src-Settings-Behaviours-TufxBehaviour.cs) | TUFX applies a post-processing profile per scene, at every scene load and change of camera mode. |
| [BundledFile.cs](src-Settings-BundledFile.cs) | ReDefinition's file GameData/ReDefinition/PluginData/bundled.cfg: the state, the values kept here, and the values from before ReDefinition with their marks. |
| [BundledLedger.cs](src-Settings-BundledLedger.cs) | What the store keeps (docs/development/architecture.md): the values kept for the mods, the values from before ReDefinition per save with their marks to be put back, and what waits for a mod's save. |
| [BundledSetting.cs](src-Settings-BundledSetting.cs) | One setting of another mod, as the settings window shows it. |
| [BundledSettings.cs](src-Settings-BundledSettings.cs) | The bundled mods and their settings as the rest of ReDefinition reaches them (docs/development/architecture.md): the mods, built from their registrations, and the store (BundledStore) with the game as its host. |
| [BundledSettingsAddon.cs](src-Settings-BundledSettingsAddon.cs) | When the bundled settings reach their mods. |
| [BundledStore.cs](src-Settings-BundledStore.cs) | The other mods' settings as the player chose them in ReDefinition's window, and the switch that bundles them here: the hand-over of the store (docs/development/flow-setting.md) -- what reaches the mods, and when. |
| [FrameGenerationTechniqueSetting.cs](src-Settings-FrameGenerationTechniqueSetting.cs) | The frame generation row's technique: Off, or the technique the proxy makes its swapchain for -- Auto (DLSS where it runs, XeSS on an Intel GPU where its files are, FSR 3 otherwise), DLSS, FSR 3 or XeSS. |
| [GraphicsProfile.cs](src-Settings-GraphicsProfile.cs) | A graphics profile as the chooser shows it, with the values of ReDefinition's own modules. |
| [KeptBindings.cs](src-Settings-KeptBindings.cs) | The bindings ReDefinition keeps for a mod that has no member of its own: a KEY without `member` in a registration. |
| [KeyCombination.cs](src-Settings-KeyCombination.cs) | A key binding: up to two modifiers and one key. |
| [KspReset.cs](src-Settings-KspReset.cs) | KSP's own reset, as its settings screen's Reset does it (GameSettings.ResetSettings, decompiled): every GameSettings field to its default (SetDefaultValues), the key bindings of the keyboard layout KSP detects, its terrain detail presets anew, then applied. |
| [LowLatencySetting.cs](src-Settings-LowLatencySetting.cs) | The low latency row: Auto, or Off. |
| [MemberPath.cs](src-Settings-MemberPath.cs) | A member path of a registration (docs/modders/registering-a-mod.md): a type's full name and the members from it. |
| [ModBehaviour.cs](src-Settings-ModBehaviour.cs) | What a registration cannot say in data (docs/development/architecture.md): a mod that keeps its settings per scene, in a config node beside its running object, behind hooks. |
| [ModDefaults.cs](src-Settings-ModDefaults.cs) | The defaults of every bundled mod, per build (docs/reference/mod-defaults.md): what the reset sets, and what a profile starts from (docs/player/graphics-profiles.md). |
| [ModProfiles.cs](src-Settings-ModProfiles.cs) | What a graphics profile sets for each registered mod: the PROFILE blocks of its registration with the profile's name that fit the installed build, taken as the defaults' blocks are (ModDefaults.Fitting; docs/modders/registering-a-mod.md). |
| [ModRegistration.cs](src-Settings-ModRegistration.cs) | A mod's registration: everything ReDefinition needs to bundle its settings, from a MOD\_SETTINGS node in the GameDatabase -- docs/modders/registering-a-mod.md is the specification this reads by. |
| [ModRegistry.cs](src-Settings-ModRegistry.cs) | The registrations of the mods ReDefinition bundles, from the GameDatabase -- its own in GameData/ReDefinition/Mods and any another mod or pack ships -- and the mods built from them. |
| [ProfileApplier.cs](src-Settings-ProfileApplier.cs) | Carries a graphics profile out (docs/player/graphics-profiles.md): the PROFILE blocks of the registrations onto the settings of the registered mods, the same way the settings window commits a change. |
| [ProfileLibrary.cs](src-Settings-ProfileLibrary.cs) | Every profile in the GameDatabase, in the order it was loaded. |
| [ProfileReport.cs](src-Settings-ProfileReport.cs) | Makes the profiles visible before anything applies them. |
| [ProfileValue.cs](src-Settings-ProfileValue.cs) | A value in a profile's MODULE node that differs by the graphics card: dlssModel = K (Rtx20 Rtx30), Default The alternatives stand in order, each with the classes it is for in brackets (GpuClass, by name, case aside). |
| [RegisteredMod.Bindings.cs](src-Settings-RegisteredMod.Bindings.cs) | A registration's KEY blocks: the binding as the text of a KeyCombination, through the mod's members, a behaviour, or kept by ReDefinition itself. |
| [RegisteredMod.Dialogs.cs](src-Settings-RegisteredMod.Dialogs.cs) | A mod's dialogs (DIALOG): a row with a button that opens one, drawn by ReDefinition's window around the content the mod's method hands it. |
| [RegisteredMod.FollowUps.cs](src-Settings-RegisteredMod.FollowUps.cs) | What follows a setting's write where the registration names it: a shader global set from the value, a method of the mod called after it. |
| [RegisteredMod.cs](src-Settings-RegisteredMod.cs) | A mod bundled from its registration (docs/modders/registering-a-mod.md): its settings reached through their member paths, or through a behaviour where a path cannot say it. |
| [Requirements.cs](src-Settings-Requirements.cs) | What a mod needs of a setting, enforced whatever profile is chosen (docs/reference/requirements.md): the last layer over the defaults, a profile and the window alike. |
| [SettingValues.cs](src-Settings-SettingValues.cs) | Values as text, the way the window, the store and bundled.cfg hold them: a member's value turned into the invariant text a ConfigNode holds and back, and two texts compared. |
| [SettingsEdit.cs](src-Settings-SettingsEdit.cs) | What the settings window edits (docs/development/architecture.md). |
| [WindowLayout.cs](src-Settings-WindowLayout.cs) | Where the bundled settings show in the settings window: tabs by what a setting does, each listing the rows of every mod. |
