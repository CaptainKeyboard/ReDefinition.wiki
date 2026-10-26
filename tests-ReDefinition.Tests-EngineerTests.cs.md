# tests/ReDefinition.Tests/EngineerTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs)

### class `ReDefinition.Tests.EngineerTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L8)

The planner's numbers: how they are written (EngineerFormat) and the rocket
equation (StageTable).

### method `ReDefinition.Tests.EngineerTests.SpeedsAreWholeMetresPerSecondWithThousands`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L12)

Speeds are whole metres per second with thousands separated by commas; NaN is written as 0.

### method `ReDefinition.Tests.EngineerTests.MassesAreTonnesAndKilogramsBelowOne`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L20)

Masses are tonnes with four figures, kilograms below one tonne.

### method `ReDefinition.Tests.EngineerTests.ForcesAreKilonewtonsAndMeganewtonsFromAThousand`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L29)

Forces are kilonewtons with four figures, meganewtons from a thousand kilonewtons on.

### method `ReDefinition.Tests.EngineerTests.TimesAreSecondsThenMinutesThenHours`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L39)

Times are tenths of seconds below a minute, then minutes and seconds, then hours, minutes and seconds;
an infinite time is written as none.

### method `ReDefinition.Tests.EngineerTests.RocketDeltaVIsTsiolkovskyWithKspsStandardGravity`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EngineerTests.cs#L50)

Delta-v is Isp times KSP's standard gravity of 9.80665 m/s^2 times the log of the mass ratio, and none
where the mass does not fall.

