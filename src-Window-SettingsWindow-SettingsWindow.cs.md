# src/Window/SettingsWindow/SettingsWindow.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L30)

One window for the settings -- KSP's own, ReDefinition's and those of the
mods bundled here -- sorted by feature, as KSP's own settings screen sorts,
with the mod a setting comes from named beside it.

Built like KSP's in-game settings dialog (MiniSettings, decompiled): a
MultiOptionDialog in the MiniSettingsSkin, section buttons in the skin's
first custom style, a scroll list, and Apply, Accept and Cancel with
KSP's own strings.
So ZTheme, which replaces KSP's UI textures by
name, themes it with the rest of KSP's dialogs.

It edits copies, as KSP's dialog does: the upscaler's settings in an
OwnSettings copy committed through ReDefinitionAddon.Apply, the other
mods' values in the edit model (SettingsEdit) committed through
BundledSettings. Cancel leaves everything as it was. This is the view:
what the rows hold, where their values came from and what Apply does with
them are the model's.

### constant `ReDefinition.Window.SettingsWindow.WindowWidth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L34)

The window's size, the tab column's width, the page's size, and the widths of a row's columns -- name,
control, value, source -- and its height, and the widths of the Reset and restart buttons.

### constant `ReDefinition.Window.SettingsWindow.WindowHeight`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.TabWidth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.PageWidth`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.PageHeight`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.NameWidth`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ControlWidth`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ValueWidth`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.SourceWidth`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.RowHeight`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.ResetWidth`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.Window.SettingsWindow.RestartWidth`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.dialog`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L49)

The dialog while it is open, null otherwise; the tab shown; ReDefinition's own settings as the window edits
them (a copy from opening, and the changed one).

### field `ReDefinition.Window.SettingsWindow.current`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.edit`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.model`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L55)

The bundled settings' rows: their values, where each came from, and
Apply's steps.

### field `ReDefinition.Window.SettingsWindow.profiles`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L58)

The graphics profiles, Low to Max, read once per opening.

### field `ReDefinition.Window.SettingsWindow.shownKeys`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L62)

The settings the window has a row for: what SyncFromMods follows, with
every setting of a mod whose own window is open.

### field `ReDefinition.Window.SettingsWindow.dueMods`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L66)

Mods whose every setting the next sync reads: KSP's, once its own
settings screen has applied (FollowModSoon).

### property `ReDefinition.Window.SettingsWindow.Visible`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L69)

Whether the window is open.

### property `ReDefinition.Window.SettingsWindow.HasUnapplied`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L72)

Whether something in the window waits for Accept.

### method `ReDefinition.Window.SettingsWindow.TextFieldFocused`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L76)

