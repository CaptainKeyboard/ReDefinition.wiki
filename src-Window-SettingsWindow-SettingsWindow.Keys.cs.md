# src/Window/SettingsWindow/SettingsWindow.Keys.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L28)

The Keys tab: every binding a player has -- ReDefinition's own, the bundled
mods' and KSP's -- with a search field above them, since KSP alone brings
about 119.

A row shows its key and takes a new one: clicked, it listens (KeyCapture),
the next key pressed is taken, Escape cancels, and the button beside it
clears the binding.
The modifiers are switches beside it, each clicked through off, left and right.
Pressed modifiers are not taken, since Windows
turns AltGr into Ctrl and right Alt at once, and a row with its modifiers in
switches stays as narrow as its key.

A combination two rows share is shown in yellow on both, and nothing is
refused (Conflicts).

What the rows show is worked out again only after a change, not in every
frame: the tab holds about 250 rows, and each would otherwise read KSP's
bindings by reflection and parse its text in every frame.

### constant `ReDefinition.Window.SettingsWindow.BindingWidth`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L31)

The widths of a binding's key button, of its clear button and of a modifier switch.

### constant `ReDefinition.Window.SettingsWindow.BindingButtonWidth`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ModifierWidth`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.KeyNameWidth`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L35)

Narrower than the other tabs': the switches stand beside every row.

### constant `ReDefinition.Window.SettingsWindow.KeySourceWidth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ListeningText`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.keySearch`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L40)

What is typed into the window's search field, trimmed; the Keys tab's rows and every other tab filter by it.

### field `ReDefinition.Window.SettingsWindow.keysVersion`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L45)

Counts every change to a binding in the tab: what the rows show is kept
until it moves. Also moved once a second, for a value a mod's own window
changed meanwhile.

### field `ReDefinition.Window.SettingsWindow.keysVersionTime`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.Shown.Version`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L52)

The version it was read at, and the text.

### field `ReDefinition.Window.SettingsWindow.Shown.Text`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.shownTexts`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L57)

The texts last read, by the row's key.

### method `ReDefinition.Window.SettingsWindow.Showing(DialogGUIBase)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L61)

Whether a row's button can be seen: not on a page left, in a group
folded, or filtered out by the search.

### method `ReDefinition.Window.SettingsWindow.KeysChanged`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L67)

Marks every row's text as due to be read again.

### method `ReDefinition.Window.SettingsWindow.KeysVersion`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L73)

The bindings' version, moved once a second besides the changes, so that a value changed elsewhere shows.

### method `ReDefinition.Window.SettingsWindow.CachedText(string,Func<string>)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L84)

A row's binding as text, read again only after a change.

### method `ReDefinition.Window.SettingsWindow.MatchesSearch(string,string)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L106)

Both a row's own name and its mod's are searched: "camera" finds KSP's
camera rows, "scatterer" the mod's. Each word of the search is looked for
on its own, in any order: "wobble camera" finds "Camera wobble external",
"scatterer shadows" Scatterer's terrain shadows.

### field `ReDefinition.Window.SettingsWindow.searchWordsFor`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L119)

The search's words, split once per search.

### field `ReDefinition.Window.SettingsWindow.searchWords`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L120)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.SearchWords`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L123)

The search's words, split anew only when the search changed.

### method `ReDefinition.Window.SettingsWindow.KeyRows`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L134)

The Keys tab's rows: every binding by its section, each section under a header that folds it.

### field `ReDefinition.Window.SettingsWindow.sectionMembers`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L201)

What a search looks through, per section: each row's name and where it
comes from.

### method `ReDefinition.Window.SettingsWindow.AddToSection(Dictionary<string,List<Func<DialogGUIBase>>>,List<string>,string,string,string,Func<DialogGUIBase>)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L205)

Adds a row's builder to its section, keeping the sections' order, and notes its name and source for the search.

### method `ReDefinition.Window.SettingsWindow.SectionName(string)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L238)

A section as its header shows it: KSP's own spelling where it is one of
KSP's groups, whatever case a registration wrote.

### field `ReDefinition.Window.SettingsWindow.kspPending`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L249)

KSP's own bindings are edited here and written on Apply, as everything
else in this window is.

### field `ReDefinition.Window.SettingsWindow.openGroups`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L256)

