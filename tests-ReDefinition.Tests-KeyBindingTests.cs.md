# tests/ReDefinition.Tests/KeyBindingTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs)

## class `ReDefinition.Tests.KeyBindingTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L11)

The Controls tab's decisions without the game: what a KEY block in a registration
means, which rows share a combination, and what KSP's field names are called
in the window.

### method `ReDefinition.Tests.KeyBindingTests.Read(string,List<string>)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L15)

Reads a MOD\_SETTINGS text into a registration, giving back its problems.

### method `ReDefinition.Tests.KeyBindingTests.AKeyBlockIsABindingInTheKeysTab`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L23)

A KEY block makes a binding that stands in the Keys tab, which no profile sets, with its default.

### method `ReDefinition.Tests.KeyBindingTests.ABindingNamesItsSection`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L41)

A binding's group names its section, Mods where none is named; a section named like one of KSP's groups
counts in that group's situations, any other everywhere.

### method `ReDefinition.Tests.KeyBindingTests.ABindingWhoseDefaultIsNoKeyIsLeftOut`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L59)

A binding whose default is no key binding, such as "Banana", is left out of the registration and reported.

### method `ReDefinition.Tests.KeyBindingTests.ABindingNeedsNoMemberOfItsOwn`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L71)

A binding may have no member of its own: ReDefinition keeps it, and the mod asks ReDefinition.Api whether it is pressed.

### method `ReDefinition.Tests.KeyBindingTests.ModifierMembersAreReadWithTheirRule`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L85)

A binding's modifier members are read with their rule; a second without a first and an unknown rule are
reported, the binding kept.

### method `ReDefinition.Tests.KeyBindingTests.WhatASettingHasAndABindingHasNotIsReported`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L108)

The keys a setting has and a binding has not -- min, max, choices, kind -- are reported as unknown.

### constant `ReDefinition.Tests.KeyBindingTests.All`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L121)

A binding that counts in every situation.

### method `ReDefinition.Tests.KeyBindingTests.Sharing(string[],int[],int[],string[])`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L125)

The rows of `texts` that share a combination, by keys a, b, c ..., with their situations, KSP's
switchState modes (-1: any) and KSP's defaults (null: not KSP's).

### method `ReDefinition.Tests.KeyBindingTests.RowsThatShareACombinationAreFound`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L133)

Two rows on the same combination in the same situation are both marked; a row on another key is not.

### method `ReDefinition.Tests.KeyBindingTests.AModifierSeparatesTwoRows`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L142)

A key alone and the same key with a modifier are different combinations and do not share.

### method `ReDefinition.Tests.KeyBindingTests.TheSameKeyOnEvaAndInFlightIsNoConflict`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L151)

One key for EVA and for flying a vessel is no conflict; in the same situation, or against a binding
that counts everywhere, it is.

### method `ReDefinition.Tests.KeyBindingTests.FlightModesThatNeverCountTogetherDoNotShare`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L167)

Two flight bindings for modes of KSP's switchState that never count together do not share a key; in
the same mode they do.

### method `ReDefinition.Tests.KeyBindingTests.KeysKspShipsTogetherAreNotMarkedWhileAtTheirDefault`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L180)

Two of KSP's rows it ships on the same key are not marked while both stand at their default, and are
once one is moved onto the other's key.

### method `ReDefinition.Tests.KeyBindingTests.KspBindsModifiersAsKeys`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L193)

KSP binds a modifier as a key of its own, which a combination does not: two KSP rows on LeftShift share.

### method `ReDefinition.Tests.KeyBindingTests.AgainstKspsOwnOnlyTheKeyCounts`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L206)

Against one of KSP's own bindings only the key counts, since KSP fires it whatever modifiers are held;
between other bindings the modifiers tell them apart.

### method `ReDefinition.Tests.KeyBindingTests.AnUnboundRowSharesWithNobody`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L219)

Rows without a key share nothing, though their texts are the same.

### method `ReDefinition.Tests.KeyBindingTests.AModWithOneModifierKeepsTheFirst`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L227)

Fitted to a mod that keeps fewer modifiers, a combination keeps the first ones, and one that fits stays.

### method `ReDefinition.Tests.KeyBindingTests.KspsFieldNamesAreReadableAndGrouped`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyBindingTests.cs#L239)

KSP's field names in their several spellings read as words in sentence case, each in its group, and
a binding counts in the situations of its group.

