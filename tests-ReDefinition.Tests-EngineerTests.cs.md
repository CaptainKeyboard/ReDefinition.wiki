# tests/ReDefinition.Tests/EngineerTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs)

## class `ReDefinition.Tests.EngineerTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L8)

The planner's numbers: how they are written (EngineerFormat) and the rocket
equation (StageTable).

### method `ReDefinition.Tests.EngineerTests.SpeedsAreWholeMetresPerSecondWithThousands`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L12)

Speeds are whole metres per second with thousands separated by commas; NaN is written as 0.

### method `ReDefinition.Tests.EngineerTests.MassesAreTonnesAndKilogramsBelowOne`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L21)

EngineerFormat.Mass shows 552.255 t as "552.3 t" and 12.525 t as "12.53 t", four figures in tonnes, and 0.95 t
as "950 kg", kilograms below one tonne.

### method `ReDefinition.Tests.EngineerTests.ForcesAreKilonewtonsAndMeganewtonsFromAThousand`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L30)

Forces are kilonewtons with four figures, meganewtons from a thousand kilonewtons on.

### method `ReDefinition.Tests.EngineerTests.TimesAreSecondsThenMinutesThenHours`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L40)

Times are tenths of seconds below a minute, then minutes and seconds, then hours, minutes and seconds;
an infinite time is written as none.

### method `ReDefinition.Tests.EngineerTests.RocketDeltaVIsTsiolkovskyWithKspsStandardGravity`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L51)

Delta-v is Isp times KSP's standard gravity of 9.80665 m/s^2 times the log of the mass ratio, and none
where the mass does not fall.

