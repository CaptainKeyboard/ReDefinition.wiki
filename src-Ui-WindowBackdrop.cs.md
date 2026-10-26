# src/Ui/WindowBackdrop.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs)

## class `ReDefinition.Ui.WindowBackdrop`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L26)

How the settings window stands against what is behind it. The skin's window
sprite is half transparent.

Where nothing moves behind the window, the window is drawn nearly opaque.
That is so where it holds the flight, or the scene
is the main menu, the space centre or an editor.
The backdrop is the dialog's own background once more behind
its contents: the same sprite, type and colour, stretched over the whole
window. A UI theme that replaces the sprite, ZTheme, covers it as well.

While a flight runs behind it, the window is drawn thinner than the skin
draws it, and the rows are kept readable by their text instead: every text
gets a shadow under it (TextMeshPro's underlay). The shadow is one copy of
the font's material per font, shared by every text of that font, so the
window still draws in as few batches as before and KSP's own texts keep
their material.

### constant `ReDefinition.Ui.WindowBackdrop.Name`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L29)

The backdrop image's object name.

### constant `ReDefinition.Ui.WindowBackdrop.SeeThrough`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L33)

How much of the skin's own opacity the window keeps while the game runs
behind it.

### field `ReDefinition.Ui.WindowBackdrop.ShadowColor`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L37)

Half a pixel of the font's size, dark and soft: enough against snow and
a bright sky, not enough to thicken the letters.

### constant `ReDefinition.Ui.WindowBackdrop.ShadowOffset`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Ui.WindowBackdrop.ShadowSoftness`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Ui.WindowBackdrop.ShadowDilate`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Ui.WindowBackdrop.shadowed`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L43)

The shadowed copy per material the texts came with.

### method `ReDefinition.Ui.WindowBackdrop.Add(PopupDialog,bool)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L47)

Where the window holds what is behind it, a copy of its background behind its contents; else its background
thinner and its texts shadowed.

### method `ReDefinition.Ui.WindowBackdrop.Behind(Transform)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L74)

An image stretched over its parent, behind everything else in it, out
of the layout and of the clicks.

### method `ReDefinition.Ui.WindowBackdrop.SeeThroughWindow(GameObject)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L91)

The window's own background, thinner than the skin draws it.

### method `ReDefinition.Ui.WindowBackdrop.ShadowTexts(GameObject)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L101)

Every text of the window drawn with its font's shadowed material.

### method `ReDefinition.Ui.WindowBackdrop.Shadowed(Material)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/WindowBackdrop.cs#L113)

The shadowed copy of a font material, made once per material.

