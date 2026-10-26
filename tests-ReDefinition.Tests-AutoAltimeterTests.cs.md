# tests/ReDefinition.Tests/AutoAltimeterTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoAltimeterTests.cs)

### class `ReDefinition.Tests.AutoAltimeterTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoAltimeterTests.cs#L8)

The altimeter's rule (AutoAltimeter.Rule): the ground below 5 km and on it,
the sea above 6 km, and between them what it was.

### method `ReDefinition.Tests.AutoAltimeterTests.GroundBelowLowSeaAboveHigh`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoAltimeterTests.cs#L12)

In flight below 5 km it switches to the height above the ground, above 6 km to the height above the sea.

### method `ReDefinition.Tests.AutoAltimeterTests.BetweenKeepsWhatItWas`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoAltimeterTests.cs#L21)

Between 5 and 6 km it keeps the mode it had, so it does not flip back and forth around one height;
from KSP's DEFAULT it takes the sea.

### method `ReDefinition.Tests.AutoAltimeterTests.OnTheGroundIsTheGround`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoAltimeterTests.cs#L30)

On the ground the altimeter shows the height above it, however high the ground lies.

