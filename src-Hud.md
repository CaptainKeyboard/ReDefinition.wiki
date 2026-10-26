# Hud

The additions to KSP's flight interface, its staging stack, its space centre and its time panel,
mostly one `KSPAddon` per feature, and many with a flight switch.

## Start here

| File | Read it for |
|---|---|
| [`src/Hud/FlightUiSwitch.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FlightUiSwitch.cs) | `FlightUiSwitch.On`: how every feature asks whether it is on. |
| [`src/Hud/Panel/FlightPanel.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs) | The maneuver panel with the player's profiles in place of the orbit tabs. |
| [`src/Hud/Panel/FlightProfiles.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightProfiles.cs) | The situations, the six built-in profiles and where they are kept. |
| [`src/Hud/Readouts/ReadoutCatalog.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutCatalog.cs) | The values the panel can show. |
| [`src/Hud/RoundGauge.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs) | The round gauge and its modes. |
| [`src/Hud/WorldButton.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/WorldButton.cs) | A button that stands in the world, used by the space centre's buttons. |
| [`src/Hud/StageInfoColumns.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs) | The stage details in two columns, chosen in the delta-v tools. |

## What it does

- `Panel` replaces KSP's orbit tabs with one tab per profile, switches to the profile of the
  vessel's situation, and opens an editor window for the profiles.
- `Readouts` works out the values: `ReadoutFrame` takes the vessel once per refresh, and
  `ReadoutMath` holds the sums.
- `RoundGauge` and `GaugeReadings` show one value of the situation on a digital gauge.
- `NavballDrag`, `NavballSpeeds` and `NavballDockingMarker` move the navball and add the speeds and
  the docking marker.
- `StageInfoColumns`, `DeltaVTools`, `IconColumnsLayout` and `StageGroupFields` change the
  staging stack's details, in flight and in the editors.
- `AssemblyReturn`, `SpaceCentreButtons`, `KscButtons`, `FacilitySpot` and `WorldButton` put
  buttons over the space centre's buildings.
- `TimeWarpBar` and `TimeWarpButton` add Better Time Warp's button to the time panel.
- `AutoAltimeter`, `FlightStartMode`, `Impact`, `HudTooltips`, `CrewSlotButtons` and
  `ReDefinitionLegGrip` are smaller changes of one control or one part.

The area is a stop on [The features on screen](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-game-ui.md).
The player's side: [the flight panel](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/player/flight-panel.md),
[the navball](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/player/navball.md) and
[stage details](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/player/stage-details.md).

## What it uses and what uses it

It uses Core, Engineer, Modules, Ui and Window.
Engineer, Modules and Window name it.

## Rules of the area

- A feature with a flight switch asks `FlightUiSwitch.On` with its setting. It counts as on where
  the add-on is not there to say.
- [`src/Hud/Panel/FlightPanel.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs) installs its Harmony hooks once at the game's start
  (`FlightPanelHooks`), before any flight scene's panel starts.
- The six built-in profiles are never deleted, so the panel always has one to switch to
  (`FlightProfile.Builtin`). The player's profiles live in `flightpanel.cfg` in the mod's `PluginData` folder.
- [`src/Hud/Readouts/ReadoutMath.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs) stays free of Unity and KSP. `ReadoutMathTests` tests it.
- [`src/Hud/StageGroupFields.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageGroupFields.cs) reads KSP's private fields through refs, without a `FieldInfo`'s
  boxing, and the ref is null where `StageGroup` has no such field.
