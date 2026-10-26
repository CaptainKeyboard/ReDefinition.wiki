# tests/ReDefinition.Tests/EngineDryTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs)

### class `ReDefinition.Tests.EngineDryTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L11)

Where the dashboard's resource tapes mark engines running dry (FuelTelemetry.Marks): the
planner's own simulation run on the vessel as it flies.

### method `ReDefinition.Tests.EngineDryTests.TheKerbalXsBoostersRunDryPairByPair`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L16)

The Kerbal X on the pad: its three pairs of boosters, asparagus-staged, run dry one pair
after the other, then the core, then the upper stage.

### method `ReDefinition.Tests.EngineDryTests.AfterTheFirstPairTheOthersFollow`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L26)

In flight, the first pair dropped: the engines lit by now burn on with the current stage.

### method `ReDefinition.Tests.EngineDryTests.NoMarkOnceFuelIsDropped`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L36)

The engines lit by now switched off: the boosters are dropped full, and the upper stage's
engine running dry is no level of the tape that shows them.

### method `ReDefinition.Tests.EngineDryTests.TheKeysAreKnown`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L47)

Their keys, as the dashboard asks for them.

### method `ReDefinition.Tests.EngineDryTests.SmallSolidBoostersBurnOutFirst`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L57)

Solid boosters of two sizes lit with the core: the small ones burn out first, with half of
the solid fuel left in the big ones.

### method `ReDefinition.Tests.EngineDryTests.Tank(int,int,string,double,string,double)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L74)

A tank part of one tonne holding two resources.

### method `ReDefinition.Tests.EngineDryTests.Engine(int,int,SimEngine)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L83)

An engine part of one tonne lit in stage 2.

### method `ReDefinition.Tests.EngineDryTests.Booster(int,int,double)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L89)

A solid booster lit in stage 2, holding the given solid fuel, which only it burns.

### method `ReDefinition.Tests.EngineDryTests.Rocket(double,double,bool,string,double,SimFlow,string,double,SimFlow)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L97)

An engine mode of the given thrust and Isp burning one or two propellants in their ratios and flows.

### method `ReDefinition.Tests.EngineDryTests.Totals(List<SimPart>)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L106)

What the parts hold of each resource, launch clamps left out.

### method `ReDefinition.Tests.EngineDryTests.Copy(List<SimPart>)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L120)

A copy to change, the stock craft's parts left as they are.

### method `ReDefinition.Tests.EngineDryTests.Without(List<SimPart>,System.Func<SimPart,bool>)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineDryTests.cs#L126)

The parts without those `gone` takes, their indices renumbered, linked.

