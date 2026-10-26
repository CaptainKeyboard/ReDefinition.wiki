# tests/ReDefinition.Tests/KeyCombinationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs)

### class `ReDefinition.Tests.KeyCombinationTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L9)

The key binding as text: what the registrations, the store and KSP's
settings.cfg hold, and what the Controls tab shows.

### method `ReDefinition.Tests.KeyCombinationTests.AKeyOnItsOwnReadsAndWritesBack`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L13)

A key without modifiers is read by its KeyCode name and written back the same.

### method `ReDefinition.Tests.KeyCombinationTests.ModifiersComeBeforeTheKey`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L24)

Up to two modifiers go before the key, joined by plus signs, and are written back so.

### method `ReDefinition.Tests.KeyCombinationTests.TheOrderOfTheModifiersDoesNotMakeAnotherCombination`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L39)

Modifiers written in another order give the same combination, written in its one order.

### method `ReDefinition.Tests.KeyCombinationTests.LeftAndRightAreToldApart`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L48)

Left and right modifiers are different combinations.

### method `ReDefinition.Tests.KeyCombinationTests.NothingAndNoneAreUnbound`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L55)

"None" and blank text are an unbound key, written back as None; no text at all is refused.

### method `ReDefinition.Tests.KeyCombinationTests.WhatCannotBeABindingIsRefused`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L72)

Text that cannot be a binding is refused: a modifier alone, the left and right mouse buttons, three
modifiers, an unknown key, a modifier after the key, or no key after the plus.

### method `ReDefinition.Tests.KeyCombinationTests.TheOtherMouseButtonsCanBeBound`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L89)

The mouse buttons beyond the two the game uses can be bound, with a modifier too.

### method `ReDefinition.Tests.KeyCombinationTests.AModifierSwitchGoesThroughLeftAndRightToNone`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L100)

A modifier switch steps from none to the left key, to the right one and back to none.

### method `ReDefinition.Tests.KeyCombinationTests.AModifierSwitchKeepsTheOtherModifier`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L113)

Switching one modifier keeps the other, and a third modifier, which has no room, changes nothing.

### method `ReDefinition.Tests.KeyCombinationTests.ANewKeyKeepsTheModifiers`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L126)

Taking a new key keeps the modifiers; a modifier or AltGr is not taken as the key.

### method `ReDefinition.Tests.KeyCombinationTests.AltGrIsNoKey`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L137)

AltGr cannot be bound and is no key in text: it is a modifier on the keyboards that have it.

### method `ReDefinition.Tests.KeyCombinationTests.KspsOwnSpellingIsTaken`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KeyCombinationTests.cs#L145)

The texts KSP's settings.cfg and other mods keep keys in, KeyCode names and None, are read as such.

