# src/Window/Conflicts.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs)

## class `ReDefinition.Window.Conflicts`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L24)

Which bindings in the Keys tab share a combination in the same situation.

A binding counts in situations -- flying a vessel, on EVA, in the editor, in
map view (KspKeyBindings): B brakes a vessel and boards one on EVA, and the
two never meet. Within flight KSP's switchState tells modes apart as well:
Space stages, and in docking mode switches translation and rotation. Two
bindings KSP itself ships on the same key -- W pitches and drives a rover --
are KSP's choice, not the player's, and are not marked while both stand
at KSP's default. A binding of ReDefinition or of a mod counts everywhere.
KSP's own bindings fire on their key whatever modifiers are held
(ExtendedInput.GetKeyDown asks Input.GetKeyDown of the key and nothing
more): RightCtrl+RightShift+U switches KSP's lights on U as well. Against one
of KSP's, only the key counts.

Nothing is refused: a shared combination is shown in yellow, and the player
decides.

### field `ReDefinition.Window.Conflicts.Entry.Key`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L30)

Its key, its text as the row holds it now, the situations it counts in, and KSP's switchState mask (-1: all).

### field `ReDefinition.Window.Conflicts.Entry.Text`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.Entry.Situations`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.Entry.Modes`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.Entry.Shipped`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L35)

What KSP ships for it; null for a binding that is not KSP's.

### field `ReDefinition.Window.Conflicts.Entry.Row`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L38)

The row it marks: its own key, or for a crossed combination
(RegisterCrossed) the row whose key it holds.

### field `ReDefinition.Window.Conflicts.Entry.Apart`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L41)

Entries of one mod's crossed bindings, which are never compared with
each other; null for the others.

### field `ReDefinition.Window.Conflicts.entries`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L45)

The bindings registered since the window was built, and the rows marked as sharing at the last count.

### field `ReDefinition.Window.Conflicts.sharing`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.keysNow`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L49)

Filled again at each count, never built again: the tab holds every one
of KSP's bindings.

### field `ReDefinition.Window.Conflicts.textsNow`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.modesNow`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.situationsNow`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.shippedNow`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.parsedNow`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Window.Conflicts.countedVersion`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L55)

(with the comment of the run above)

### method `ReDefinition.Window.Conflicts.Clear`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L58)

Forgets every binding: the window is built anew.

### method `ReDefinition.Window.Conflicts.Register(string,Func<string>,int,int,Func<string>)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L67)

From the rows as they are built: where the binding counts, KSP's
switchState within flight, or -1, and what KSP ships for one of its own.

### method `ReDefinition.Window.Conflicts.RegisterCrossed(string,string,Func<string>,int)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L80)

A mod that opens one thing on either modifier with either key, such as Scatterer's
window.
Its row and the combination crossed with the other row's modifier
both count, the crossed one marking the row.
The mod's own rows are no conflict with each other (they open the same window).

### method `ReDefinition.Window.Conflicts.Crossed(string,string)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L93)

The other row's modifier with this row's key. Where the other row holds no
modifier its key is written as its modifier (ScattererBehaviour.ReachBinding),
so that key held is the modifier crossed with this one.

### method `ReDefinition.Window.Conflicts.Shares(string,int)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L105)

Counted again only when the rows' version has moved: every row asks in
every frame, and the count reads every binding.

### method `ReDefinition.Window.Conflicts.Count(int)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L112)

Reads every binding's text and works out which rows share a combination, once per version.

### field `ReDefinition.Window.Conflicts.apartNow`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L142)

Each binding's `apart` group at the last count.

### method `ReDefinition.Window.Conflicts.Sharing(IList<string>,IList<string>,IList<int>,IList<int>,IList<string>)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L145)

The same without crossed bindings kept apart.

### method `ReDefinition.Window.Conflicts.Sharing(IList<string>,IList<string>,IList<int>,IList<int>,IList<string>,IList<string>)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L156)

Which of the bindings given share a combination with another that counts
in the same situation.
shipped holds KSP's default of each of its own bindings, null for the others.
Two with the same `apart` are never compared (null: none are kept apart).
Without the game, for the tests.

### method `ReDefinition.Window.Conflicts.ShippedTogether(string,string)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L187)

A KSP binding that stands at what KSP ships.

### method `ReDefinition.Window.Conflicts.Safe(Func<string>)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L193)

The text the call reads; None where it throws.

## class `ReDefinition.Window.Conflicts.Entry`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Conflicts.cs#L27)

One binding registered by its row.

