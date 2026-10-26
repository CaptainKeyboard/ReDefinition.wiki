# tests/ReDefinition.Tests/NotShownTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs)

### class `ReDefinition.Tests.PersistentFake`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L9)

A mod's settings object as KSP saves it: [Persistent] fields, one of which a
newer build added.

### field `ReDefinition.Tests.PersistentFake.Instance`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L12)

The instance the registrations' members reach.

### field `ReDefinition.Tests.PersistentFake.shadows`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L15)

The saved settings; addedLater stands for one a newer build added.

### field `ReDefinition.Tests.PersistentFake.detail`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Tests.PersistentFake.addedLater`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Tests.PersistentFake.runningTime`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L20)

Not saved: no setting of the mod's.

### class `ReDefinition.Tests.PersistentBaseFake`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L24)

A settings class that inherits saved fields from its base.

### field `ReDefinition.Tests.PersistentBaseFake.inherited`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L27)

A saved field the derived class inherits.

### class `ReDefinition.Tests.PersistentDerivedFake`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L31)

The settings class whose saved fields are its own and its base's.

### field `ReDefinition.Tests.PersistentDerivedFake.Instance`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L34)

The instance the registrations' members reach.

### field `ReDefinition.Tests.PersistentDerivedFake.own`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L37)

A saved field of the derived class's own.

### class `ReDefinition.Tests.NotShownTests`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L43)

What the settings window is told it cannot show: only a row a build really
lacks, and a setting a build saves that no registration names -- never a
version on its own.

### method `ReDefinition.Tests.NotShownTests.Build(string)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L47)

The registered mod a MOD\_SETTINGS text makes, its problems dropped.

### constant `ReDefinition.Tests.NotShownTests.Head`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L55)

The registration's head: PersistentFake's mod, detected by its type.

### method `ReDefinition.Tests.NotShownTests.EverySavedFieldNamedLeavesNothingOut`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L58)

Where the registration names every saved field, a left-out one included, nothing is reported.

### method `ReDefinition.Tests.NotShownTests.ASavedFieldNoRegistrationNamesIsReported`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L71)

A [Persistent] field no registration names is reported as a setting not known; a field not saved is not.

### method `ReDefinition.Tests.NotShownTests.ARowThisBuildLacksIsReported`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L84)

A row whose member this build of the mod does not have is reported by its title.

### method `ReDefinition.Tests.NotShownTests.ARowWithoutAPlaceOrOneABuildIsKnownToLackIsNotReported`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L99)

A row without a place in the window was never shown, and an optional one a build is known to lack:
neither is reported.

### method `ReDefinition.Tests.NotShownTests.AnInheritedFieldTheRegistrationNamesIsKnown`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L117)

A field inherited from the settings class's base counts as known when a registration names it, though
under another setting name.

### method `ReDefinition.Tests.NotShownTests.ARowWhoseDefaultNoLongerFitsIsReported`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/NotShownTests.cs#L131)

A row whose default the member's type can no longer take is reported as not shown.

