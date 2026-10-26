# src/Engineer/Planner/StageSim.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs)

### enum `ReDefinition.Engineer.SimFlow`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L10)

How a resource flows to what burns it (PartResourceDefinition.resourceFlowMode,
or a propellant's own): from its own part, from the parts reachable through
crossfeed, or from any part.

### enum member `ReDefinition.Engineer.SimFlow.Own`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L13)

Own: from its own part only; Stack: through crossfeed and fuel lines; Vessel: from any part.

### enum member `ReDefinition.Engineer.SimFlow.Stack`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L14)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.SimFlow.Vessel`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L15)

(with the comment of the run above)

### class `ReDefinition.Engineer.SimPropellant`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L19)

One propellant an engine mode burns.

### field `ReDefinition.Engineer.SimPropellant.Name`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L22)

The resource's name, its share of the mix in units (Propellant.ratio), and how it flows to the engine.

### field `ReDefinition.Engineer.SimPropellant.Ratio`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimPropellant.Flow`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L24)

(with the comment of the run above)

### class `ReDefinition.Engineer.SimEngine`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L34)

One engine mode: its thrust in vacuum at its thrust limit, in kN, its Isp in
vacuum, the propellants it burns that have mass (not the air it takes in, not
electric charge, which KSP's simulation leaves out as well), its thrust at the
surface of each body with air, and whether it burns out once lit. An
air-breathing mode: its thrust standing at the launch body's sea level (set
from ThrustAtSurface for the body, AirLaunch.Plan), its Isp there, and the
Mach number it can push the vessel to (AirLaunch.MachLimit).

### field `ReDefinition.Engineer.SimEngine.Thrust`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L38)

In kN and seconds; the propellants of mass; the thrust at each body's surface with air, by the body's name; whether
it burns out once lit; for an air-breathing mode, the Mach number it reaches.

### field `ReDefinition.Engineer.SimEngine.Isp`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimEngine.Propellants`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimEngine.ThrustAtSurface`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimEngine.Solid`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimEngine.Mach`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L43)

(with the comment of the run above)

### class `ReDefinition.Engineer.SimPart`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L47)

One part as the planner's simulation takes it, by its index in the vessel's part list.

### field `ReDefinition.Engineer.SimPart.Parent`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L50)

The parent's index in the part tree, -1 for the root, and the children's indices.

### field `ReDefinition.Engineer.SimPart.Children`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimPart.FuelLineSources`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L53)

Parts whose fuel lines end here.

### field `ReDefinition.Engineer.SimPart.Crossfeed`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L56)

Whether fuel crosses through it; the stage that decouples it, -1 for none; the stage that activates it
(Part.inverseStage); whether it is a launch clamp, which never flies.

### field `ReDefinition.Engineer.SimPart.DecoupleStage`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimPart.ActivatesAt`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimPart.Clamp`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimPart.Fixed`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L62)

In tonnes: the part without the resources that can flow, and per resource
the amount that can (a locked tank's counts to Fixed).

### field `ReDefinition.Engineer.SimPart.Amount`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Engineer.SimPart.Rocket`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L65)

The rocket mode KSP's simulation counts, and an air-breathing mode.

### field `ReDefinition.Engineer.SimPart.Air`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L66)

(with the comment of the run above)

### class `ReDefinition.Engineer.StageSim`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L88)

The vessel's stages worked out as KSP's delta-v simulation does
(docs/development/planner.md), with one difference: engines that breathe air
do not burn in the stages. KSP gives them no thrust in vacuum and lets them
drain the liquid fuel they reach, which leaves the rockets sharing those tanks
nothing. Instead, where the route starts on a body with oxygen, the
air-breathing engines lit first burn as the vessel lifts off (`AirDeltaV`, the
part of the launch they fly), before any stage: a row of their own, numbered
one above the highest stage, taking the liquid fuel they reach at their Isp.
The stages then burn what is left, rocket modes only (a RAPIER's closed
cycle).

The flow follows tools/craft\_stages.py, which matches KSP's figures for the
stock crafts: a stage drops the parts it decouples, lights the rocket engines
activated by then that still reach every propellant, and burns until they
are dry or the engines the next stage drops are. A resource is drawn from its
own part, from the parts reachable through crossfeed and fuel lines, or from
any part, as its flow mode says, and there from the parts dropped soonest,
evenly. Worked out from event to event, each time a tank runs dry. Free of
Unity, tested.

### class `ReDefinition.Engineer.StageSim.Row`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L91)

One stage, or the air-breathing engines' row, as the simulation works it out.

### field `ReDefinition.Engineer.StageSim.Row.Number`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L96)

The stage's number, one above the highest stage for the air-breathing row; its masses as it starts and ends, in
tonnes; its delta-v, its thrust in kN and its burn time in seconds; whether it is the air-breathing row; whether
only solid engines burn in it; and its thrust at each body's surface with air, by the body's name.

### field `ReDefinition.Engineer.StageSim.Row.StartMass`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.EndMass`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.DeltaV`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.Thrust`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.BurnTime`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.Air`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.Solid`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Row.ThrustAtSurface`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L104)

(with the comment of the run above)

### class `ReDefinition.Engineer.StageSim.Result`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L108)

The rows worked out, what each part burns in them, and where rocket engines ran dry.

### field `ReDefinition.Engineer.StageSim.Result.Rows`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L111)

In the order they burn: the air-breathing row first, then the stages from the highest number down.

### field `ReDefinition.Engineer.StageSim.Result.Fuel`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L114)

Per part, by row number: the mass of its resources as the row starts and
as it ends, where it burns any.

### field `ReDefinition.Engineer.StageSim.Result.AirRow`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L116)

The row of the air-breathing engines; null for none.

### field `ReDefinition.Engineer.StageSim.Result.Dry`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L118)

Each time rocket engines run dry in the stages, in order.

### class `ReDefinition.Engineer.StageSim.Dry`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L124)

Rocket engines running dry: the propellants they burn, and what is left
then of each resource that can flow, in units: in the parts still attached,
and what the parts dropped by then held as they went.

### field `ReDefinition.Engineer.StageSim.Dry.Propellants`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L128)

The propellants of the engines run dry; per resource, what the attached parts still hold and what the dropped
parts held.

### field `ReDefinition.Engineer.StageSim.Dry.Left`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L129)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Dry.Dropped`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L130)

(with the comment of the run above)

### constant `ReDefinition.Engineer.StageSim.G0`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L135)

Standard gravity, for the exhaust speed from Isp; the longest a stage is burnt, in seconds, and the most events
worked out per stage, so that a burn that never ends stops; and the amount, in units, that counts as none.

### constant `ReDefinition.Engineer.StageSim.MaxTime`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L136)

(with the comment of the run above)

### constant `ReDefinition.Engineer.StageSim.MaxEvents`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L137)

(with the comment of the run above)

### constant `ReDefinition.Engineer.StageSim.Empty`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L138)

(with the comment of the run above)

### method `ReDefinition.Engineer.StageSim.LaunchMach(IList<SimPart>)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L143)

The fastest air-breathing engine lit first, by the Mach number it reaches;
0 for none. The engines lit first: those activated with the first stage
that lights any engine, as AirPhase takes them.

### method `ReDefinition.Engineer.StageSim.Run(IList<SimPart>,IDictionary<string,double>,double,string)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L157)

`density`: per resource, in tonnes per unit. `airDeltaV`: what the
air-breathing engines lit first fly of the launch, 0 for none. `launchBody`:
the body's name, for their thrust there.

### method `ReDefinition.Engineer.StageSim.AirPhase(State,HashSet<int>,int,double,string,Result)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L234)

The air-breathing engines lit first, on whatever is attached as the vessel
starts, burning at their Isp until they have flown `airDeltaV` or run dry.

### method `ReDefinition.Engineer.StageSim.Record(Result,HashSet<int>,double[],double[],int)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L283)

For each attached part whose resources lost mass, that mass before and after, under the row's number.

### class `ReDefinition.Engineer.StageSim.Draw`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L290)

One resource drawn from one part, in units per second.

### field `ReDefinition.Engineer.StageSim.Draw.Part`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L293)

The part's index, the resource's name, and the units drawn per second.

### field `ReDefinition.Engineer.StageSim.Draw.Resource`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L294)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.Draw.Rate`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L295)

(with the comment of the run above)

### class `ReDefinition.Engineer.StageSim.State`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L299)

What each part holds as the simulation goes on, and how resources flow to the engines.

### field `ReDefinition.Engineer.StageSim.State.Parts`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L302)

The parts; per resource, its density in tonnes per unit; per part, the units of each resource it holds now.

### field `ReDefinition.Engineer.StageSim.State.density`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L303)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageSim.State.amount`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L304)

(with the comment of the run above)

### constructor `ReDefinition.Engineer.StageSim.State.State(IList<SimPart>,IDictionary<string,double>,Dictionary<string,double>[])`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L307)

Over the parts, holding `amount`, which it changes as the engines burn.

### method `ReDefinition.Engineer.StageSim.State.Density(string)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L315)

Tonnes per unit; 0 for a resource of no mass or not known.

### method `ReDefinition.Engineer.StageSim.State.Held(int,string)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L322)

The units of the resource the part holds now.

### method `ReDefinition.Engineer.StageSim.State.Mass(HashSet<int>)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L329)

What the attached parts weigh now, in tonnes: their fixed mass and their resources.

### method `ReDefinition.Engineer.StageSim.State.FuelOf(HashSet<int>)`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L341)

Per part, the mass of its resources now, in tonnes; 0 for parts not attached.

### method `ReDefinition.Engineer.StageSim.State.DryOf(List<int>,HashSet<int>)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L350)

What is recorded as the engines run dry: their propellants, and what is left of each resource, attached and dropped.

### method `ReDefinition.Engineer.StageSim.State.Feeds(HashSet<int>,int,SimEngine)`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L370)

Every propellant reaches the engine.

### method `ReDefinition.Engineer.StageSim.State.Demand(HashSet<int>,int,SimEngine,double,List<Draw>)`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L380)

The engine's draw at full thrust times `share`, split evenly over its
sources: its mass flow over its propellants by ratio and density.

### method `ReDefinition.Engineer.StageSim.State.TimeToDry(List<Draw>)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L403)

The seconds until the first of the drawn parts runs dry of its resource; 0 where nothing is drawn.

### method `ReDefinition.Engineer.StageSim.State.Take(List<Draw>,double)`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L412)

Burns `seconds` of the draws; the mass burnt, in tonnes.

### method `ReDefinition.Engineer.StageSim.State.Sources(HashSet<int>,int,SimPropellant)`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L427)

Where the propellant comes from: of the parts it can flow from that hold
any, those dropped soonest.

### method `ReDefinition.Engineer.StageSim.State.Reachable(HashSet<int>,int)`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L442)

The part itself and every attached part reached from it through parts
that let fuel cross, along the part tree and the fuel lines.

### class `ReDefinition.Engineer.AirLaunch`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L472)

The air-breathing engines' part of the launch (docs/development/planner.md),
and the planner's stages with them. Free of Unity, tested.

### constant `ReDefinition.Engineer.AirLaunch.HighAir`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L477)

The pressure, as a share of the body's at sea level, the speed of sound is
taken at (PlannerBody.SpeedOfSound): about where jets are left behind for
rockets, some 20 km up on Kerbin.

### constant `ReDefinition.Engineer.AirLaunch.LastMach`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L479)

How far and in what steps the thrust curve is searched, and the peak's Mach below which an engine is held to Mach 1.

### constant `ReDefinition.Engineer.AirLaunch.MachStep`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L480)

(with the comment of the run above)

### constant `ReDefinition.Engineer.AirLaunch.TransonicPeak`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L481)

(with the comment of the run above)

### method `ReDefinition.Engineer.AirLaunch.MachLimit(Func<double,double>)`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L488)

How fast an air-breathing engine takes the vessel, as a Mach number, from
its thrust over Mach (ModuleEngines.velCurve): where the thrust falls to
half its peak, past the peak, else where the curve ends. Drag rises steeply through Mach 1, which an
engine whose thrust peaks below Mach 1.5 does not push through: Mach 1 at
most there.

### method `ReDefinition.Engineer.AirLaunch.Share(PlannerBody,double)`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L521)

The part of the launch into the body's low orbit (RoutePlanner.Launch) the
air-breathing engines fly: in the share of the orbital speed (less the
ground's own) they reach. 0 where the air holds no oxygen.

### method `ReDefinition.Engineer.AirLaunch.Plan(IList<StageRow>,IList<PartFacts>,IList<SimPart>,IDictionary<string,double>,PlannerBody,string,int)`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageSim.cs#L536)

The stages the planner budgets with. KSP's (`rows`) where no engine breathes
air; otherwise StageSim's, with the air-breathing engines' row where the
route lifts off from `launch` (null where it does not start on a surface),
the parts' fuel per stage (PartFacts.StageFuel) rewritten to match.
`airRow`: its number, -1 for none.

