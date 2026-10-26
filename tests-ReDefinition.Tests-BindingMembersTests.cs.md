# tests/ReDefinition.Tests/BindingMembersTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs)

### class `ReDefinition.Tests.BindingFake`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L10)

A mod's key as its members keep it: a KeyCode alone, a key with its modifiers
beside it, or the whole combination as text.

### field `ReDefinition.Tests.BindingFake.Key`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L13)

The members a KEY block names: the key, two modifiers kept beside it, and a combination kept as text.

### field `ReDefinition.Tests.BindingFake.Modifier1`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Tests.BindingFake.Modifier2`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Tests.BindingFake.Text`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L16)

(with the comment of the run above)

### class `ReDefinition.Tests.BindingMembersTests`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L21)

How many modifiers a binding offers follows the members that hold them, and a
write never gives a member what it cannot hold.

### method `ReDefinition.Tests.BindingMembersTests.Build(string)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L26)

The one setting a MOD\_SETTINGS registration of BindingFake with the given KEY block makes, asserting
the registration has no problems.

### method `ReDefinition.Tests.BindingMembersTests.AKeyCodeAloneHoldsNoModifier`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L38)

A key kept as a KeyCode alone offers no modifier; a combination written to it gives the member its key.

### method `ReDefinition.Tests.BindingMembersTests.OneModifierMemberHoldsOne`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L50)

A key with one modifier member beside it offers one modifier.

### method `ReDefinition.Tests.BindingMembersTests.TwoModifierMembersHoldTwo`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L59)

A key with two modifier members offers two modifiers.

### method `ReDefinition.Tests.BindingMembersTests.AllModifiersWithoutOneHoldTheKeyItself`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L70)

Deferred's rule: every modifier member held with the key. One modifier
goes into both, and the key alone into both as the key itself.

### method `ReDefinition.Tests.BindingMembersTests.TextHoldsTheWholeCombination`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BindingMembersTests.cs#L94)

A key kept as text holds the whole combination, two modifiers with the key, and is written as given.

