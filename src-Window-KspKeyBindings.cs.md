# src/Window/KspKeyBindings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs)

### class `ReDefinition.Window.KspKeyBindings`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L31)

KSP's own key bindings, read from GameSettings rather than listed by hand:
every static KeyBinding field there (about 119 in KSP 1.12.5), each with a
primary and a secondary key -- and the keys of KSP's four custom axes, which
are no static fields but members of AXIS\_CUSTOM (AxisKeyBindingList, each
entry a plusKeyBinding and a minusKeyBinding), as KSP's input screen lists
them (InputSettings.xml in sharedassets3.assets).

A KeyBinding holds one KeyCode per key, so a combination with modifiers
cannot be one of KSP's: the key is taken and the modifiers are left, and the
row says so. KSP's own modifier key is a binding of its own (MODIFIER\_KEY).

switchState says in which situations a binding counts (settings.cfg writes it
as modeMask): two that never count together are no conflict.

KSP's defaults are the ones its own reset sets: GameSettings.SetDefaultValues
assigns every static field of GameSettings anew -- 119 new KeyBindings among
them -- and does nothing else (its IL in KSP 1.12.5: stores to its own fields
and constructors without side effects), and the keyboard layout's preset is
loaded over them. Every field is saved first, the defaults are read, and
every field is put back as it was, the same objects included: nothing that
holds one of KSP's bindings sees a change.

### constant `ReDefinition.Window.KspKeyBindings.Flight`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L35)

Where a binding counts: a key used on EVA and one used flying a vessel
never meet.

### constant `ReDefinition.Window.KspKeyBindings.Eva`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Window.KspKeyBindings.Editor`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Window.KspKeyBindings.Map`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Window.KspKeyBindings.Everywhere`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L39)

(with the comment of the run above)

### class `ReDefinition.Window.KspKeyBindings.Binding`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L42)

One of KSP's bindings: its two keys read and written through the KeyBinding GameSettings holds.

### field `ReDefinition.Window.KspKeyBindings.Binding.Name`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L46)

Its field name (or AXIS\_CUSTOM[i].plus/minusKeyBinding), its readable title, the group it stands under, the
situations it counts in (Flight, Eva ...), and its switchState mask in flight (-1 for all modes).

### field `ReDefinition.Window.KspKeyBindings.Binding.Title`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Group`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Situations`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Modes`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Get`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L53)

The KeyBinding as GameSettings holds it now: a static field, or an
entry of a custom axis.

### method `ReDefinition.Window.KspKeyBindings.Binding.Read(bool)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L56)

The key, primary or secondary, as text; None where none is bound.

### method `ReDefinition.Window.KspKeyBindings.Binding.Write(bool,string)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L64)

Any key, a modifier among them: KSP binds LeftShift to the throttle.
The KeyBinding is a class: its key is set in place.

### method `ReDefinition.Window.KspKeyBindings.Binding.Default(bool)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L73)

What KSP ships for it with the keyboard layout KSP holds now; null
where it could not be read.

### method `ReDefinition.Window.KspKeyBindings.Binding.DefaultIn(string,bool)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L79)

What KSP ships for it with the given layout's preset.

### field `ReDefinition.Window.KspKeyBindings.bindings`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L88)

The bindings once read, and the reflected fields of a KeyBinding and of its KeyCodeExtended.

### field `ReDefinition.Window.KspKeyBindings.primary`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.secondary`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.codeField`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.keyCodeExtended`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L92)

(with the comment of the run above)

### class `ReDefinition.Window.KspKeyBindings.KeyGroup`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L99)

Where a name that starts like this belongs, and where its binding counts.
KSP writes its field names in more than one way -- PITCH\_DOWN,
EVA\_forward, Editor\_pitchUp, CustomActionGroup1 -- so they are matched
without regard to case. What matches nothing stands under General and
counts everywhere.

### field `ReDefinition.Window.KspKeyBindings.KeyGroup.Name`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L102)

The group's name, the situations it counts in, and the field name prefixes that belong to it.

### field `ReDefinition.Window.KspKeyBindings.KeyGroup.Situations`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.KeyGroup.Prefixes`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Groups`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L108)

