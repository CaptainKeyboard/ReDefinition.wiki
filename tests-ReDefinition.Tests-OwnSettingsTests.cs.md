# tests/ReDefinition.Tests/OwnSettingsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs)

## class `ReDefinition.Tests.OwnSettingsTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs#L11)

OwnSettings' table of settings: every public field is in it, so it is saved,
compared and, where the add-on reads it live, copied.

### method `ReDefinition.Tests.OwnSettingsTests.Other(object)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs#L15)

A value of the same type that differs from the given one, for each type OwnSettings' fields have.

### method `ReDefinition.Tests.OwnSettingsTests.ASettingIsSetByItsKey`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs#L32)

The probe's ini shots set ReDefinition's settings by their keys (SceneProbe, mod.&lt;key&gt;).

### method `ReDefinition.Tests.OwnSettingsTests.EveryFieldCountsInTheSnapshot`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs#L52)

Changing any one public field changes the snapshot: a field missing from the table would be neither
saved nor seen as changed.

### method `ReDefinition.Tests.OwnSettingsTests.ChangeLiveTakesOnlyWhatChanged`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs#L66)

ChangeLive copies onto the live settings only what a view changed, keeping a live value the view did
not touch; CopyLive takes the values read live and leaves the add-on's own, such as Enabled.

### method `ReDefinition.Tests.OwnSettingsTests.TheLightColourIsReadLive`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OwnSettingsTests.cs#L85)

The raytracing's light colour is read live (RtKsp): a view's change has to reach
the live settings, which are what is saved.

