# src/Window/SettingsWindow/SettingsWindow.Navigation.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L16)

How the settings window is found through.
The categories form a tree: the graphics' and the controls' tabs are indented under Graphics and Controls,
and shown only while one of theirs is open.
There is a search over every setting.
A mark stands on rows and categories where a change waits for Apply.
A line sets ReDefinition's own tabs apart.

### constant `ReDefinition.Window.SettingsWindow.TabIndent`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L19)

How far a child tab is indented, and the colour of the mark for a change waiting for Apply.

### constant `ReDefinition.Window.SettingsWindow.MarkColor`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L20)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.Mark`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L22)

U+2022, which the dialogs' font holds.

### method `ReDefinition.Window.SettingsWindow.ParentOf(SettingCategory)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L25)

The graphics' tabs under Graphics, the controls' under Controls.

### method `ReDefinition.Window.SettingsWindow.InDetail(SettingCategory)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L42)

Shown as groups of Detail, not as tabs: the registration format's
ShadowsAndReflections, Planets and Effects.

### method `ReDefinition.Window.SettingsWindow.NoTab(SettingCategory)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L50)

Categories with no tab of their own: Detail's groups, and General, which
is Display's upscaling section.

### method `ReDefinition.Window.SettingsWindow.TabShown(SettingCategory)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L56)

A child tab stands while its parent or one of its siblings is open.

### field `ReDefinition.Window.SettingsWindow.searchTexts`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L65)

What the search matches a row by, per row, and every text of a page.

### field `ReDefinition.Window.SettingsWindow.pageTexts`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.foldRows`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L69)

The rows a fold shows and hides itself, while searching too.

### field `ReDefinition.Window.SettingsWindow.building`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L71)

The category the rows being built belong to.

### property `ReDefinition.Window.SettingsWindow.Searching`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L74)

Whether something is typed into the search field.

### method `ReDefinition.Window.SettingsWindow.Searchable(DialogGUIBase,string)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L80)

Notes the row's search text, for the row and for the page being built; the row itself is returned.

### method `ReDefinition.Window.SettingsWindow.RowMatches(DialogGUIBase)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L95)

Whether the row's search text matches what is typed.

### field `ReDefinition.Window.SettingsWindow.pageMatchesFor`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L102)

The search the page matches were last worked out for, and the pages that matched it.

### field `ReDefinition.Window.SettingsWindow.pagesMatching`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L103)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.PageMatches(SettingCategory)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L106)

Whether any row of the page matches the search, worked out once per search.

### method `ReDefinition.Window.SettingsWindow.MakeSearchable(SettingCategory,IEnumerable<DialogGUIBase>)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L127)

Rows the search has no text for stand only while nothing is searched;
the Keys tab's rows filter themselves (KspBindingRow and the others).

### method `ReDefinition.Window.SettingsWindow.LabelOf(DialogGUIBase)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L142)

The first label among an element's descendants.

### method `ReDefinition.Window.SettingsWindow.SearchRow`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L153)

The field above the categories, and x that empties it.

### method `ReDefinition.Window.SettingsWindow.PageHeading(SettingCategory)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L174)

A page's name above its matches while searching.

### method `ReDefinition.Window.SettingsWindow.MarkedTitle(BundledSetting)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L187)

The row's name, marked while a change to it waits for Apply -- made by
hand, by a profile or by Reset.

### field `ReDefinition.Window.SettingsWindow.MarkedText.Changed, Differs, Made`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L197)

Whether the text was made changed, differing from the profile, and at all; and the text made.

### field `ReDefinition.Window.SettingsWindow.MarkedText.Text`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L198)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.markedNames`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L202)

The marked names made so far, by the row's name.

### method `ReDefinition.Window.SettingsWindow.MarkedName(string,bool,bool)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L205)

The name with the change mark and the profile mark where they apply, made anew only when one of them changes.

### constant `ReDefinition.Window.SettingsWindow.ProfileMarkColor`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L225)

A row that holds another value than the chosen profile gives it: a mark of its
own before the name, and its tooltip ends in "Default: X".

### method `ReDefinition.Window.SettingsWindow.ProfileMarked(string,bool)`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L228)

The name with the profile's mark before it where the row differs from the profile.

### method `ReDefinition.Window.SettingsWindow.DefaultTooltip(DialogGUIBase,Func<string>)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L236)

The tooltip as the row was built with it, and "Default: X" below it where
`defaultOf` gives X: kept in the element, which KSP hands to its tooltip each
frame, and in the tooltip the window attached itself (DialogTooltips).

### field `ReDefinition.Window.SettingsWindow.defaultsOf`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L256)

The chosen profile's values, by the bundled settings' keys and by ReDefinition's
own rows, for the profile last asked about.

### field `ReDefinition.Window.SettingsWindow.bundledDefaults`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L257)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownDefaults`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L258)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.DefaultsFor(string)`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L262)

Reads the profile's values into the two tables where it is not the one read last; false where there is no such
profile or none is chosen.

### method `ReDefinition.Window.SettingsWindow.BundledDefault(BundledSetting)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L281)

The profile's value of a bundled row as the row shows values, where the row holds
another one; null where it holds the profile's, the profile has none, or none is
chosen.

### method `ReDefinition.Window.SettingsWindow.OwnDefault(ModuleSetting,OwnSettings)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L292)

The profile's value of one of ReDefinition's own rows as the row shows it, where the row holds another one;
null otherwise.

### method `ReDefinition.Window.SettingsWindow.Marked(string,bool)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L309)

The name with the change mark before it while a change waits.

### field `ReDefinition.Window.SettingsWindow.keysIn`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L315)

The keys of the bundled rows by the tab they stand in, for the tabs' marks.

### method `ReDefinition.Window.SettingsWindow.NoteKey(SettingCategory,string)`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L319)

Notes a bundled row's key under the tab it stands in.

### field `ReDefinition.Window.SettingsWindow.pendingAt`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L332)

When the pending tabs were last worked out, and those that were: asked by every tab every frame, worked out
four times a second.

### field `ReDefinition.Window.SettingsWindow.pendingIn`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L333)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.CategoryPending(SettingCategory)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L337)

Whether something in the category waits for Apply -- a child's counts
for its parent, which stands when the child is folded away.

### method `ReDefinition.Window.SettingsWindow.AxesDiffer`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L374)

Whether an axis row holds another binding than KSP's axis has now.

### method `ReDefinition.Window.SettingsWindow.TabEntry(SettingCategory,Callback<bool>)`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L391)

A category's button, indented under its parent, its name marked while
something in it waits for Apply. KSP's toggle button makes a label of
its text (DialogGUIToggleButton.Create: a DialogGUILabel in a layout
among its children), and that label writes its own text in every frame
(DialogGUILabel.Update): the mark goes into the label's text.

### method `ReDefinition.Window.SettingsWindow.TabSeparator`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L420)

A thin line across the tab list.

## class `ReDefinition.Window.SettingsWindow.MarkedText`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Navigation.cs#L194)

A row's name with its marks, kept per name until either mark changes: KSP asks
for the label's text in every frame it shows.

