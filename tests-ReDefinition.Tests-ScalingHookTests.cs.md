# tests/ReDefinition.Tests/ScalingHookTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs)

### class `ReDefinition.Tests.ScalingHookTests`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L12)

The UI scaling's Harmony targets against KSP's own assembly: every method
found, and every postfix parameter Harmony binds by name present on it.

### method `ReDefinition.Tests.ScalingHookTests.EveryScalingHookFindsItsMethod`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L17)

Each of ScalingHooks.Targets() is found, its postfix exists, and every postfix parameter binds: a
`\_\_\_` name to a field of the target's type, any other (but `\_\_` specials) to a target parameter.

### method `ReDefinition.Tests.ScalingHookTests.TheRnDNodeHooksFindTheirMembers`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L45)

The R&D nodes' hooks: the method found, and every
field their prefixes and postfixes bind by name.

### method `ReDefinition.Tests.ScalingHookTests.AssertFields(MethodBase,System.Type,string[])`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L53)

Asserts the target was found and that each named hook of `owner` exists with every `\_\_\_` parameter
naming a field of the target's declaring type.

### method `ReDefinition.Tests.ScalingHookTests.EveryHookedWindowMethodTakesItsStyleFifthOrNone`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L71)

Every window method ModWindowScale hooks takes a style fifth or none at
all: the prefix without one would leave a see-through window shielded.

### method `ReDefinition.Tests.ScalingHookTests.AWindowPutElsewhereThanReturnedWasPlacedByCode`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L95)

A rect passed in where the last call returned it was dragged, if at all;
one passed in elsewhere was placed by the mod's code.

### method `ReDefinition.Tests.ScalingHookTests.KspMembersReachedByNameExist`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs#L106)

What SpaceCentreScaling and OtherScalers reach by name in KSP.

