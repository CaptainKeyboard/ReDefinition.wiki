# src/Window/Controls/KspKeyBindings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs)

## class `ReDefinition.Window.KspKeyBindings`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L30)

KSP's own key bindings, read from GameSettings rather than listed by hand:
every static KeyBinding field there (about 119 in KSP 1.12.5), each with a
primary and a secondary key.
It also reads the keys of KSP's four custom axes.
They are no static fields but members of AXIS\_CUSTOM (AxisKeyBindingList, each
entry a plusKeyBinding and a minusKeyBinding), as KSP's input screen lists
them (InputSettings.xml in sharedassets3.assets).

A KeyBinding holds one KeyCode per key, so a combination with modifiers
cannot be one of KSP's: the key is taken and the modifiers are left, and the
row says so. KSP's own modifier key is a binding of its own (MODIFIER\_KEY).

switchState says in which situations a binding counts (settings.cfg writes it
as modeMask): two that never count together are no conflict.

KSP's defaults are the ones its own reset sets: GameSettings.SetDefaultValues
assigns every static field of GameSettings anew, and the keyboard layout's preset is
loaded over them (KspShipped, KspKeyBindings.Defaults).
Every field is saved first, the defaults are read, and
every field is put back as it was, the same objects included.

### constant `ReDefinition.Window.KspKeyBindings.Flight`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L34)

Where a binding counts: a key used on EVA and one used flying a vessel
never meet.

### constant `ReDefinition.Window.KspKeyBindings.Eva`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Window.KspKeyBindings.Editor`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Window.KspKeyBindings.Map`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Window.KspKeyBindings.Everywhere`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Name`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L45)

Its field name (or AXIS\_CUSTOM[i].plus/minusKeyBinding), its readable title, the group it stands under, the
situations it counts in (Flight, Eva ...), and its switchState mask in flight (-1 for all modes).

### field `ReDefinition.Window.KspKeyBindings.Binding.Title`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Group`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Situations`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Modes`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Binding.Get`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L52)

The KeyBinding as GameSettings holds it now: a static field, or an
entry of a custom axis.

### method `ReDefinition.Window.KspKeyBindings.Binding.Read(bool)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L55)

The key, primary or secondary, as text; None where none is bound.

### method `ReDefinition.Window.KspKeyBindings.Binding.Write(bool,string)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L63)

Any key, a modifier among them: KSP binds LeftShift to the throttle.
The KeyBinding is a class: its key is set in place.

### method `ReDefinition.Window.KspKeyBindings.Binding.Default(bool)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L72)

What KSP ships for it with the keyboard layout KSP holds now; null
where it could not be read.

### method `ReDefinition.Window.KspKeyBindings.Binding.DefaultIn(string,bool)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L78)

What KSP ships for it with the given layout's preset.

### field `ReDefinition.Window.KspKeyBindings.bindings`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L87)

The bindings once read, and the reflected fields of a KeyBinding and of its KeyCodeExtended.

### field `ReDefinition.Window.KspKeyBindings.primary`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.secondary`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.codeField`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.keyCodeExtended`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.KeyGroup.Name`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L101)

The group's name, the situations it counts in, and the field name prefixes that belong to it.

### field `ReDefinition.Window.KspKeyBindings.KeyGroup.Situations`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.KeyGroup.Prefixes`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Window.KspKeyBindings.Groups`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L107)

KSP's groups, in the order the Keys tab shows them.

### method `ReDefinition.Window.KspKeyBindings.All`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L135)

Every binding of KSP's, read once and sorted by group and title; none where KeyBinding is not the shape known.

### method `ReDefinition.Window.KspKeyBindings.AddCustomAxisKeys(FieldInfo)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L197)

