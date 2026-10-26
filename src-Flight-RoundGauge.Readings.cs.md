# src/Flight/RoundGauge.Readings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs)

### class `ReDefinition.Flight.RoundGauge`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L19)

What the round gauge reads for each mode, from the vessel and KSP's delta-v
simulation, and the log of what it shows.

### method `ReDefinition.Flight.RoundGauge.ForSituation(ReadoutFrame)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L24)

The mode for the situation: a burn while a node is planned in orbit or
on the way to a target, else the stage in orbit, the closing speed on
the way to a target.

### method `ReDefinition.Flight.RoundGauge.Read(GaugeMode,ReadoutFrame)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L38)

What the gauge shows in that mode; null where there is nothing to show.

### field `ReDefinition.Flight.RoundGauge.stageEngines`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L56)

The stage as KSP's delta-v simulation has it (DeltaVStageInfo:
stageBurnTime, enginesActiveInStage), each engine with the propellants
it can reach (Part.GetConnectedResourceTotals, each propellant's flow
mode), by mass, and its full fuel flow at its thrust limit
(ModuleEngines.maxFuelFlow, thrustPercentage).

### field `ReDefinition.Flight.RoundGauge.stageBurn`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L57)

(with the comment of the run above)

### method `ReDefinition.Flight.RoundGauge.StageReading(ReadoutFrame)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L60)

The stage's burn time, the arc on the propellant left to the engine it is timed by; null where it burns nothing.

### method `ReDefinition.Flight.RoundGauge.Node(Vessel)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L93)

The first manoeuvre node planned; null for none.

### field `ReDefinition.Flight.RoundGauge.burnNode`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L103)

The next node. Before its burn, the time until the burn starts, half its
length before the node (the length by the rocket equation, at the
stage's thrust and Isp in vacuum). Once it is due, the delta-v left,
against what the node asked for as the burn started.

### field `ReDefinition.Flight.RoundGauge.burnStart`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L104)

(with the comment of the run above)

### method `ReDefinition.Flight.RoundGauge.BurnReading(ReadoutFrame)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L107)

The countdown to the node's burn, then the delta-v left of it; null without a node.

### method `ReDefinition.Flight.RoundGauge.BurnLength(Vessel,double)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L129)

How long the stage takes for `deltaV` at its thrust and Isp in vacuum; NaN where it has none.

### method `ReDefinition.Flight.RoundGauge.ImpactReading(ReadoutFrame)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L140)

The time until the vessel's path meets the ground (Impact.Seconds), and
the countdown to the last moment to brake (ReadoutFrame.SuicideBurn).

### method `ReDefinition.Flight.RoundGauge.ClosingReading(ReadoutFrame)`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L153)

How fast the vessel closes on its target, its docking port where it is
one, along the line between them, and how far it is: from the vessel's
own port to a target port (ReadoutFrame.DockingFrom), else from its
control point.

### method `ReDefinition.Flight.RoundGauge.AttackReading(ReadoutFrame)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L165)

The angle of attack against the wings' stall; null where the vessel moves under 1 m/s over the ground.

### constant `ReDefinition.Flight.RoundGauge.TraceEvery`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L175)

Seconds between the log's lines of what the gauge shows.

### constant `ReDefinition.Flight.RoundGauge.Tolerance`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L178)

How far the stage's arc may stand from where the digits put it, as a
share of the scale, before the log says so.

### field `ReDefinition.Flight.RoundGauge.traced`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L181)

The mode and the time of the log's next line; the vessel and stage the arc is checked in, the arc per second of
burn time as that stage began, and whether it warned.

### field `ReDefinition.Flight.RoundGauge.traceNext`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L182)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.watchedVessel`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L183)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.watchedStage`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L184)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.arcPerSecond`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L185)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.warned`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L186)

(with the comment of the run above)

### method `ReDefinition.Flight.RoundGauge.Watch(GaugeMode,GaugeReading,Vessel)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L193)

What the gauge shows, into the log every ten seconds and at each change
of figure; and the stage's arc against its digits: within a stage the
arc must stand at the same share per second of burn time as when the
stage began, or the two count different things. One warning per stage,
with the engines as they were counted.

### method `ReDefinition.Flight.RoundGauge.Engines`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L231)

The stage's engines as counted: each with its propellant left of full,
in tonnes, and its seconds at full thrust; the one the arc follows
marked.

### field `ReDefinition.Flight.RoundGauge.stall`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L245)

Where KSP's lift curve for wings peaks, in degrees (PhysicsGlobals'
"Default" lifting surface: lift over the sine of the angle of attack;
30 in KSP's own Physics.cfg).

### property `ReDefinition.Flight.RoundGauge.Stall`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.Readings.cs#L248)

Where KSP's wings stall, in degrees: read once from the lift curve, 30 where it cannot be.

