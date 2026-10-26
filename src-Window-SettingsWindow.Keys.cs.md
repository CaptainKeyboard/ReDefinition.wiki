# src/Window/SettingsWindow.Keys.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L26)

The Keys tab: every binding a player has -- ReDefinition's own, the bundled
mods' and KSP's -- with a search field above them, since KSP alone brings
about 119.

A row shows its key and takes a new one: clicked, it listens (KeyCapture),
the next key pressed is taken, Escape cancels, and the button beside it
clears the binding. The modifiers are switches beside it, each clicked
through off, left and right: pressed modifiers are not taken, since Windows
turns AltGr into Ctrl and right Alt at once, and a row with its modifiers in
switches stays as narrow as its key.

A combination two rows share is shown in yellow on both, and nothing is
refused (Conflicts).

What the rows show is worked out again only after a change, not in every
frame: the tab holds about 250 rows, and each would otherwise read KSP's
bindings by reflection and parse its text in every frame.

### constant `ReDefinition.Window.SettingsWindow.BindingWidth`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L29)

The widths of a binding's key button, of its clear button and of a modifier switch.

### constant `ReDefinition.Window.SettingsWindow.BindingButtonWidth`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ModifierWidth`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.KeyNameWidth`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L33)

Narrower than the other tabs': the switches stand beside every row.

### constant `ReDefinition.Window.SettingsWindow.KeySourceWidth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ListeningText`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.keySearch`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L38)

What is typed into the window's search field, trimmed; the Keys tab's rows and every other tab filter by it.

### field `ReDefinition.Window.SettingsWindow.keysVersion`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L43)

Counts every change to a binding in the tab: what the rows show is kept
until it moves. Also moved once a second, for a value a mod's own window
changed meanwhile.

### field `ReDefinition.Window.SettingsWindow.keysVersionTime`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L44)

(with the comment of the run above)

### struct `ReDefinition.Window.SettingsWindow.Shown`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L47)

A row's text as last read, and the version of the bindings it was read at.

### field `ReDefinition.Window.SettingsWindow.Shown.Version`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L50)

The version it was read at, and the text.

### field `ReDefinition.Window.SettingsWindow.Shown.Text`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.shownTexts`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L55)

The texts last read, by the row's key.

### method `ReDefinition.Window.SettingsWindow.Showing(DialogGUIBase)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L59)

Whether a row's button can be seen: not on a page left, in a group
folded, or filtered out by the search.

### method `ReDefinition.Window.SettingsWindow.KeysChanged`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L65)

Marks every row's text as due to be read again.

### method `ReDefinition.Window.SettingsWindow.KeysVersion`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L71)

The bindings' version, moved once a second besides the changes, so that a value changed elsewhere shows.

### method `ReDefinition.Window.SettingsWindow.CachedText(string,Func<string>)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L82)

A row's binding as text, read again only after a change.

### method `ReDefinition.Window.SettingsWindow.MatchesSearch(string,string)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L104)

Both a row's own name and its mod's are searched: "camera" finds KSP's
camera rows, "scatterer" the mod's. Each word of the search is looked for
on its own, in any order: "wobble camera" finds "Camera wobble external",
"scatterer shadows" Scatterer's terrain shadows.

### field `ReDefinition.Window.SettingsWindow.searchWordsFor`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L117)

The search's words, split once per search.

### field `ReDefinition.Window.SettingsWindow.searchWords`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L118)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.SearchWords`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L121)

The search's words, split anew only when the search changed.

### method `ReDefinition.Window.SettingsWindow.KeyRows`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L132)

The Keys tab's rows: every binding by its section, each section under a header that folds it.

### field `ReDefinition.Window.SettingsWindow.sectionMembers`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L199)

What a search looks through, per section: each row's name and where it
comes from.

### method `ReDefinition.Window.SettingsWindow.AddToSection(Dictionary<string,List<Func<DialogGUIBase>>>,List<string>,string,string,string,Func<DialogGUIBase>)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L203)

Adds a row's builder to its section, keeping the sections' order, and notes its name and source for the search.

### method `ReDefinition.Window.SettingsWindow.SectionName(string)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L236)

A section as its header shows it: KSP's own spelling where it is one of
KSP's groups, whatever case a registration wrote.

### field `ReDefinition.Window.SettingsWindow.kspPending`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L247)

