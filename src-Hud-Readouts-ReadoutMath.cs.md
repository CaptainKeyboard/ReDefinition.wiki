# src/Hud/Readouts/ReadoutMath.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs)

## class `ReDefinition.Hud.Readouts.ReadoutMath`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L8)

The sums behind the readouts that need no game: free of Unity and KSP, tested
(ReadoutMathTests).

### field `ReDefinition.Hud.Readouts.ReadoutMath.Invariant`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L11)

Every number in the invariant culture; the distance units, each a thousand times the one before.

### field `ReDefinition.Hud.Readouts.ReadoutMath.DistanceUnits`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L12)

(with the comment of the run above)

### method `ReDefinition.Hud.Readouts.ReadoutMath.TransferAngle(double,double)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L20)

The phase angle, in degrees from 0 to 360, at which a transfer from a
circular orbit of radius `from` to one of radius `to` about the same body
meets its target. The target must lead by 180 degrees less what it covers
during the half ellipse's flight, pi \* sqrt(((from + to) / 2)^3 / mu).
It covers that against its period, 2 pi \* sqrt(to^3 / mu) (Hohmann). Negative for a
target lower down means it must trail. It is given here from 0 to 360.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Wrap(double)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L28)

An angle into 0 .. 360.

### method `ReDefinition.Hud.Readouts.ReadoutMath.TimeToPhase(double,double,double,double)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L38)

How long until the phase angle, now `phase`, reaches `wanted`, when the
target moves `targetRate` and the vessel `ownRate` degrees a second, both
the same way round: the phase shrinks by the difference. NaN where the two
move at the same rate.

### method `ReDefinition.Hud.Readouts.ReadoutMath.SuicideBurn(double,double,double,double,double,double,double)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L53)

The last moment to light the engines to stop over the ground, falling
straight down: `height` metres over it at `fall` metres a second towards
it. The engines give `acceleration` at full thrust, and `gravity`
pulls down all the way. It gives the height to light at, the seconds until
then (negative where that moment has passed) and the delta-v of the burn.
NaN for all three where the engines cannot beat gravity. On the Mun from
5 km at 50 m/s, with 5 m/s^2 against 1.63: light at 1880 m in 38.4 s, at 113 m/s.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Distance(double)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L77)

"85.4 km", "1.25 Mm", "412 m": a distance to three figures, as KSP writes
heights on its maneuver panel, with SI prefixes.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Speed(double)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L95)

"12.3 m/s", "1,234 m/s" without the comma.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Speed(double,string)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L102)

A speed with `separator` between the number and "m/s": KSP's speed
display writes none.

### method `ReDefinition.Hud.Readouts.ReadoutMath.ShownSpeed(double)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L110)

A speed rounded as it is written, which alone decides the text: one
decimal below 100, none above; never -0.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Angle(double)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L117)

"12.3°": an angle in degrees, to a tenth; "-" for none.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Countdown(double)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L125)

"T - 4m 35s" before, "T + 12s" after, as KSP's maneuver panel writes times.

### method `ReDefinition.Hud.Readouts.ReadoutMath.Duration(double)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L132)

"4m 35s", "2h 05m", "3d 1h", "42s", in KSP's six-hour days.

### method `ReDefinition.Hud.Readouts.ReadoutMath.PortFree(string)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L148)

Whether a docking port is free: not docked, not attached in the editor and not disabled,
by its state's name. ModuleDockingNode's KFSM states Ready, Acquire,
Acquire (dockee) and Disengage are free. Docked (docker), Docked (dockee),
Docked (same vessel), PreAttached and Disabled are not (decompiled).

### method `ReDefinition.Hud.Readouts.ReadoutMath.PortFits(System.Collections.Generic.HashSet<string>,System.Collections.Generic.HashSet<string>)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Readouts/ReadoutMath.cs#L156)

Two ports dock where they share a node type, as ModuleDockingNode's
acquire takes them (decompiled).