KSP's custom axes: four, each with a key that pushes it up and one that
pushes it down, flown like the other flight controls. Titles as KSP's
input screen has them (#autoLOC\_8320076 ... #autoLOC\_8320083).

### method `ReDefinition.Window.KspKeyBindings.AddCustomKey(string,int,Func<object>,FieldInfo)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L220)

Adds one of a custom axis's keys, titled by KSP's text where it has one.

### method `ReDefinition.Window.KspKeyBindings.Readable(string)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L255)

PITCH\_DOWN as "Pitch down", Editor\_pitchUp as "Editor pitch up",
CustomActionGroup1 as "Custom action group 1": words apart, the first
letter upper case, the rest lower case. KSP's own texts for these rows
live in its settings screen's prefab, not beside the fields.

### method `ReDefinition.Window.KspKeyBindings.GroupOf(string)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L277)

The group a field name belongs to; General where it matches none.

### method `ReDefinition.Window.KspKeyBindings.SituationsOfGroup(string)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L285)

The situations of one of KSP's groups by its name; everywhere for any
other section.

### method `ReDefinition.Window.KspKeyBindings.GroupOrderNames`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L293)

KSP's group names, in the order they stand, General last.

### method `ReDefinition.Window.KspKeyBindings.SituationsOf(string)`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L302)

The situations a field name's binding counts in; everywhere where it matches no group.

### method `ReDefinition.Window.KspKeyBindings.GroupFor(string)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L309)

The first group with a prefix the name starts with, case aside; null for none.

### method `ReDefinition.Window.KspKeyBindings.GroupOrder(string)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L320)

A group's place in the order; after all of them for General and any other.

### method `ReDefinition.Window.KspKeyBindings.Code(object,bool)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L328)

The KeyCode of a binding's primary or secondary key; None where there is none.

### method `ReDefinition.Window.KspKeyBindings.SetCode(object,bool,KeyCode)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L337)

Sets a binding's primary or secondary key, making its KeyCodeExtended where it has none.

### field `ReDefinition.Window.KspKeyBindings.defaults`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L347)

Per layout, by its name in GameSettings.KeyboardLayouts ("Qwertz.cfg").

### field `ReDefinition.Window.KspKeyBindings.detected`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L351)

The layout detected first, which the rows keep asking for.

### method `ReDefinition.Window.KspKeyBindings.DetectedLayout(bool)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L358)

The layout KSP's own reset binds the keys to (GameSettings.ResetSettings,
decompiled: LoadLayoutKeyBindings(DetectKeyboardLayout(), true)). Asked of
the system again where `again`: the reset asks as KSP's does; the rows,
asking in every frame, take the one detected first -- KSP writes a log
line at each detection.

### method `ReDefinition.Window.KspKeyBindings.LayoutHeld`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L377)

The layout whose preset the player's keys stand on: the one chosen
(CURRENT\_LAYOUT\_SETTINGS, which KSP's reset sets to the detected one),
else the one KSP detects.

### method `ReDefinition.Window.KspKeyBindings.Defaults(string)`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L390)

KSP's own defaults of every binding (KspShipped), by field name: primary
and secondary, as KSP's reset leaves them.
That is SetDefaultValues, then the layout's preset over it.
LoadLayoutKeyBindings loads each of the layout file's nodes into the KeyBinding of that name:
Squad/Controls/Azerty.cfg pitches on Z rather than W, Qwertz.cfg moves Z and the punctuation keys.
Once per run and layout, since they
are KSP's files, not the player's.

### method `ReDefinition.Window.KspKeyBindings.Text(KeyCode)`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L422)

A KeyCode as the rows show it; None where none is bound.

## class `ReDefinition.Window.KspKeyBindings.Binding`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L41)

One of KSP's bindings: its two keys read and written through the KeyBinding GameSettings holds.

## class `ReDefinition.Window.KspKeyBindings.KeyGroup`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs#L98)

Where a name that starts like this belongs, and where its binding counts.
KSP writes its field names in more than one way -- PITCH\_DOWN,
EVA\_forward, Editor\_pitchUp, CustomActionGroup1 -- so they are matched
without regard to case. What matches nothing stands under General and
counts everywhere.