- [`src/Hud/HeldVessel.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HeldVessel.cs) holds the vessel a static cache was worked out for without keeping it
  alive.

784 elements in 32 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Engineer](src-Engineer), [Modules](src-Modules), [Ui](src-Ui), [Window](src-Window)

**Used by:** [Engineer](src-Engineer), [Modules](src-Modules)

| File | What it is |
|---|---|
| [AssemblyReturn.cs](src-Hud-AssemblyReturn.cs) | A button on the space centre's assembly building while the vessel stands on the ground near it (docs/player/flight-panel.md): a click, after a question, goes back to that building. |
| [AutoAltimeter.cs](src-Hud-AutoAltimeter.cs) | The altimeter switches itself between the height above sea level and above the ground, while the setting says so (OwnSettings.AutoAltimeter). |
| [CrewSlotButtons.cs](src-Hud-CrewSlotButtons.cs) | The crew portraits' buttons that add and remove a portrait slot, which KSP labels "\|&lt;" and "&gt;\|" (KerbalPortraitGallery: GalleryAddSlotBtn and GalleryRemSlotBtn). |
| [DeltaVTools.cs](src-Hud-DeltaVTools.cs) | The tools as the comment on DeltaVToolsEditor has them, in the editors and in flight. |
| [FacilitySpot.cs](src-Hud-FacilitySpot.cs) | Where a button over one of the space centre's buildings stands in flight (AssemblyReturn, SpaceCentreButtons). |
| [FlightStartMode.cs](src-Hud-FlightStartMode.cs) | The flight scene starts in KSP's maneuver mode rather than its staging mode, while the setting says so (OwnSettings.FlightStartsInManeuverMode). |
| [FlightUiSwitch.cs](src-Hud-FlightUiSwitch.cs) | Whether a feature of the flight UI is on (OwnSettings, OurModules.FlightUi): as the settings have it, and on where the add-on is not there to say. |
| [GaugeReadings.cs](src-Hud-GaugeReadings.cs) | The round gauge's figures from plain numbers (RoundGauge reads them from the game): what the digits say and where the arc stands, on scales that are fixed for each figure. |
| [HeldVessel.cs](src-Hud-HeldVessel.cs) | A vessel a static cache was worked out for, held without keeping it, and the parts it hangs on to, alive once its scene is gone. |
| [HudTooltips.cs](src-Hud-HudTooltips.cs) | The tooltips both scenes share: the staging stack's and the delta-v tools' button, checked twice a second. |
| [IconColumnsLayout.cs](src-Hud-IconColumnsLayout.cs) | A layout of a stage's part icons between KSP's one column and two columns, blended by `Blend` from 0 (one column, as KSP's vertical layout lays them) to 1 (two columns, filled left to right). |
| [Impact.cs](src-Hud-Impact.cs) | When a vessel's path meets the ground. |
| [KscButtons.cs](src-Hud-KscButtons.cs) | The space centre's facility buttons (Buttons\_VAB, Buttons\_SPH, ... |
| [NavballDockingMarker.cs](src-Hud-NavballDockingMarker.cs) | Where to point the nose to dock: while a docking port is the target, a marker on the navball stands in the direction into that port, the opposite of the way it faces (ModuleDockingNode.nodeTransform.forward). |
| [NavballDrag.cs](src-Hud-NavballDrag.cs) | The navball moved sideways by dragging its show/hide button (docs/player/navball.md). |
| [NavballSpeeds.cs](src-Hud-NavballSpeeds.cs) | The vessel's vertical and horizontal speed under the navball's SAS modes, on its left. |
| [FlightPanel.cs](src-Hud-Panel-FlightPanel.cs) | The flight panel in a flight scene, as the comment above describes: its tabs, its widening and its switching. |
| [FlightPanelEditor.cs](src-Hud-Panel-FlightPanelEditor.cs) | The window the flight panel's pencil opens. |
| [FlightProfiles.cs](src-Hud-Panel-FlightProfiles.cs) | The flight panel's profiles as the player keeps them, in PluginData/flightpanel.cfg, for every save; the defaults where there is no file. |
| [ProfileTab.cs](src-Hud-Panel-ProfileTab.cs) | One profile of the flight panel, as a tab of KSP's maneuver panel. |
| [ReDefinitionLegGrip.cs](src-Hud-ReDefinitionLegGrip.cs) | A landing leg's grip chosen as a grip pad's is (Breaking Ground's ModulePhysicMaterial, docs/player/leg-grip.md). |
| [ReadoutCatalog.cs](src-Hud-Readouts-ReadoutCatalog.cs) | Every value the flight panel can show, grouped as players look for them. |
| [ReadoutFrame.cs](src-Hud-Readouts-ReadoutFrame.cs) | What the readouts read, taken once per refresh: the active vessel, its orbit and body, its target, and the heavier sums, each worked out on first use and kept for the refresh. |
| [ReadoutMath.cs](src-Hud-Readouts-ReadoutMath.cs) | The sums behind the readouts that need no game: free of Unity and KSP, tested (ReadoutMathTests). |
| [RoundGauge.Readings.cs](src-Hud-RoundGauge.Readings.cs) | What the round gauge reads for each mode, from the vessel and KSP's delta-v simulation, and the log of what it shows. |
| [RoundGauge.cs](src-Hud-RoundGauge.cs) | KSP's vertical speed gauge made a digital gauge: the vertical speed stands at the navball (NavballSpeeds). |
| [SpaceCentreButtons.cs](src-Hud-SpaceCentreButtons.cs) | Buttons over the space centre's other buildings while the vessel stands on its launch site and has not moved yet (Vessel.Situations.PRELAUNCH), beside the assembly building's (AssemblyReturn). |
| [StageGroupFields.cs](src-Hud-StageGroupFields.cs) | KSP's private fields of a stage in the staging list (StageGroup), read and written without a FieldInfo's boxing: several are read for every stage in every frame. |
| [StageInfoColumns.cs](src-Hud-StageInfoColumns.cs) | The stage details in columns, as the comment on StageInfoColumnsEditor has them, in the editors and in flight. |
| [TimeWarpBar.cs](src-Hud-TimeWarpBar.cs) | The copy of the MET button at the end of the warp row (TimeWarpButton). |
| [TimeWarpButton.cs](src-Hud-TimeWarpButton.cs) | Better Time Warp Continued's drop-down button as part of KSP's time panel. |
| [WorldButton.cs](src-Hud-WorldButton.cs) | A button standing in the world, on a canvas of its own in world space that the scene's camera draws with the rest (Canvas.renderMode WorldSpace, on the layer of the vessel's parts). |
