# src/Engineer/EngineerFormat.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs)

### class `ReDefinition.Engineer.EngineerFormat`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L9)

How the planner writes its numbers: in the invariant culture, with
thousands separators, and in the units KSP's own delta-v app uses -- m/s, kN,
tonnes, seconds. Free of Unity, tested.

### field `ReDefinition.Engineer.EngineerFormat.Invariant`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L12)

Every number is written in it, whatever the player's system culture.

### method `ReDefinition.Engineer.EngineerFormat.Speed(double)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L15)

Metres per second, whole, with thousands separators.

### method `ReDefinition.Engineer.EngineerFormat.Force(double)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L21)

Kilonewtons, as KSP gives thrust.

### method `ReDefinition.Engineer.EngineerFormat.Mass(double)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L29)

Tonnes, as KSP gives mass; under one tonne in kilograms.

### method `ReDefinition.Engineer.EngineerFormat.Ratio(double)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L37)

Two places after the point, as for a thrust-to-weight ratio.

### method `ReDefinition.Engineer.EngineerFormat.Isp(double)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L43)

Whole seconds, as KSP gives specific impulse.

### method `ReDefinition.Engineer.EngineerFormat.Time(double)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L50)

1h 02m 03s, 2m 05s, 7.4s; days as KSP counts them are not needed for a
burn.

### method `ReDefinition.Engineer.EngineerFormat.Clean(double)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EngineerFormat.cs#L64)

Not a number, infinite and negative zero all read as 0: a stage without
thrust has no burn time rather than an infinite one.

