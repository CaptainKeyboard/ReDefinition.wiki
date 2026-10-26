# tests/ReDefinition.Tests/DiagnosticsWindowTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs)

### class `ReDefinition.Tests.DiagnosticsWindowTests`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L12)

The diagnostics window's decisions that need no game: what the settings file may
hold for its position and page, the keys that end the typing in its search field,
the texts it makes once, and the mods' keys while the field has the keyboard.

### method `ReDefinition.Tests.DiagnosticsWindowTests.AFloatThatIsNotANumberIsNotRead`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L16)

Parsing a float rejects NaN and the infinities as well as text that is no number.

### method `ReDefinition.Tests.DiagnosticsWindowTests.AWindowPositionOfNaNLeavesTheDefault`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L30)

A window position of NaN or infinity in the settings file leaves the default, which would otherwise
put the window where it cannot be seen.

### method `ReDefinition.Tests.DiagnosticsWindowTests.AnEnumValueThePageDoesNotHaveIsNotRead`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L46)

A page is read by its name or its number only where the page exists: no undefined numbers, flag
combinations, unknown names or empty text.

### method `ReDefinition.Tests.DiagnosticsWindowTests.AnUndefinedPageLeavesTheDefaultPage`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L63)

An undefined page in the settings file leaves the page as it was; the default is the Overview.

### method `ReDefinition.Tests.DiagnosticsWindowTests.EscapeAndReturnEndTheTyping`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L73)

Escape, Return and the keypad's Enter end the typing in the search field; other keys do not.

### method `ReDefinition.Tests.DiagnosticsWindowTests.ThePageEntryNamesTheCountOnlyWhileItChanges`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L85)

A page's entry adds the number of its options that pass the filter when there are any, and stays one
object while that number changes; without a filter or matches it is the title alone.

### method `ReDefinition.Tests.DiagnosticsWindowTests.TheChangedChipCountsAndStaysTheSameObject`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L98)

The changed chip shows its count and stays one object, its text rewritten when the count changes.

### method `ReDefinition.Tests.DiagnosticsWindowTests.ARowKeepsItsContentAndFollowsItsLabel`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L110)

A row's label is one object kept from frame to frame whose text follows the option's dynamic label;
the chip's tooltip is the reason it is greyed out where there is one, else the option's tooltip.

### method `ReDefinition.Tests.DiagnosticsWindowTests.ModsKeysAreSilentWhileTheSearchFieldHasTheKeyboard`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DiagnosticsWindowTests.cs#L132)

While the search field has the keyboard the mods' keys read as neither pressed, held nor released,
so typing a letter does not also work a mod's key.

