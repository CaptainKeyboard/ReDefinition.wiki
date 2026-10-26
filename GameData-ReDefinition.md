# GameData/ReDefinition

The static files of the mod that ship as they are. They are the registrations of the bundled mods,
the graphics profiles, the ModuleManager patches, the dashboard's pages and the icons.

## Start here

| File | Read it for |
|---|---|
| [`GameData/ReDefinition/Mods/KSP.cfg`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg) | A registration at full size: KSP's own settings, with defaults and notes |
| [`GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg) | The five graphics profiles and ReDefinition's own modules at each |
| [`GameData/ReDefinition/Mods/Scatterer.cfg`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Scatterer.cfg) | A registration of a graphics mod, with `PROFILE` blocks |
| [`GameData/ReDefinition/Dashboard/index.html`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/index.html) | The page the dashboard's server hands out |
| [`GameData/ReDefinition/Patches/LegGrip.cfg`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Patches/LegGrip.cfg) | A ModuleManager patch that adds a module to every landing leg |

## What it does

- `Mods` holds one registration for each bundled mod: Deferred, Distant Object Enhancement, EVE,
  Firefly, KSP itself, Parallax, Persistent Rotation, Scatterer, TUFX and Waterfall. A registration
  is a `MOD_SETTINGS` node. It lists the mod's settings, defaults, profile values and key bindings.
- `Profiles/ReDefinition-Profiles.cfg` defines the profiles Low, Medium, High, Ultra and Max as
  `GRAPHICS_PROFILE` nodes. A profile sets quality, never taste. High is every mod as its authors
  ship it.
- `Patches` holds two ModuleManager patches. `LegGrip.cfg` adds `ReDefinitionLegGrip` to landing
  legs, and `ParallaxGrassCapacity.cfg` gives Parallax room for all of Kerbin's grass clumps.
- `Dashboard` is the web pages for a phone, a browser or a Corsair iCUE touch screen. The mod serves
  them, and `manifest.json` describes them to iCUE.
- `Icons` holds the toolbar button and the pictures of the flight panel, the planner and the
  navball.
- `PluginData` is not in the repository. The mod makes it at run time and keeps `bundled.cfg`,
  `settings.cfg`, `bindings.cfg` and the files of the planner, the flight panel and the gauge
  there.

A player gets this folder with `Plugins/ReDefinition.dll` and `Shaders/redefinition.shaders`
beside it, and `dxgi.dll` next to `KSP_x64.exe`.
See [Packaging](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/packaging.md) for the zip,
[Registering a mod](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/modders/registering-a-mod.md) for the format of a registration, and
[A setting's path](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-setting.md) for what the mod does with one.

## Rules of the area

- Every build copies these files into the game. It first removes `Profiles/ReDefinition-*.cfg`,
  `Mods/*.cfg` and `Patches/*.cfg` there, so a file dropped from the repository leaves the game
  too. It never touches `PluginData` ([`src/ReDefinition.csproj`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinition.csproj), target `DeployToGameData`).
- A registration names its mod with `detect`. A mod is bundled only when it is installed and its
  registration was read. A setting marked `required` that a build lacks leaves the mod out as a
  whole ([Registration reference](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/modders/registration-reference.md)).
- A registration's members and defaults are held to the installed mods by
  [`tools/checks/check_bundled_mods.ps1`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1), and every file must read without a problem
  ([`tests/ReDefinition.Tests/ShippedRegistrationTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs)).
- What a profile sets for a mod stands in that mod's registration, in `PROFILE` blocks. The
  profile file holds only what the chooser shows and the values of ReDefinition's own modules.
- The patches are read by ModuleManager only.
- The dashboard listens on port 8765 and serves this folder's `Dashboard`
  ([The dashboard](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-dashboard.md)). The build packs the same folder as
  `ksp-dashboard.icuewidget`, which the player installs in iCUE.

545 elements in 19 files, 100.0 % documented.

| File | What it is |
|---|---|
| [editor.js](GameData-ReDefinition-Dashboard-scripts-editor.js) | The dashboard's VAB and SPH page, published as window.EditorPage for widget.js. |
| [ksc.js](GameData-ReDefinition-Dashboard-scripts-ksc.js) | The dashboard's Space Center page, published as window.KscPage for widget.js. |
| [menu.js](GameData-ReDefinition-Dashboard-scripts-menu.js) | The dashboard's menu page (KSP loading, main menu), published as window.MenuPage for widget.js. |
| [navball.js](GameData-ReDefinition-Dashboard-scripts-navball.js) | Navball: a sphere seen from the front, turned by the vessel's attitude. |
| [pages.js](GameData-ReDefinition-Dashboard-scripts-pages.js) | The scene pages' shared helpers, published as window.Pages for menu.js, ksc.js and editor.js. |
| [widget.js](GameData-ReDefinition-Dashboard-scripts-widget.js) | The dashboard's flight panels, its link to the mod and its demo; it shows the scene pages (menu.js, ksc.js, editor.js) in their scenes and gives them window.Dashboard. |
| [Deferred.cfg](GameData-ReDefinition-Mods-Deferred.cfg) | Deferred (GPL-3.0, Ghassen Lahmar): its settings as ReDefinition bundles them. |
| [DistantObject.cfg](GameData-ReDefinition-Mods-DistantObject.cfg) | Distant Object Enhancement /L (SKL 1.0 or GPL-2.0): its settings as ReDefinition bundles them. |
| [EVE.cfg](GameData-ReDefinition-Mods-EVE.cfg) | EVE Redux (MIT) in the build with raymarched volumetric clouds: its cloud quality settings as ReDefinition bundles them. |
| [Firefly.cfg](GameData-ReDefinition-Mods-Firefly.cfg) | Firefly (GPL-3.0, MirageDev): its settings as ReDefinition bundles them. |
| [KSP.cfg](GameData-ReDefinition-Mods-KSP.cfg) | KSP's own settings (KSP 1.12.5, decompiled): every control of its settings screen, as its SettingsScreenSetup in sharedassets3.assets lists them, with KSP's defaults from GameSettings.SetDefaultValues, except four ReDefinition recommends, each noted where it stands. |
| [Parallax.cfg](GameData-ReDefinition-Mods-Parallax.cfg) | Parallax Continued (All Rights Reserved, Gameslinx): its settings as ReDefinition bundles them. |
| [PersistentRotation.cfg](GameData-ReDefinition-Mods-PersistentRotation.cfg) | Persistent Rotation Upgraded (GPL-3.0, Markus Appel, linuxgurugamer): its settings as ReDefinition bundles them. |
| [Scatterer.cfg](GameData-ReDefinition-Mods-Scatterer.cfg) | Scatterer (GPL-3.0, Ghassen Lahmar): its main settings as ReDefinition bundles them. |
| [TUFX.cfg](GameData-ReDefinition-Mods-TUFX.cfg) | TUFX (GPL-3.0 except where noted): its scene profiles as ReDefinition bundles them. |
| [Waterfall.cfg](GameData-ReDefinition-Mods-Waterfall.cfg) | Waterfall (CC BY-NC-SA 4.0): its settings as ReDefinition bundles them. |
| [LegGrip.cfg](GameData-ReDefinition-Patches-LegGrip.cfg) | A grip choice for every landing leg whose tyre friction KSP holds at its own (ModuleWheelBase with wheelType LEG and autoFrictionAvailable False), as the grip pads have one (src/Hud/ReDefinitionLegGrip.cs). |
| [ParallaxGrassCapacity.cfg](GameData-ReDefinition-Patches-ParallaxGrassCapacity.cfg) | Room for all of Kerbin's grass clumps Parallax places in view. |
| [ReDefinition-Profiles.cfg](GameData-ReDefinition-Profiles-ReDefinition-Profiles.cfg) | ReDefinition's graphics profiles: Low, Medium, High, Ultra, Max. |