KSP's own bindings are edited here and written on Apply, as everything
else in this window is.

### field `ReDefinition.Window.SettingsWindow.openGroups`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L254)

The sections, each folded until it is opened -- Mods open at first: a row
of a folded section is inactive, and costs nothing while the window is
dragged. All of KSP's rows at once are about a thousand elements, which
Unity would lay out again for every step of a drag. A search shows its
matches in every section. Kept as the player left them for the run.

### method `ReDefinition.Window.SettingsWindow.GroupHeader(string,int)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L259)

A section's header: a button that opens and folds it, with how many
bindings it holds.

### method `ReDefinition.Window.SettingsWindow.GroupOpen(string)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L275)

Whether a section's rows stand: while it is open, or while something is searched.

### field `ReDefinition.Window.SettingsWindow.groupsShownFor`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L281)

The groups a search leaves rows in, worked out once per search.

### field `ReDefinition.Window.SettingsWindow.groupsShown`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L282)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.GroupShown(string)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L285)

A section's title stands only while one of its rows does.

### method `ReDefinition.Window.SettingsWindow.KspBindingRow(KspKeyBindings.Binding)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L306)

A row for one of KSP's bindings: its name, its two keys, and KSP as its source; filtered by the search.

### method `ReDefinition.Window.SettingsWindow.KspBindingControl(KspKeyBindings.Binding,bool)`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L326)

One of the two keys KSP keeps per binding. A KeyBinding holds one KeyCode
and no modifier -- KSP's own modifier key is a binding of its own.

### method `ReDefinition.Window.SettingsWindow.ApplyKeyBindings`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L362)

On Apply: into GameSettings; true where one was written, for KSP's save
at the end of Apply.

### method `ReDefinition.Window.SettingsWindow.Write(KspKeyBindings.Binding,bool)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L377)

Writes a binding's pending key to KSP's settings; false where none waits, or the write failed (logged).

### method `ReDefinition.Window.SettingsWindow.ResetKeyBindings`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L400)

Reset to defaults: ReDefinition's own bindings and the mods' go back to
their defaults with their other settings, and KSP's to what KSP's own
reset sets -- what KSP ships with the preset of the keyboard layout it
detects (KspKeyBindings.Defaults), the same KspReset loads before these
are written. Filled in only: Apply writes them.

### method `ReDefinition.Window.SettingsWindow.ResetOne(KspKeyBindings.Binding,string,bool)`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L413)

Puts one of KSP's keys back to the layout's shipped default, where it has one.

### method `ReDefinition.Window.SettingsWindow.OwnBindingRow(ModuleSetting)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L421)

ReDefinition's own hotkeys, over the settings copy the window edits.

### method `ReDefinition.Window.SettingsWindow.BundledBindingRow(BundledSetting,bool)`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L437)

A bundled mod's binding, over the edit model like its other settings. How
many modifiers it can hold is the mod's: Scatterer keeps one beside each of
its keys.
inKeysTab: filtered by the Keys tab's search; a binding a registration
places in another tab stands there whatever the search holds.

### field `ReDefinition.Window.SettingsWindow.ModifierPairs`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L467)

The modifiers a row switches, each with its right-hand counterpart.

### field `ReDefinition.Window.SettingsWindow.ModifierLabels`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L475)

The switches' labels, in ModifierPairs' order.

### method `ReDefinition.Window.SettingsWindow.BindingRow(string,string,string,string,Func<string>,Action<string>,Func<bool>,int,int)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L480)

The row itself: the name, the key as a button that listens when it is
clicked, a button that clears it, switches for the modifiers, and where it
comes from.

### method `ReDefinition.Window.SettingsWindow.ModifierSwitch(string,KeyCode[],string,Func<string>,Action<string>,Func<bool>,int)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L530)

One modifier, clicked through off, left and right. Grey where the binding
holds as many modifiers as its mod can keep and this is none of them.

### method `ReDefinition.Window.SettingsWindow.KeyText(KeyCombination)`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L564)

The key alone: the modifiers stand in their switches.

### method `ReDefinition.Window.SettingsWindow.BindingLabel(string,string)`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L571)

What the button shows: the key, in yellow where another row has the same
combination.

### field `ReDefinition.Window.SettingsWindow.yellowLabels`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Keys.cs#L584)

The yellow labels made so far, by their text.

