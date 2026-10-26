# tests/ReDefinition.Tests/StockCraftTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs)

## class `ReDefinition.Tests.StockCraft`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L13)

A stock craft's stages, worked out from its file by tools/craft\_stages.py
(StockCrafts.cs).

### field `ReDefinition.Tests.StockCraft.Name`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L16)

The craft's name, its stage rows as KSP counts them, and its parts' facts for the planner's model.

### field `ReDefinition.Tests.StockCraft.Rows`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Tests.StockCraft.Parts`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Tests.StockCraft.Sim`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L20)

As the planner's own simulation takes them (StageSim).

## class `ReDefinition.Tests.StockCrafts`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L24)

The stock crafts' data (StockCrafts.cs, generated) and the helpers the generated code builds it with.

### method `ReDefinition.Tests.StockCrafts.Row(int,double,double,double,double,double,bool)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L27)

A stage row as KSP's delta-v readout gives it, the thrust at Kerbin's sea level too.

### method `ReDefinition.Tests.StockCrafts.Facts(int,int,int,double,double,string,bool,bool,bool,bool,bool,bool,bool,bool,int,Separation,Dictionary<int,double[]>)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L39)

A part's facts as the planner's model takes them, with the fuel it holds as each stage starts.

### method `ReDefinition.Tests.StockCrafts.SimPartOf(int,int,int,bool,bool,double,Dictionary<string,double>,int[],SimEngine,SimEngine)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L54)

A part as the planner's own simulation takes it.

### method `ReDefinition.Tests.StockCrafts.Rocket(double,double,double,bool,SimPropellant[])`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L68)

A rocket engine mode, its thrust in vacuum and at Kerbin's sea level.

### method `ReDefinition.Tests.StockCrafts.AirEngine(double,double,double,SimPropellant[])`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L77)

Standing at Kerbin's sea level.

### method `ReDefinition.Tests.StockCrafts.Prop(string,double,SimFlow)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L86)

A propellant an engine burns, in its ratio and flow.

### method `ReDefinition.Tests.StockCrafts.Linked(List<SimPart>)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L92)

The parts with their children, as the game's part tree has them.

### method `ReDefinition.Tests.StockCrafts.Named(string)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L101)

The stock craft of that name.

## class `ReDefinition.Tests.StockCraftTests`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L111)

The stock crafts flown through the planner's model as the planner does in the
editor (PlannerView.Evaluate). The tests check the stages lit on the pad together, the
sections it finds by itself, the route, the stage budget with a 10 % margin, and the
lift-off TWR against what each craft's description promises.

### property `ReDefinition.Tests.StockCraftTests.TestContext`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L115)

MSTest's context, through which the flights' reports go to the test's output.

### constant `ReDefinition.Tests.StockCraftTests.Kerbin, Mun, Minmus`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L118)

The bodies' indices in PlannerTests.Stock().

### field `ReDefinition.Tests.StockCraftTests.Flight.Craft`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L124)

The craft's name, the route's steps, the stage budget and the lift-off TWR.

### field `ReDefinition.Tests.StockCraftTests.Flight.Steps`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Tests.StockCraftTests.Flight.Budget`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Tests.StockCraftTests.Flight.LiftOff`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Tests.StockCraftTests.Flight.Runway`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L129)

Air-breathing engines and wings: it takes off along the runway.

### field `ReDefinition.Tests.StockCraftTests.Flight.Short`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L130)

(with the comment of the run above)

### field `ReDefinition.Tests.StockCraftTests.Flight.Report`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L131)

(with the comment of the run above)

### method `ReDefinition.Tests.StockCraftTests.Fly(StockCraft,List<RouteStop>,double)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L136)

Flies the craft along the route of `goals` as PlannerView.Evaluate does, with the stage budget's
margin, and reports it.

### method `ReDefinition.Tests.StockCraftTests.step(int,List<RouteStep>)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L224)

A step's number as the report writes it, counted from 1.

### method `ReDefinition.Tests.StockCraftTests.FirstOrbit(List<RouteStop>)`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L230)

Where a satellite stays by itself: the first orbit before a landing or the end.

### method `ReDefinition.Tests.StockCraftTests.ToOrbit`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L238)

From Kerbin's surface to an 80 km orbit.

### method `ReDefinition.Tests.StockCraftTests.ToMunOrbit`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L244)

From Kerbin's surface to its 80 km orbit and on to a 14 km orbit of the Mun.

### method `ReDefinition.Tests.StockCraftTests.MunAndBack`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L250)

From Kerbin's surface by its 80 km orbit to the Mun's surface, and home to Kerbin's.

### method `ReDefinition.Tests.StockCraftTests.MinmusAndBack`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L259)

From Kerbin's surface by its 80 km orbit to Minmus's surface, and home to Kerbin's.

### method `ReDefinition.Tests.StockCraftTests.Log(Flight)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L268)

Writes the flight's report to the test's output and hands the flight on.

### method `ReDefinition.Tests.StockCraftTests.TheOrbitalCraftsReachALowKerbinOrbit`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L275)

Each stock craft built for orbit lifts off with a TWR of at least 1.2 and reaches a low Kerbin orbit.

### method `ReDefinition.Tests.StockCraftTests.TheTrainersDoNotReachOrbit`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L292)

The trainers do not reach orbit: short of delta-v, or too heavy to lift off.

### method `ReDefinition.Tests.StockCraftTests.TheMunCraftsAsTheirDescriptionsHaveThem`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L304)

The crafts made for the Mun and Minmus get there as their descriptions say; the Kerbal X lands on the
Mun and comes home without a margin, and falls a little short with the 10 % one.

### method `ReDefinition.Tests.StockCraftTests.TheOwnSimulationMatchesTheOfflineModel`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L321)

The planner's own simulation against the offline model for every craft whose
engines breathe no air, where both burn the same engines.

### method `ReDefinition.Tests.StockCraftTests.TheSpaceplanesAsTheirDescriptionsHaveThem`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L343)

"A Prototype Spaceplane capable of reaching Orbit" (Dove, a RAPIER); "a
spaceplane capable of reaching orbit, if flown correctly" (Aeris 4A, two
Whiplashes and an aerospike); "capable of sub-orbital flights" (Ravenspear
Mk3, jets only).

### method `ReDefinition.Tests.StockCraftTests.TheOtherLaunchersAsTheModelHasThem`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L366)

Z-MAP reaches orbit as its description promises; the launchers whose descriptions name no destination
give a planned flight.

### method `ReDefinition.Tests.StockCraftTests.Planned(Flight)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L378)

A flight the planner worked out: steps to fly and a finite shortfall.

## class `ReDefinition.Tests.StockCraftTests.Flight`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCraftTests.cs#L121)

One craft flown along a route: what the tests check and the report they log.

