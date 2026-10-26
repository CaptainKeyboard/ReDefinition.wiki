# src/Flight/Readouts/ReadoutMath.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs)

### class `ReDefinition.Flight.Readouts.ReadoutMath`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L8)

The sums behind the readouts that need no game: free of Unity and KSP, tested
(ReadoutMathTests).

### field `ReDefinition.Flight.Readouts.ReadoutMath.Invariant`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L11)

Every number in the invariant culture; the distance units, each a thousand times the one before.

### field `ReDefinition.Flight.Readouts.ReadoutMath.DistanceUnits`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L12)

(with the comment of the run above)

### method `ReDefinition.Flight.Readouts.ReadoutMath.TransferAngle(double,double)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L20)

The phase angle, in degrees from 0 to 360, at which a transfer from a
circular orbit of radius `from` to one of radius `to` about the same body
meets its target: the target must lead by 180 degrees less what it covers
during the half ellipse's flight, pi \* sqrt(((from + to) / 2)^3 / mu),
against its period, 2 pi \* sqrt(to^3 / mu) (Hohmann). Negative for a
target lower down means it must trail; given here from 0 to 360.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Wrap(double)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L28)

An angle into 0 .. 360.

### method `ReDefinition.Flight.Readouts.ReadoutMath.TimeToPhase(double,double,double,double)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L38)

How long until the phase angle, now `phase`, reaches `wanted`, when the
target moves `targetRate` and the vessel `ownRate` degrees a second, both
the same way round: the phase shrinks by the difference. NaN where the two
move at the same rate.

### method `ReDefinition.Flight.Readouts.ReadoutMath.SuicideBurn(double,double,double,double,double,double,double)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L59)

The last moment to light the engines to stop over the ground, falling
straight down: `height` metres over it at `fall` metres a second towards
it, with `acceleration` the engines give at full thrust and `gravity`
pulling down all the way. Until the burn the vessel coasts and gravity
speeds it up, v^2 = fall^2 + 2 gravity (height - h); the burn then stops
it over h = v^2 / (2 (acceleration - gravity)). Both together light it at
h = (fall^2 + 2 gravity height) / (2 acceleration), at the speed
v = sqrt(2 (acceleration - gravity) h), after the coast's height over
its mean speed, 2 (height - h) / (fall + v); negative where that moment
has passed. The burn costs acceleration times its v / (acceleration -
gravity) seconds. NaN for all three where the engines cannot beat
gravity. On the Mun from 5 km at 50 m/s, with 5 m/s^2 against 1.63: light
at 1880 m in 38.4 s, at 113 m/s.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Distance(double)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L76)

"85.4 km", "1.25 Mm", "412 m": a distance to three figures, as KSP writes
heights on its maneuver panel, with SI prefixes.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Speed(double)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L94)

"12.3 m/s", "1,234 m/s" without the comma.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Speed(double,string)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L101)

A speed with `separator` between the number and "m/s": KSP's speed
display writes none.

### method `ReDefinition.Flight.Readouts.ReadoutMath.ShownSpeed(double)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L109)

A speed rounded as it is written, which alone decides the text: one
decimal below 100, none above; never -0.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Angle(double)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L116)

"12.3°": an angle in degrees, to a tenth; "-" for none.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Countdown(double)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L124)

"T - 4m 35s" before, "T + 12s" after, as KSP's maneuver panel writes times.

### method `ReDefinition.Flight.Readouts.ReadoutMath.Duration(double)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L131)

"4m 35s", "2h 05m", "3d 1h", "42s", in KSP's six-hour days.

### method `ReDefinition.Flight.Readouts.ReadoutMath.PortFree(string)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L147)

A docking port not docked, not attached in the editor and not disabled,
by its state's name (ModuleDockingNode's KFSM states: Ready, Acquire,
Acquire (dockee), Disengage are free; Docked (docker), Docked (dockee),
Docked (same vessel), PreAttached, Disabled are not; decompiled).

### method `ReDefinition.Flight.Readouts.ReadoutMath.PortFits(System.Collections.Generic.HashSet<string>,System.Collections.Generic.HashSet<string>)`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutMath.cs#L155)

Two ports dock where they share a node type, as ModuleDockingNode's
acquire takes them (decompiled).