KSP's groups, in the order the Keys tab shows them.

### method `ReDefinition.Window.KspKeyBindings.All`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L136)

Every binding of KSP's, read once and sorted by group and title; none where KeyBinding is not the shape known.

### method `ReDefinition.Window.KspKeyBindings.AddCustomAxisKeys(FieldInfo)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L198)

KSP's custom axes: four, each with a key that pushes it up and one that
pushes it down, flown like the other flight controls. Titles as KSP's
input screen has them (#autoLOC\_8320076 ... #autoLOC\_8320083).

### method `ReDefinition.Window.KspKeyBindings.AddCustomKey(string,int,Func<object>,FieldInfo)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L221)

Adds one of a custom axis's keys, titled by KSP's text where it has one.

### method `ReDefinition.Window.KspKeyBindings.Readable(string)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L256)

PITCH\_DOWN as "Pitch down", Editor\_pitchUp as "Editor pitch up",
CustomActionGroup1 as "Custom action group 1": words apart, the first
letter upper case, the rest lower case. KSP's own texts for these rows
live in its settings screen's prefab, not beside the fields.

### method `ReDefinition.Window.KspKeyBindings.GroupOf(string)`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L278)

The group a field name belongs to; General where it matches none.

### method `ReDefinition.Window.KspKeyBindings.SituationsOfGroup(string)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L286)

The situations of one of KSP's groups by its name; everywhere for any
other section.

### method `ReDefinition.Window.KspKeyBindings.GroupOrderNames`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L294)

KSP's group names, in the order they stand, General last.

### method `ReDefinition.Window.KspKeyBindings.SituationsOf(string)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L303)

The situations a field name's binding counts in; everywhere where it matches no group.

### method `ReDefinition.Window.KspKeyBindings.GroupFor(string)`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L310)

The first group with a prefix the name starts with, case aside; null for none.

### method `ReDefinition.Window.KspKeyBindings.GroupOrder(string)`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L321)

A group's place in the order; after all of them for General and any other.

### method `ReDefinition.Window.KspKeyBindings.Code(object,bool)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L329)

The KeyCode of a binding's primary or secondary key; None where there is none.

### method `ReDefinition.Window.KspKeyBindings.SetCode(object,bool,KeyCode)`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L338)

Sets a binding's primary or secondary key, making its KeyCodeExtended where it has none.

### field `ReDefinition.Window.KspKeyBindings.defaults`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L348)

Per layout, by its name in GameSettings.KeyboardLayouts ("Qwertz.cfg").

### field `ReDefinition.Window.KspKeyBindings.detected`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L352)

The layout detected first, which the rows keep asking for.

### method `ReDefinition.Window.KspKeyBindings.DetectedLayout(bool)`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L359)

The layout KSP's own reset binds the keys to (GameSettings.ResetSettings,
decompiled: LoadLayoutKeyBindings(DetectKeyboardLayout(), true)). Asked of
the system again where `again`: the reset asks as KSP's does; the rows,
asking in every frame, take the one detected first -- KSP writes a log
line at each detection.

### method `ReDefinition.Window.KspKeyBindings.LayoutHeld`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L378)

The layout whose preset the player's keys stand on: the one chosen
(CURRENT\_LAYOUT\_SETTINGS, which KSP's reset sets to the detected one),
else the one KSP detects.

### method `ReDefinition.Window.KspKeyBindings.Defaults(string)`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L391)

KSP's own defaults of every binding (KspShipped), by field name: primary
and secondary, as KSP's reset leaves them -- SetDefaultValues, then the
layout's preset over it (LoadLayoutKeyBindings loads each of the layout
file's nodes into the KeyBinding of that name: Squad/Controls/Azerty.cfg
pitches on Z rather than W, Qwertz.cfg moves Z and the punctuation
keys). Once per run and layout -- they
are KSP's files, not the player's.

### method `ReDefinition.Window.KspKeyBindings.Text(KeyCode)`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspKeyBindings.cs#L423)

A KeyCode as the rows show it; None where none is bound.

