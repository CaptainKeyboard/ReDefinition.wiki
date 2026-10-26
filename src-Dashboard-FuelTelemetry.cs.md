# src/Dashboard/FuelTelemetry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs)

## class `ReDefinition.Dashboard.FuelTelemetry`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L18)

What the dashboard's resource tapes mark: where on each tape engines run dry, and whether an
engine lit now is empty. Where they run dry comes from the planner's own simulation (StageSim)
run on the vessel as it flies. The stages lit by now count as the current one, and an engine
switched off is left out. Each time rocket engines run dry, the tape marks the vessel's total
of every propellant they burn then, in units, as r.resource counts it. It needs KSP's delta-v
simulation for the stage each part is dropped in (VesselDeltaV.PartInfo, decoupleStage), and
without it nothing is marked. Empty means an engine lit (ModuleEngines.EngineIgnited, which a
solid booster stays) that reaches none of a propellant it burns, air aside
(Propellant.totalResourceAvailable, which the engine updates every physics frame while lit, or
isDeprived as it flames out; decompiled). It marks every propellant the engine burns.

### constant `ReDefinition.Dashboard.FuelTelemetry.DryInterval`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L21)

The simulation is run again after this many seconds.

### constant `ReDefinition.Dashboard.FuelTelemetry.Thrown`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L23)

Less of a resource than this, in units, dropped with parts is none.

### field `ReDefinition.Dashboard.FuelTelemetry.dryVessel`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L26)

The vessel the run-dry marks were last simulated for, when (Time.unscaledTime), and the marks per propellant.

### field `ReDefinition.Dashboard.FuelTelemetry.dryAt`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FuelTelemetry.dry`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FuelTelemetry.emptyVessel`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L31)

The vessel and frame the empty propellants were last found for, and those propellants.

### field `ReDefinition.Dashboard.FuelTelemetry.emptyFrame`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Dashboard.FuelTelemetry.empty`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L33)

(with the comment of the run above)

### method `ReDefinition.Dashboard.FuelTelemetry.Dry(Vessel,string[])`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L37)

r.engineDry[name]: the totals of that propellant at which engines run dry, simulated again at most
every DryInterval; an empty list where none do.

### method `ReDefinition.Dashboard.FuelTelemetry.Empty(Vessel,string[])`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L51)

r.engineEmpty[name]: whether an engine lit now that burns that propellant is empty; found once a frame.

### method `ReDefinition.Dashboard.FuelTelemetry.FindEmpty(Vessel)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L64)

Fills `empty` with every propellant, air aside, of each lit engine that reaches none of one of them.

### method `ReDefinition.Dashboard.FuelTelemetry.Simulate(Vessel)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L88)

Fills `dry` from the planner's simulation of the vessel as it flies (Marks); left empty where KSP's
delta-v simulation has no drop stage for every part.

### method `ReDefinition.Dashboard.FuelTelemetry.Marks(List<SimPart>,IDictionary<string,double>,int,ICollection<int>,IDictionary<string,double>)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FuelTelemetry.cs#L138)

Per propellant, the totals of it at which engines burning it run dry, in order: `total` (the
vessel's, every part's, a locked tank's too) less what the simulation burns of it by then.
None once parts holding any of it are dropped first: the total then is no longer the one on
the tape. The parts staged by now (activated at `currentStage` or above) are lit with it,
those in `off` not at all. Free of Unity, tested.

