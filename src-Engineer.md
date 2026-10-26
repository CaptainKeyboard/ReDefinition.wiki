# Engineer

The engineer window of the VAB and the SPH: the planner mode with its button and panel, and the
planner that lays out a route and shares the vessel's stages over its legs.

## Start here

| File | Read it for |
|---|---|
| [`src/Engineer/EditorEngineer.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs) | The entry: the planner's button, the mode, and when the vessel is read. |
| [`src/Engineer/EditorReadout.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs) | What the planner takes of the vessel, from KSP's delta-v simulation. |
| [`src/Engineer/PlannerPanel.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs) | The panel KSP brings in and out like its own. |
| [`src/Engineer/Planner/PlannerView.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs) | The plan held and worked out; its other parts are `PlannerView.*.cs`. |
| [`src/Engineer/Planner/PlannerState.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs) | One vessel's plan and where it is kept. |
| [`src/Engineer/Planner/RouteSteps.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs) | The steps between two stops and who flies them. |
| [`src/Engineer/Planner/StageBudget.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs) | Which stage pays for which leg. |

## What it does

- `EditorEngineer` adds the planner button beside KSP's mode buttons and reads the vessel again
  when it changes.
- `EditorReadout` and `StageTable` hold the vessel as KSP's delta-v simulation gives it, with each
  stage's thrust at the surface of each body with air.
- `PlannerPanel` makes the panel as a copy of KSP's crew panel, and `ModeButtonTiles` makes the
  button's tiles from the cargo button's.
- `EditorLaunchButton` puts a launch button over the pad seen through the VAB's door and over the
  runway seen from the SPH.
- `Planner/PlannerView.*.cs` build the rows from KSP's dialog elements: sections, route, bars, fuel
  plan and thrust.
- `Planner/RouteSteps.cs`, `Planner/RoutePlanner.cs` and `Planner/PlannerBodies.cs` turn a route over
  the loaded system's bodies into steps.
- `Planner/StageBudget.cs`, `Planner/StageSim.cs`, `Planner/ClampedLaunch.cs`,
  `Planner/BurnCheck.cs`, `Planner/Turning.cs` and `Planner/SectionRcs.cs` work out what each step
  needs and what the stages give.
- `Planner/PartHighlight.cs` marks parts on the vessel.
- `Planner/PlannerView.Dashboard.cs` gives the dashboard's VAB page the planner's rows and handlers.

The area is a stop on [The features on screen](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-game-ui.md).
More: [the planner's place in the editor](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/README.md) and
[the planner](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/README.md).

## What it uses and what uses it

It uses Core, Hud, Ui and Window.
Dashboard and Hud name it.

## Rules of the area

- The planner's vessel numbers are KSP's delta-v simulation's (`EditorReadout`), so the planner and
  the staging stack never disagree.
- The vessel is read at most once in `EditorEngineer.RefreshInterval`, so that a change and the
  simulation it starts make one or two reads.
- The sums are free of Unity and tested: [`src/Engineer/EngineerFormat.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs),
  [`src/Engineer/StageTable.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs), [`src/Engineer/Planner/RoutePlanner.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs) and the files `BurnCheck`,
  `ClampedLaunch`, `SectionRcs`, `StageBudget`, `StageSim` and `VesselShape` in `Planner`.
- `Planner/PartHighlight.cs` has one marker at a time. Whichever marks parts last takes the other's
  marks away, and nothing is marked while the pointer is on a part of the vessel.
- A plan is kept per vessel name in `planner.cfg` in the mod's `PluginData` folder
  (`PlannerState`).
- The dashboard changes the plan through the handlers the buttons use (`PlannerView.Dashboard.cs`).

1145 elements in 28 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Hud](src-Hud), [Ui](src-Ui), [Window](src-Window)

**Used by:** [Dashboard](src-Dashboard), [Hud](src-Hud)

