# src/Window/WindowBackdrop.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs)

### class `ReDefinition.Window.WindowBackdrop`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L25)

How the settings window stands against what is behind it. The skin's window
sprite is half transparent.

Where nothing moves behind the window -- it holds the flight, or the scene
is the main menu, the space centre or an editor -- the window is drawn
nearly opaque: the dialog's own background once more behind
its contents -- the same sprite, type and colour, stretched over the whole
window -- which a UI theme that replaces the sprite, ZTheme, covers as well.

While a flight runs behind it, the window is drawn thinner than the skin
draws it, and the rows are kept readable by their text instead: every text
gets a shadow under it (TextMeshPro's underlay). The shadow is one copy of
the font's material per font, shared by every text of that font, so the
window still draws in as few batches as before and KSP's own texts keep
their material.

### constant `ReDefinition.Window.WindowBackdrop.Name`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L28)

The backdrop image's object name.

### constant `ReDefinition.Window.WindowBackdrop.SeeThrough`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L32)

How much of the skin's own opacity the window keeps while the game runs
behind it.

### field `ReDefinition.Window.WindowBackdrop.ShadowColor`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L36)

Half a pixel of the font's size, dark and soft: enough against snow and
a bright sky, not enough to thicken the letters.

### constant `ReDefinition.Window.WindowBackdrop.ShadowOffset`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Window.WindowBackdrop.ShadowSoftness`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Window.WindowBackdrop.ShadowDilate`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Window.WindowBackdrop.shadowed`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L42)

The shadowed copy per material the texts came with.

### method `ReDefinition.Window.WindowBackdrop.Add(PopupDialog,bool)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L46)

Where the window holds what is behind it, a copy of its background behind its contents; else its background
thinner and its texts shadowed.

### method `ReDefinition.Window.WindowBackdrop.Behind(Transform)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L73)

An image stretched over its parent, behind everything else in it, out
of the layout and of the clicks.

### method `ReDefinition.Window.WindowBackdrop.SeeThroughWindow(GameObject)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L90)

The window's own background, thinner than the skin draws it.

### method `ReDefinition.Window.WindowBackdrop.ShadowTexts(GameObject)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L100)

Every text of the window drawn with its font's shadowed material.

### method `ReDefinition.Window.WindowBackdrop.Shadowed(Material)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/WindowBackdrop.cs#L112)

The shadowed copy of a font material, made once per material.

