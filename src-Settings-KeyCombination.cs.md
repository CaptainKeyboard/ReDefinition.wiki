# src/Settings/KeyCombination.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs)

### struct `ReDefinition.Settings.KeyCombination`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L16)

A key binding: up to two modifiers and one key.

Written and read as text -- "LeftAlt+F10", "F11", "None" -- the way the
registrations, the store and KSP's settings.cfg hold it. Left and right
modifiers are told apart, as Scatterer's settings do.

Everything but Pressed, Held and Released works without the game, for the
tests and the check outside it.

### constant `ReDefinition.Settings.KeyCombination.NoneText`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L19)

An unbound combination as text, as KSP's settings.cfg writes it.

### field `ReDefinition.Settings.KeyCombination.ModifierOrder`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L22)

The modifiers, in the order they are written.

### property `ReDefinition.Settings.KeyCombination.Modifiers`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L31)

The modifiers a binding can hold, in the order they are written.

### field `ReDefinition.Settings.KeyCombination.Key`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L37)

The key, None where unbound, and the modifiers in their written order, None where there are fewer.

### field `ReDefinition.Settings.KeyCombination.FirstModifier`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Settings.KeyCombination.SecondModifier`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L39)

(with the comment of the run above)

### constructor `ReDefinition.Settings.KeyCombination.KeyCombination(KeyCode,KeyCode,KeyCode)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L42)

The modifiers sorted into their written order, a modifier given twice kept once.

### field `ReDefinition.Settings.KeyCombination.None`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L60)

No key and no modifier.

### property `ReDefinition.Settings.KeyCombination.IsBound`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L63)

Whether a key is bound.

### property `ReDefinition.Settings.KeyCombination.ModifierCount`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L69)

How many modifiers it holds: 0 to 2.

### method `ReDefinition.Settings.KeyCombination.HasModifier(KeyCode)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L75)

Whether that modifier is one of its own.

### method `ReDefinition.Settings.KeyCombination.Cycled(KeyCode,KeyCode)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L82)

One modifier a step further through none, left and right, the other
modifier kept: the Keys tab's switch.

### method `ReDefinition.Settings.KeyCombination.WithKey(KeyCode)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L93)

Another key with the same modifiers.

### method `ReDefinition.Settings.KeyCombination.WithAtMost(int)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L100)

The same combination with at most that many modifiers: for a mod that
keeps fewer than two.

### method `ReDefinition.Settings.KeyCombination.IsModifier(KeyCode)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L108)

Whether the key is one of the modifiers, left or right.

### method `ReDefinition.Settings.KeyCombination.CanBind(KeyCode)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L123)

Which keys a binding can hold: the keyboard, and the mouse from its third
button on. Mouse0 and Mouse1 are the game's own -- selecting, and the
camera -- and the wheel is an axis, not a key. A modifier alone is no
binding either.
AltGr is a modifier on the keyboards that have it, which Windows reports as
left Ctrl and right Alt together.

### method `ReDefinition.Settings.KeyCombination.ToString`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L131)

"LeftAlt+F10". Unbound is "None", as KSP's settings.cfg writes it.

### method `ReDefinition.Settings.KeyCombination.TryParse(string,KeyCombination)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L143)

Takes what the mods and KSP write: a key on its own, modifiers before it
separated by "+", and "None" or nothing for unbound. False for anything
else, with None in combination.

### method `ReDefinition.Settings.KeyCombination.ParseModifier(string)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L179)

A modifier on its own, as a mod that keeps its modifiers apart writes it;
None for anything else.

### method `ReDefinition.Settings.KeyCombination.IsText(string)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L187)

Whether the text is a binding, "None" among them.

### method `ReDefinition.Settings.KeyCombination.ParseLoose(string)`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L196)

A binding as KSP keeps it: one key of any kind, a modifier among them --
THROTTLE\_UP is LeftShift -- or a combination as Parse reads it. None where
the text means nothing.

### method `ReDefinition.Settings.KeyCombination.Parse(string)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L207)

What the text means, or None where it means nothing.

### field `ReDefinition.Settings.KeyCombination.ParsedByText`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L221)

Parse's results by text, emptied once it holds more than 512.

### method `ReDefinition.Settings.KeyCombination.TryParseKey(string,KeyCode)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L225)

A KeyCode by its name, case aside; false for a name that is none.

### method `ReDefinition.Settings.KeyCombination.Equals(KeyCombination)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L245)

The same key and the same modifiers.

### method `ReDefinition.Settings.KeyCombination.Equals(object)`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L251)

Equal to another combination of the same key and modifiers.

### method `ReDefinition.Settings.KeyCombination.GetHashCode`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L257)

From the key and both modifiers, as Equals compares them.

### method `ReDefinition.Settings.KeyCombination.Pressed`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L265)

In the game: the key this frame, with exactly this combination's
modifiers held. Another modifier held means another binding is meant --
F10 does not fire while Alt+F10 is pressed.

### method `ReDefinition.Settings.KeyCombination.Held`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L272)

In the game: the key held, with exactly this combination's modifiers.

### method `ReDefinition.Settings.KeyCombination.Released`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L279)

In the game: the key let go this frame, with exactly this combination's modifiers held.

### method `ReDefinition.Settings.KeyCombination.ModifiersHeld`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeyCombination.cs#L290)

AltGr counts as right Alt, and the left Ctrl Windows presses with it is
not another modifier -- unless the binding asks for left Ctrl itself.
Whether Unity reports AltGr as a key of its own or only as left Ctrl with
right Alt, both are taken as AltGr; a left Ctrl pressed with right Alt on
purpose cannot be told from it.

