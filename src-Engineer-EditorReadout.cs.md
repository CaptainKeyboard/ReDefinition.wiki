# src/Engineer/EditorReadout.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs)

## class `ReDefinition.Engineer.EditorReadout`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L14)

What the planner takes of the vessel in the editor, read from KSP's own
delta-v simulation (ShipConstruct.vesselDeltaV, VesselDeltaV,
DeltaVStageInfo; decompiled) for the situation its delta-v app holds
(DeltaVGlobals.DeltaVAppValues: body, sea level, altitude or vacuum). KSP
shows the same numbers in its staging stack and its delta-v app, so the
two never disagree. Worked out here beside it: every part as the planner
takes it, and each stage's thrust at the surface of each body with air.

### field `ReDefinition.Engineer.EditorReadout.Stages`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L17)

In KSP's order, stage 0 first.

### field `ReDefinition.Engineer.EditorReadout.PartFacts`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L20)

Every part as the planner finds the lander and the capsule by it
(VesselShape).

### field `ReDefinition.Engineer.EditorReadout.Sim`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L24)

The parts as the planner's own simulation takes them (StageSim), and per
resource its density in tonnes per unit; null where no engine breathes air
and KSP's stages are the planner's.

### field `ReDefinition.Engineer.EditorReadout.Density`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorReadout.WetMass`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L28)

The vessel's mass with its resources, its crew and their inventory, in tonnes.

### field `ReDefinition.Engineer.EditorReadout.FuelMass`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L30)

The resources in it, without crew (ShipConstruct.GetShipMass).

### field `ReDefinition.Engineer.EditorReadout.ElectricCharge`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L32)

The electric charge the vessel holds as it starts, in units.

### field `ReDefinition.Engineer.EditorReadout.HasShip`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L33)

(with the comment of the run above)

### property `ReDefinition.Engineer.EditorReadout.StockOff`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L39)

KSP's delta-v simulation switched off, in settings.cfg
(GameSettings.DELTAV\_CALCULATIONS\_ENABLED) or by a mod
(DeltaVGlobals.DisableStockSimluations): it then makes no stages
(VesselDeltaV.EnableStockSimluation; decompiled).

### method `ReDefinition.Engineer.EditorReadout.Read`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L45)

Read again: the stock simulation runs by itself as the vessel changes.

### method `ReDefinition.Engineer.EditorReadout.FactsOf(List<Part>,List<DeltaVPartInfo>)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L86)

Every part as the planner finds the lander and the capsule by it: its place
in the part tree, what it is, and its masses from KSP's simulation
(DeltaVPartInfo.decoupleStage, stageFuelMass). Landing legs are wheels of
the LEG type (ModuleWheelBase.wheelType); a docking port separates by its
ModuleDockingNode, a radial decoupler by ModuleAnchoredDecoupler, any other
decoupler by ModuleDecouple.

### method `ReDefinition.Engineer.EditorReadout.Aboard(Part)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L193)

The kerbals in a part's seats in the crew manifest, which keys its parts by
their craftID (VesselCrewManifest.GetPartCrewManifest; decompiled).

### method `ReDefinition.Engineer.EditorReadout.RcsOn(ModuleRCS)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L207)

An RCS thruster that fires: its module on and its RCS switched on in the
part's menu (ModuleRCS.rcsEnabled).

### method `ReDefinition.Engineer.EditorReadout.AddRcsSources(Part,ResourceFlowMode,List<Part>,HashSet<Part>)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L217)

The parts a thruster on `part` draws a propellant of flow mode `mode` from,
as Part.GetConnectedResourceTotals takes them. They are its crossfeed set,
which the editor builds for its simulation (ShipConstruct: PartSet.BuildPartSets
with Simulate, into Part.simulationCrossfeedPartSet; decompiled), the
whole vessel, or the part itself.

### method `ReDefinition.Engineer.EditorReadout.Shape(Part,Transform,PartFacts)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L253)

Fills `fact` with where a part sits, how large it is, and what it turns the vessel with
(Turning), in the frame of the vessel's root part.
It reads the centre of mass (Part.CoMOffset) and the box round the colliders' bounds.
It reads the reaction wheels (ModuleReactionWheel: PitchTorque, RollTorque, YawTorque at
authorityLimiter percent).
It reads each RCS nozzle (ModuleRCS: the thruster transforms by
thrusterTransformName, pushing along -up, or -forward with useZaxis, with
thrusterPower at thrustPercentage percent, for the axes enabled).
It reads the gimballing engines (ModuleGimbal: gimbalRange, or the smallest of its
per-direction ranges where set, at gimbalLimiter percent, unless locked;
ModuleEngines: maxThrust at thrustPercentage percent).
Decompiled.