The sections, each folded until it is opened -- Mods open at first: a row
of a folded section is inactive, and costs nothing while the window is
dragged. All of KSP's rows at once are about a thousand elements, which
Unity would lay out again for every step of a drag. A search shows its
matches in every section. Kept as the player left them for the run.

### method `ReDefinition.Window.SettingsWindow.GroupHeader(string,int)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L261)

A section's header: a button that opens and folds it, with how many
bindings it holds.

### method `ReDefinition.Window.SettingsWindow.GroupOpen(string)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L277)

Whether a section's rows stand: while it is open, or while something is searched.

### field `ReDefinition.Window.SettingsWindow.groupsShownFor`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L283)

The groups a search leaves rows in, worked out once per search.

### field `ReDefinition.Window.SettingsWindow.groupsShown`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L284)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.GroupShown(string)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L287)

A section's title stands only while one of its rows does.

### method `ReDefinition.Window.SettingsWindow.KspBindingRow(KspKeyBindings.Binding)`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L308)

A row for one of KSP's bindings: its name, its two keys, and KSP as its source; filtered by the search.

### method `ReDefinition.Window.SettingsWindow.KspBindingControl(KspKeyBindings.Binding,bool)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L328)

One of the two keys KSP keeps per binding. A KeyBinding holds one KeyCode
and no modifier -- KSP's own modifier key is a binding of its own.

### method `ReDefinition.Window.SettingsWindow.ApplyKeyBindings`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L364)

On Apply: into GameSettings; true where one was written, for KSP's save
at the end of Apply.

### method `ReDefinition.Window.SettingsWindow.Write(KspKeyBindings.Binding,bool)`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L379)

Writes a binding's pending key to KSP's settings; false where none waits, or the write failed (logged).

### method `ReDefinition.Window.SettingsWindow.ResetKeyBindings`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L402)

Reset to defaults: ReDefinition's own bindings and the mods' go back to
their defaults with their other settings.
KSP's go back to what KSP's own reset sets: what KSP ships with the preset of the keyboard layout it
detects (KspKeyBindings.Defaults), the same KspReset loads before these
are written. Filled in only: Apply writes them.

### method `ReDefinition.Window.SettingsWindow.ResetOne(KspKeyBindings.Binding,string,bool)`

[line 415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L415)

Puts one of KSP's keys back to the layout's shipped default, where it has one.

### method `ReDefinition.Window.SettingsWindow.OwnBindingRow(ModuleSetting)`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L423)

ReDefinition's own hotkeys, over the settings copy the window edits.

### method `ReDefinition.Window.SettingsWindow.BundledBindingRow(BundledSetting,bool)`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L439)

A bundled mod's binding, over the edit model like its other settings. How
many modifiers it can hold is the mod's: Scatterer keeps one beside each of
its keys.
inKeysTab: filtered by the Keys tab's search; a binding a registration
places in another tab stands there whatever the search holds.

### field `ReDefinition.Window.SettingsWindow.ModifierPairs`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L469)

The modifiers a row switches, each with its right-hand counterpart.

### field `ReDefinition.Window.SettingsWindow.ModifierLabels`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L477)

The switches' labels, in ModifierPairs' order.

### method `ReDefinition.Window.SettingsWindow.BindingRow(string,string,string,string,Func<string>,Action<string>,Func<bool>,int,int)`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L482)

The row itself: the name, the key as a button that listens when it is
clicked, a button that clears it, switches for the modifiers, and where it
comes from.

### method `ReDefinition.Window.SettingsWindow.ModifierSwitch(string,KeyCode[],string,Func<string>,Action<string>,Func<bool>,int)`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L532)

One modifier, clicked through off, left and right. Grey where the binding
holds as many modifiers as its mod can keep and this is none of them.

### method `ReDefinition.Window.SettingsWindow.KeyText(KeyCombination)`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L566)

The key alone: the modifiers stand in their switches.

### method `ReDefinition.Window.SettingsWindow.BindingLabel(string,string)`

[line 573](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L573)

What the button shows: the key, in yellow where another row has the same
combination.

### field `ReDefinition.Window.SettingsWindow.yellowLabels`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L586)

The yellow labels made so far, by their text.

## struct `ReDefinition.Window.SettingsWindow.Shown`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Keys.cs#L49)

A row's text as last read, and the version of the bindings it was read at.

