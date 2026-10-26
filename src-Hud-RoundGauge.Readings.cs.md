# src/Hud/RoundGauge.Readings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs)

## class `ReDefinition.Hud.RoundGauge`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L12)

What the round gauge reads for each mode, from the vessel and KSP's delta-v
simulation, and the log of what it shows.

### method `ReDefinition.Hud.RoundGauge.ForSituation(ReadoutFrame)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L17)

The mode for the situation: a burn while a node is planned in orbit or
on the way to a target, else the stage in orbit, the closing speed on
the way to a target.

### method `ReDefinition.Hud.RoundGauge.Read(GaugeMode,ReadoutFrame)`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L31)

What the gauge shows in that mode; null where there is nothing to show.

### field `ReDefinition.Hud.RoundGauge.stageEngines`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L49)

The stage as KSP's delta-v simulation has it (DeltaVStageInfo:
stageBurnTime, enginesActiveInStage). Each engine comes with the propellants
it can reach (Part.GetConnectedResourceTotals, each propellant's flow
mode), by mass, and its full fuel flow at its thrust limit
(ModuleEngines.maxFuelFlow, thrustPercentage).

### field `ReDefinition.Hud.RoundGauge.stageBurn`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L50)

(with the comment of the run above)

### method `ReDefinition.Hud.RoundGauge.StageReading(ReadoutFrame)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L53)

The stage's burn time, the arc on the propellant left to the engine it is timed by; null where it burns nothing.

### method `ReDefinition.Hud.RoundGauge.Node(Vessel)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L86)

The first manoeuvre node planned; null for none.

### field `ReDefinition.Hud.RoundGauge.burnNode`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L96)

The next node. Before its burn, the time until the burn starts, half its
length before the node (the length by the rocket equation, at the
stage's thrust and Isp in vacuum). Once it is due, the delta-v left,
against what the node asked for as the burn started.

### field `ReDefinition.Hud.RoundGauge.burnStart`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L97)

(with the comment of the run above)

### method `ReDefinition.Hud.RoundGauge.BurnReading(ReadoutFrame)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L100)

The countdown to the node's burn, then the delta-v left of it; null without a node.

### method `ReDefinition.Hud.RoundGauge.BurnLength(Vessel,double)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L122)

How long the stage takes for `deltaV` at its thrust and Isp in vacuum; NaN where it has none.

### method `ReDefinition.Hud.RoundGauge.ImpactReading(ReadoutFrame)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L133)

The time until the vessel's path meets the ground (Impact.Seconds), and
the countdown to the last moment to brake (ReadoutFrame.SuicideBurn).

### method `ReDefinition.Hud.RoundGauge.ClosingReading(ReadoutFrame)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L146)

How fast the vessel closes on its target, its docking port where it is
one, along the line between them, and how far it is. It measures from the vessel's
own port to a target port (ReadoutFrame.DockingFrom), else from its
control point.

### method `ReDefinition.Hud.RoundGauge.AttackReading(ReadoutFrame)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L158)

The angle of attack against the wings' stall; null where the vessel moves under 1 m/s over the ground.

### constant `ReDefinition.Hud.RoundGauge.TraceEvery`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L168)

Seconds between the log's lines of what the gauge shows.

### constant `ReDefinition.Hud.RoundGauge.Tolerance`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L171)

How far the stage's arc may stand from where the digits put it, as a
share of the scale, before the log says so.

### field `ReDefinition.Hud.RoundGauge.traced`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L174)

The mode and the time of the log's next line; the vessel and stage the arc is checked in, the arc per second of
burn time as that stage began, and whether it warned.

### field `ReDefinition.Hud.RoundGauge.traceNext`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L175)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.watchedVessel`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L176)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.watchedStage`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L177)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.arcPerSecond`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L178)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.warned`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L179)

(with the comment of the run above)

### method `ReDefinition.Hud.RoundGauge.Watch(GaugeMode,GaugeReading,Vessel)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L186)

Writes what the gauge shows into the log every ten seconds and at each change
of figure. It also checks the stage's arc against its digits. Within a stage the
arc must stand at the same share per second of burn time as when the
stage began, or the two count different things. It gives one warning per stage,
with the engines as they were counted.

### method `ReDefinition.Hud.RoundGauge.Engines`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L224)

The stage's engines as counted: each with its propellant left of full,
in tonnes, and its seconds at full thrust; the one the arc follows
marked.

### field `ReDefinition.Hud.RoundGauge.stall`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L238)

Where KSP's lift curve for wings peaks, in degrees (PhysicsGlobals'
"Default" lifting surface: lift over the sine of the angle of attack;
30 in KSP's own Physics.cfg).

### property `ReDefinition.Hud.RoundGauge.Stall`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.Readings.cs#L241)

Where KSP's wings stall, in degrees: read once from the lift curve, 30 where it cannot be.

