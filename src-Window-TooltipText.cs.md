# src/Window/TooltipText.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TooltipText.cs)

### class `ReDefinition.Window.TooltipText`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TooltipText.cs#L10)

KSP's tooltip draws its text as one line across the screen: a text breaks
its own lines. The longest line any of ReDefinition's tooltips may have is
the first line of the Upscaler row's (OurModules), 83 characters; a longer
line is broken at the last space before that.

### constant `ReDefinition.Window.TooltipText.MaxLine`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TooltipText.cs#L13)

The longest line a tooltip keeps, in characters.

### method `ReDefinition.Window.TooltipText.Wrap(string)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TooltipText.cs#L16)

The text with every line longer than MaxLine broken at its last space before it.

### method `ReDefinition.Window.TooltipText.WrapAll(IEnumerable<DialogGUIBase>)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TooltipText.cs#L39)

Every tooltip of a dialog's elements, the rows of a scroll list's layout
included.