Whether a text field of this window -- the Keys tab's search -- has the
keyboard (KeyCapture keeps the game's keys from it meanwhile).

### method `ReDefinition.Window.SettingsWindow.Toggle`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L90)

Opens the window, or closes it where it is open: the toolbar button and the hotkey.

### method `ReDefinition.Window.SettingsWindow.OpenOn(SettingCategory)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L98)

The window open on a tab, built anew where it is open already: for the probe's shots
(-redefinitionProbeSettingsWindow), which show a setting after the probe changed it.

### method `ReDefinition.Window.SettingsWindow.Close`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L106)

Closes the window and lets go of what it held: the flight, a row listening for a key or an axis.

### method `ReDefinition.Window.SettingsWindow.Open`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L119)

Builds and opens the window on the tab last shown, from the settings as they are now; a failure is logged and
leaves it closed.

### method `ReDefinition.Window.SettingsWindow.ReadBundled`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L188)

What the controls start from: each mod's value as it is now, the one
ReDefinition keeps where the mod cannot take it now (BundledSettings.Current). After Apply and
Restore too, where the rows are built already.

### method `ReDefinition.Window.SettingsWindow.CurrentValues`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L195)

Every installed mod's settings with the value each has now.

### method `ReDefinition.Window.SettingsWindow.Build(UISkinDef)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L205)

The window's content: the tab column beside the pages, one page per tab with rows, and the buttons at the foot.

### method `ReDefinition.Window.SettingsWindow.PendingButton(string,Callback,bool)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L292)

Accept and Cancel while something waits for them, Close otherwise. Accept
and Cancel keep the window open; Close closes it.

### method `ReDefinition.Window.SettingsWindow.RestartButton`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L301)

Where a change waits for a restart: applied, then KSP saved where a game
is loaded and started again (GameRestart).

### method `ReDefinition.Window.SettingsWindow.ConfirmRestart`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L313)

KSP closes: asked first.

### method `ReDefinition.Window.SettingsWindow.Title(SettingCategory)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L322)

A tab's name in the tab column and as its page's heading.

### method `ReDefinition.Window.SettingsWindow.Rows(SettingCategory)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L346)

A tab's rows: Graphics' profiles, Detail's groups, or the tab's own rows and the mods' settings, with the
Advanced row of the mods that have their own window.

### method `ReDefinition.Window.SettingsWindow.AddTabRows(SettingCategory,List<DialogGUIBase>)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L377)

The rows of the tabs that hold more than the registrations' settings:
Interface, Keys and Axes.

### method `ReDefinition.Window.SettingsWindow.AddBundledRows(SettingCategory,List<DialogGUIBase>,bool)`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L396)

The registrations' settings of a tab, by section, with ReDefinition's own
rows in theirs, and the upscaling section where it is not done yet.

### method `ReDefinition.Window.SettingsWindow.OwnLayout`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L460)

ReDefinition's own rows, laid out as the bundled mods' are.

### method `ReDefinition.Window.SettingsWindow.OwnRowsBySection(SettingCategory)`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L478)

ReDefinition's own rows of a tab other than General and Mods / Toolbar,
by the section they join (OurModules: Row, Section): the flight UI's in
Gameplay, with KSP's Flight group.

### method `ReDefinition.Window.SettingsWindow.AddOwn(Dictionary<string,List<DialogGUIBase>>,string,DialogGUIBase,string)`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L497)

Adds a row of ReDefinition's own to its section's list, searchable by its title and section.

### method `ReDefinition.Window.SettingsWindow.OwnDialogRow(ModuleDialog)`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L506)

An own dialog's button where a row's control stands, as a mod's DIALOG row has it.

### method `ReDefinition.Window.SettingsWindow.OpenOwnDialog(ModuleDialog)`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L518)

Opens one of ReDefinition's own dialogs over the window; a dialog whose content throws is logged and not opened.

### method `ReDefinition.Window.SettingsWindow.TakeOwn(Dictionary<string,List<DialogGUIBase>>,string)`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L534)

Takes ReDefinition's own rows of the section out of the list, for its fold; none where it has none.

### method `ReDefinition.Window.SettingsWindow.OwnPending(SettingCategory,bool)`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L544)

Whether one of ReDefinition's own rows in a tab waits for Accept; under
Mods / Toolbar, Better Time Warp's button among the toolbar's too.

### method `ReDefinition.Window.SettingsWindow.AddUpscaling(List<DialogGUIBase>)`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L559)

Display's ReDefinition part, in three groups: Upscaling, Frame generation and Raytracing.
Each has the settings that belong to it.
Under a technique stands what can be downloaded or installed to
enable another (NVIDIA's, Intel's and the RTX 30 package's rows).
Then come the rows other mods register as General.

### method `ReDefinition.Window.SettingsWindow.AddHint(List<DialogGUIBase>,DialogGUIBase,string)`

[line 606](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L606)

Adds the hint row, searchable by those words, where there is one.

### method `ReDefinition.Window.SettingsWindow.DetailRows(List<DialogGUIBase>)`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L614)

Detail: KSP's render quality, textures, lights and antialiasing, then
shadows and reflections, planets and effects -- each a group that
opens and folds, with the Advanced buttons of the mods it holds.

### field `ReDefinition.Window.SettingsWindow.StringBuilderText.text`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L657)

The text joined so far.

### constructor `ReDefinition.Window.SettingsWindow.StringBuilderText.StringBuilderText(string)`

[line 660](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L660)

Starts with that text.

### method `ReDefinition.Window.SettingsWindow.StringBuilderText.Add(string)`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L666)

Adds a text after a space; nothing for an empty one.

### property `ReDefinition.Window.SettingsWindow.StringBuilderText.Text`

[line 672](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L672)

Everything joined so far, as one string.

### method `ReDefinition.Window.SettingsWindow.SectionHeading(string)`

[line 679](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L679)

A group's heading within a tab, as KSP's own screen heads its groups.

### method `ReDefinition.Window.SettingsWindow.StatusLine(Func<string>)`

[line 687](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L687)

A grey line under a technique row that shows only while there is something to say: a download's
progress or outcome.

### field `ReDefinition.Window.SettingsWindow.intelStatus`

[line 695](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L695)

Intel's download status as the window shows it, made anew only when it changes: the label asks every frame.

### field `ReDefinition.Window.SettingsWindow.intelStatusText`

[line 696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L696)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.IntelStatus`

[line 699](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L699)

Intel's download status, grey; empty while there is none.

### method `ReDefinition.Window.SettingsWindow.JoinStatus(string[])`

[line 711](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L711)

The parts that say something, one to a line.

### field `ReDefinition.Window.SettingsWindow.nvidiaStatus`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L725)

The download's progress or outcome, grey, made anew only when it changes:
the label asks every frame.

### field `ReDefinition.Window.SettingsWindow.nvidiaStatusText`

[line 726](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L726)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.NvidiaStatus`

[line 729](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L729)

NVIDIA's download status, grey; empty while there is none.

### method `ReDefinition.Window.SettingsWindow.OwnWindowRow(SettingCategory)`

[line 745](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L745)

The mods with rows here that have a settings window of their own, for
what this window leaves out -- TUFX's profile editor, Scatterer's
planet settings. Theirs opens through their own toolbar button beside
this one: a change made there shows in these rows (SyncFromMods), one
made here shows there once applied.

### method `ReDefinition.Window.SettingsWindow.OpenOwnWindow(IBundledMod)`

[line 769](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L769)

Opens the mod's own window through its toolbar button; a screen message where it has none in this scene.

### method `ReDefinition.Window.SettingsWindow.SyncFromMods`

[line 788](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L788)

A change made meanwhile outside this window -- in a mod's own window
opened through Advanced, in KSP's settings -- shows in the rows, as the
model takes it (SettingsEdit.Sync). Asked a few times a second while
the window is open (ModWindowsAddon).

### field `ReDefinition.Window.SettingsWindow.ownLiveSnapshot`

[line 824](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L824)

ReDefinition's own settings changed meanwhile outside this window -- in
the diagnostics window, by a hotkey: each row the player has not changed
here takes the value now; one changed here keeps the change, which
Accept sets. Not while a reset waits, which has set every one of them.

### method `ReDefinition.Window.SettingsWindow.SyncOwn`

[line 827](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L827)

Takes the live settings where they changed since the last look, the rows changed here kept as they are.

### method `ReDefinition.Window.SettingsWindow.FollowModSoon(string)`

[line 857](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L857)

Every setting of that mod at the next sync: KSP's, as its own settings
screen applies -- no window this sees open.

### method `ReDefinition.Window.SettingsWindow.OfferChoice(ChoiceRow,string)`

[line 866](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L866)

Under its own label where the setting's list has one: a row a
requirement limits leaves some of them out. Among numbers that only rise
or only fall it takes its place -- a frame limit of 144 between 140 and
180 -- and in front of anything else.

### method `ReDefinition.Window.SettingsWindow.ShowDiagnostics`

[line 884](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L884)

Opens the diagnostics window, on the upscaler's page where it was closed.

## class `ReDefinition.Window.SettingsWindow.StringBuilderText`

[line 654](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs#L654)

Texts joined for the search.