| File | What it is |
|---|---|
| [EditorEngineer.cs](src-Engineer-EditorEngineer.cs) | The planner in the VAB and the SPH: a mode of the editor beside KSP's own -- parts, actions, crew, cargo -- with a button of its own in their bar (docs/player/planner.md). |
| [EditorLaunchButton.cs](src-Engineer-EditorLaunchButton.cs) | A launch button over the launch pad seen through the VAB's door, and over the runway seen from the SPH (docs/player/planner.md). |
| [EditorReadout.cs](src-Engineer-EditorReadout.cs) | What the planner takes of the vessel in the editor, read from KSP's own delta-v simulation (ShipConstruct.vesselDeltaV, VesselDeltaV, DeltaVStageInfo; decompiled) for the situation its delta-v app holds (DeltaVGlobals.DeltaVAppValues: body, sea level, altitude or vacuum). |
| [EngineerFormat.cs](src-Engineer-EngineerFormat.cs) | How the planner writes its numbers: in the invariant culture, with thousands separators, and in the units KSP's own delta-v app uses -- m/s, kN, tonnes, seconds. |
| [ModeButtonTiles.cs](src-Engineer-ModeButtonTiles.cs) | The planner button's tiles, made in the game from the cargo button's tiles as they are: KSP's own, or a UI theme's such as ZTheme's, which replaces them with flat ones. |
| [BurnCheck.cs](src-Engineer-Planner-BurnCheck.cs) | How long a step's burns in orbit take with the stages that fly them (src/Engineer/README.md). |
| [ClampedLaunch.cs](src-Engineer-Planner-ClampedLaunch.cs) | Stages fired while the vessel still stands on the pad, and the stage that lifts it off, as they burn in flight: together (src/Engineer/README.md). |
| [PartHighlight.cs](src-Engineer-Planner-PartHighlight.cs) | Marks parts on the vessel in the editor, each in its own colour, with KSP's own part highlighter: always on in that colour while marked, back to KSP's default (on mouse-over) after. |
| [PlannerBodies.cs](src-Engineer-Planner-PlannerBodies.cs) | The bodies of the loaded system as the planner needs them (PlannerBody), from FlightGlobals.Bodies: the stock system or whatever Kopernicus loads. |
| [PlannerState.cs](src-Engineer-Planner-PlannerState.cs) | One vessel's plan: its route, with who flies to each destination and the choices for the steps before it, the stages saved or dropped on each step, the margin, whether plane changes count, and the vessel's sections. |
| [PlannerView.Bars.cs](src-Engineer-Planner-PlannerView.Bars.cs) | The bars of the route's steps and of the summary, and the stages' colours. |
| [PlannerView.Dashboard.cs](src-Engineer-Planner-PlannerView.Dashboard.cs) | The planner as the dashboard's VAB page shows and works it (src/Dashboard/EditorTelemetry.cs). |
| [PlannerView.Fuel.cs](src-Engineer-Planner-PlannerView.Fuel.cs) | The planner's fuel plan: its rows, and the heading's summary. |
| [PlannerView.Rows.cs](src-Engineer-Planner-PlannerView.Rows.cs) | The planner's rows, built from KSP's dialog elements, so a UI theme reaches them as it reaches KSP's dialogs. |
| [PlannerView.Sections.cs](src-Engineer-Planner-PlannerView.Sections.cs) | The planner's sections (docs/player/planner.md) are parts of the vessel. |
| [PlannerView.Thrust.cs](src-Engineer-Planner-PlannerView.Thrust.cs) | The planner's thrust section: its rows, and the heading's summary. |
| [PlannerView.ThrustCheck.cs](src-Engineer-Planner-PlannerView.ThrustCheck.cs) | The thrust section's figures and notes, worked out with the budget: per step its stages and burns, how fast what flies it turns, its RCS and electric charge. |
| [PlannerView.cs](src-Engineer-Planner-PlannerView.cs) | The planner (docs/player/planner.md) holds a route from destination to destination, A -&gt; B -&gt; C. |
| [PlannerWidgets.cs](src-Engineer-Planner-PlannerWidgets.cs) | The planner's own dialog elements: buttons with symbols, rows that answer a click, scroll lists as KSP's panels show them, symbols and blocks in a row. |
| [RoutePlanner.cs](src-Engineer-Planner-RoutePlanner.cs) | The delta-v of a route, from the bodies' own gravity, size, rotation, atmosphere and orbits (src/Engineer/README.md). |
| [RouteSteps.cs](src-Engineer-Planner-RouteSteps.cs) | The steps of a route (src/Engineer/README.md). |
| [SectionRcs.cs](src-Engineer-Planner-SectionRcs.cs) | The RCS of a group of parts as a stage starts or after it burnt (-1 for none). |
| [StageBudget.cs](src-Engineer-Planner-StageBudget.cs) | Which of the vessel's stages pays for which step of the route (src/Engineer/README.md). |
| [StageSim.cs](src-Engineer-Planner-StageSim.cs) | The vessel's stages worked out as KSP's delta-v simulation does (src/Engineer/README.md), with one difference: engines that breathe air do not burn in the stages. |
| [Turning.cs](src-Engineer-Planner-Turning.cs) | How fast what flies a step can turn (docs/player/planner.md) is the time to turn it by 90 degrees about its pitch or yaw axis, whichever is slower. |
| [VesselShape.cs](src-Engineer-Planner-VesselShape.cs) | The sections of the vessel as parts of it (src/Engineer/README.md). |
| [PlannerPanel.cs](src-Engineer-PlannerPanel.cs) | The planner (docs/player/planner.md) as a fifth panel of the editor, made as KSP's crew panel is. |
| [StageTable.cs](src-Engineer-StageTable.cs) | The rocket equation and the propellant thrusters can burn, as the planner works with them. |
