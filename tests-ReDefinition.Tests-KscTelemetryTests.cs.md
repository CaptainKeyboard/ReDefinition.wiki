# tests/ReDefinition.Tests/KscTelemetryTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KscTelemetryTests.cs)

### class `ReDefinition.Tests.KscTelemetryTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KscTelemetryTests.cs#L8)

The dashboard's Space Center page as the mod gives it: the buildings by their facility, the
vessels it lists, and its keys and commands known in every scene.

### method `ReDefinition.Tests.KscTelemetryTests.ABuildingGoesByItsFacilityOrElseByItsOwnName`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KscTelemetryTests.cs#L13)

A building is named by the last part of its facility's path, the name the page and k.enter use; without
a facility, by the building's own facilityName.

### method `ReDefinition.Tests.KscTelemetryTests.TheVesselsListedAreNoDebrisFlagsOrSpaceObjects`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KscTelemetryTests.cs#L24)

The page lists vessels one can fly, EVA kerbals among them; debris, flags, asteroids and comets,
dropped parts and the unknown are left out.

### method `ReDefinition.Tests.KscTelemetryTests.TheSpaceCentersKeysAndCommandsAreKnownInEveryScene`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KscTelemetryTests.cs#L36)

The Space Center page's readings and commands are known outside the Space Center too: an unknown key
is answered as unknown, so a page opened in another scene would stop asking for it.

### method `ReDefinition.Tests.KscTelemetryTests.TheGamesNumbersAreRoundedAsShown`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KscTelemetryTests.cs#L50)

The game's numbers go out no finer than the page shows them.

