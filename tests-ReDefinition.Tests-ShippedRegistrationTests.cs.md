# tests/ReDefinition.Tests/ShippedRegistrationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs)

### class `ReDefinition.Tests.ShippedRegistrationTests`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L12)

The registrations ReDefinition ships (GameData/ReDefinition/Mods), read as the
game reads them: no problem in any, and the values the compatibility audit
checked against the mods' code.

### method `ReDefinition.Tests.ShippedRegistrationTests.EveryShippedRegistrationReadsWithoutAProblem`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L16)

Every registration file shipped reads without a single problem: one would show in the player's log.

### method `ReDefinition.Tests.ShippedRegistrationTests.VersionsStandWhereTheSettingsDefaultsAreCheckedAgainstThem`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L30)

ModDefaults checks a setting's own default against the registration's
version: an empty DEFAULTS block's version reached none of them.

### method `ReDefinition.Tests.ShippedRegistrationTests.PersistentRotationsWindowShowsByDefault`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L38)

Interface.disabled starts false: its window shows, inverted into the row.

### method `ReDefinition.Tests.ShippedRegistrationTests.WhenTheAuditedSettingsTakeEffect`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L48)

When the audited settings take effect, as the audit found in the mods' code: Waterfall's queues live,
its distortion queue in the next scene, the flare saturation and Scatterer's two after a restart.

### method `ReDefinition.Tests.ShippedRegistrationTests.KspsOwnRangesAreKspsScreens`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L65)

KSP's settings screen's frame limits, 160 among them, and its ambient
boosts from -1.

### method `ReDefinition.Tests.ShippedRegistrationTests.ACrossedCombinationCountsAmongTheConflicts`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L79)

Scatterer's window opens on either modifier with either key: a crossed
combination counts, and its own rows are no conflict with each other.

### method `ReDefinition.Tests.ShippedRegistrationTests.Mod(string)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L105)

The shipped registration of that file name in GameData/ReDefinition/Mods, which must read.

### method `ReDefinition.Tests.ShippedRegistrationTests.Read(string,List<string>)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L115)

Reads a registration file as the game does, its problems added to `problems`.

### method `ReDefinition.Tests.ShippedRegistrationTests.Repository`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ShippedRegistrationTests.cs#L122)

The repository's root, found as the first folder above the test's that holds GameData/ReDefinition.

