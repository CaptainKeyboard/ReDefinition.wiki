# src/Window/SettingsWindow.Navigation.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L14)

How the settings window is found through: the categories as a tree -- the
graphics' and the controls' tabs indented under Graphics and Controls, and
shown only while one of theirs is open -- a search over every setting, a
mark on rows and categories where a change waits for Apply, and a line that
sets ReDefinition's own tabs apart.

### constant `ReDefinition.Window.SettingsWindow.TabIndent`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L17)

How far a child tab is indented, and the colour of the mark for a change waiting for Apply.

### constant `ReDefinition.Window.SettingsWindow.MarkColor`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L18)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.Mark`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L20)

U+2022, which the dialogs' font holds.

### method `ReDefinition.Window.SettingsWindow.ParentOf(SettingCategory)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L23)

The graphics' tabs under Graphics, the controls' under Controls.

### method `ReDefinition.Window.SettingsWindow.InDetail(SettingCategory)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L40)

Shown as groups of Detail, not as tabs: the registration format's
ShadowsAndReflections, Planets and Effects.

### method `ReDefinition.Window.SettingsWindow.NoTab(SettingCategory)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L48)

Categories with no tab of their own: Detail's groups, and General, which
is Display's upscaling section.

### method `ReDefinition.Window.SettingsWindow.TabShown(SettingCategory)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L54)

A child tab stands while its parent or one of its siblings is open.

### field `ReDefinition.Window.SettingsWindow.searchTexts`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L63)

What the search matches a row by, per row, and every text of a page.

### field `ReDefinition.Window.SettingsWindow.pageTexts`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.foldRows`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L67)

The rows a fold shows and hides itself, while searching too.

### field `ReDefinition.Window.SettingsWindow.building`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L69)

The category the rows being built belong to.

### property `ReDefinition.Window.SettingsWindow.Searching`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L72)

Whether something is typed into the search field.

### method `ReDefinition.Window.SettingsWindow.Searchable(DialogGUIBase,string)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L78)

Notes the row's search text, for the row and for the page being built; the row itself is returned.

### method `ReDefinition.Window.SettingsWindow.RowMatches(DialogGUIBase)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L93)

Whether the row's search text matches what is typed.

### field `ReDefinition.Window.SettingsWindow.pageMatchesFor`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L100)

The search the page matches were last worked out for, and the pages that matched it.

### field `ReDefinition.Window.SettingsWindow.pagesMatching`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L101)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.PageMatches(SettingCategory)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L104)

Whether any row of the page matches the search, worked out once per search.

### method `ReDefinition.Window.SettingsWindow.MakeSearchable(SettingCategory,IEnumerable<DialogGUIBase>)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L125)

Rows the search has no text for stand only while nothing is searched;
the Keys tab's rows filter themselves (KspBindingRow and the others).

### method `ReDefinition.Window.SettingsWindow.LabelOf(DialogGUIBase)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L140)

The first label among an element's descendants.

### method `ReDefinition.Window.SettingsWindow.SearchRow`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L151)

The field above the categories, and x that empties it.

### method `ReDefinition.Window.SettingsWindow.PageHeading(SettingCategory)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L172)

A page's name above its matches while searching.

### method `ReDefinition.Window.SettingsWindow.MarkedTitle(BundledSetting)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L185)

The row's name, marked while a change to it waits for Apply -- made by
hand, by a profile or by Reset.

### class `ReDefinition.Window.SettingsWindow.MarkedText`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L192)

A row's name with its marks, kept per name until either mark changes: KSP asks
for the label's text in every frame it shows.

### field `ReDefinition.Window.SettingsWindow.MarkedText.Changed, Differs, Made`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L195)

Whether the text was made changed, differing from the profile, and at all; and the text made.

### field `ReDefinition.Window.SettingsWindow.MarkedText.Text`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L196)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.markedNames`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L200)

The marked names made so far, by the row's name.

### method `ReDefinition.Window.SettingsWindow.MarkedName(string,bool,bool)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L203)

The name with the change mark and the profile mark where they apply, made anew only when one of them changes.

### constant `ReDefinition.Window.SettingsWindow.ProfileMarkColor`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L223)

A row that holds another value than the chosen profile gives it: a mark of its
own before the name, and its tooltip ends in "Default: X".

### method `ReDefinition.Window.SettingsWindow.ProfileMarked(string,bool)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L226)

The name with the profile's mark before it where the row differs from the profile.

### method `ReDefinition.Window.SettingsWindow.DefaultTooltip(DialogGUIBase,Func<string>)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L234)

The tooltip as the row was built with it, and "Default: X" below it where
`defaultOf` gives X: kept in the element, which KSP hands to its tooltip each
frame, and in the tooltip the window attached itself (DialogTooltips).

### field `ReDefinition.Window.SettingsWindow.defaultsOf`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L254)

The chosen profile's values, by the bundled settings' keys and by ReDefinition's
own rows, for the profile last asked about.

### field `ReDefinition.Window.SettingsWindow.bundledDefaults`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L255)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownDefaults`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L256)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.DefaultsFor(string)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L260)

Reads the profile's values into the two tables where it is not the one read last; false where there is no such
profile or none is chosen.

### method `ReDefinition.Window.SettingsWindow.BundledDefault(BundledSetting)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L279)

The profile's value of a bundled row as the row shows values, where the row holds
another one; null where it holds the profile's, the profile has none, or none is
chosen.

### method `ReDefinition.Window.SettingsWindow.OwnDefault(ModuleSetting,OwnSettings)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L290)

The profile's value of one of ReDefinition's own rows as the row shows it, where the row holds another one;
null otherwise.

### method `ReDefinition.Window.SettingsWindow.Marked(string,bool)`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L307)

The name with the change mark before it while a change waits.

### field `ReDefinition.Window.SettingsWindow.keysIn`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L313)

The keys of the bundled rows by the tab they stand in, for the tabs' marks.

### method `ReDefinition.Window.SettingsWindow.NoteKey(SettingCategory,string)`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L317)

Notes a bundled row's key under the tab it stands in.

### field `ReDefinition.Window.SettingsWindow.pendingAt`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L330)

When the pending tabs were last worked out, and those that were: asked by every tab every frame, worked out
four times a second.

### field `ReDefinition.Window.SettingsWindow.pendingIn`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L331)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.CategoryPending(SettingCategory)`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L335)

Whether something in the category waits for Apply -- a child's counts
for its parent, which stands when the child is folded away.

### method `ReDefinition.Window.SettingsWindow.AxesDiffer`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L372)

Whether an axis row holds another binding than KSP's axis has now.

### method `ReDefinition.Window.SettingsWindow.TabEntry(SettingCategory,Callback<bool>)`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L389)

A category's button, indented under its parent, its name marked while
something in it waits for Apply. KSP's toggle button makes a label of
its text (DialogGUIToggleButton.Create: a DialogGUILabel in a layout
among its children), and that label writes its own text in every frame
(DialogGUILabel.Update): the mark goes into the label's text.

### method `ReDefinition.Window.SettingsWindow.TabSeparator`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Navigation.cs#L418)

A thin line across the tab list.