### method `ReDefinition.Engineer.EditorReadout.AirResources(List<Part>)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L320)

The resources engines take in from the air: IntakeAir, as KSP's simulation
knows it (DeltaVGlobals.PropellantsToIgnore), and whatever the vessel's
intakes gather (ModuleResourceIntake.resourceName), a mod's own air.

### method `ReDefinition.Engineer.EditorReadout.BreathesAir(List<Part>,HashSet<string>)`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L331)

Whether an engine on the vessel burns one of the air resources: only then does the planner simulate the stages itself.

### method `ReDefinition.Engineer.EditorReadout.TopStart(List<StageRow>)`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L342)

The mass KSP's simulation starts from: its first stage's.

### method `ReDefinition.Engineer.EditorReadout.SimOf(List<Part>,List<PartFacts>,HashSet<string>,Dictionary<string,double>,double)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L361)

Every part as StageSim takes it, in the order of `facts`: its place, how
fuel crosses it, its resources that can flow, and its engine's rocket and
air-breathing modes. A fuel line (CModuleFuelLine on a CompoundPart) feeds
its target from the part it is attached to. `start`: KSP's start mass; what
it counts beyond the parts and their resources (the crew) goes to the root
part.

### method `ReDefinition.Engineer.EditorReadout.EnginesOf(Part,HashSet<string>,SimPart)`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L426)

The part's rocket mode and air-breathing mode: a multi-mode engine's two
(the air-breathing one that goes furthest), else the first engine, as KSP
counts it; not a motor KSP leaves out.

### method `ReDefinition.Engineer.EditorReadout.ModeOf(ModuleEngines,bool,HashSet<string>)`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L452)

One of an engine's modes as the planner's simulation takes it. It holds the thrust at the thrust limiter and
the Isp (in the air near the ground for a jet, in vacuum for a rocket). It holds the propellants of mass, the
thrust at each body's surface with air (with oxygen for a jet) and a jet's top Mach.
It is null where the mode gives no thrust or burns nothing of mass.

### method `ReDefinition.Engineer.EditorReadout.FlowOf(ResourceFlowMode)`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L483)

KSP's flow mode as the planner's simulation takes it: no flow stays in its part, the stack modes follow crossfeed,
the rest reach the whole vessel.

### method `ReDefinition.Engineer.EditorReadout.HasThrust(Part)`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L502)

An engine KSP's delta-v simulation counts: not a motor that gives no thrust
of its own (a tank's separation motor, an escape tower), unless the player
includes it (ModuleEngines.nonThrustMotor, includeinDVCalcs; VesselDeltaV,
decompiled).

### method `ReDefinition.Engineer.EditorReadout.AddMix(Dictionary<string,Dictionary<string,double>>,List<Propellant>,double)`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L512)

Per propellant, its share by mass of the flow of thrusters whose thrust over
Isp is `weight` (so proportional to their mass flow): its ratio times its
density over the mix's. Resources of no mass (electric charge) take none.

### method `ReDefinition.Engineer.EditorReadout.RowOf(DeltaVStageInfo)`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L536)

One stage of KSP's simulation as a row of the planner, for the situation the delta-v app holds.

### method `ReDefinition.Engineer.EditorReadout.ElectricRate(DeltaVStageInfo)`

[line 562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L562)

The electric charge the stage's engines burn at full thrust, in units per second.
Each engine's mass flow (thrust over Isp) is shared out over its propellants by
ratio and density, which gives the charge, of no mass, its units by ratio.

### method `ReDefinition.Engineer.EditorReadout.Solid(DeltaVStageInfo)`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L587)

Every engine of the stage burns out once lit: none can be shut down or
throttled.

### method `ReDefinition.Engineer.EditorReadout.Situation`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L599)

The situation KSP's delta-v app holds; vacuum where its body has no air.

### method `ReDefinition.Engineer.EditorReadout.SurfaceThrust(StageRow,DeltaVStageInfo)`

[line 611](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorReadout.cs#L611)

The stage's thrust at the surface of each body with air, as KSP gives it at
the sea level of its delta-v app's body (DeltaVEngineInfo.CalculateThrustVector:
ModuleEngines.MaxThrustOutputAtm at the body's atmPressureASL,
atmosphereTemperatureSeaLevel and atmDensityASL; decompiled).

