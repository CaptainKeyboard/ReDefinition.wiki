# src/Settings/SettingsEdit.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs)

### class `ReDefinition.Settings.SettingsEdit`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L14)

What the settings window edits (docs/development/architecture.md): the
bundled settings' rows as the player, a profile or the reset left them,
where each value came from, the Profiles tab's status line, and Apply as a
series of steps -- free of the game's UI, so that the decisions are tested
without the game. SettingsWindow draws the rows and carries the steps out.

The rows are copies, as in KSP's own settings dialog: nothing reaches a mod
before Apply, and Cancel leaves everything as it was.

### enum `ReDefinition.Settings.SettingsEdit.Origin`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L28)

What filled a row, where that was not the player, and with which value.
Apply acts on a row so filled only while it still holds that value; one
changed since is the player's:
\* Profile -- a profile's own value: set even where the save loaded now
shows it already, so that a per-save value becomes the choice for
every save;
\* Released -- what the applied profile set and the chosen one leaves
alone: handed back to its mod. A hand edit ends it for good,
whatever value the row comes back to;
\* Reset -- the default \*Reset to defaults\* filled in.
One map for the chosen profile's rows and one for the reset's, which a
profile chosen after it does not overwrite.

### enum member `ReDefinition.Settings.SettingsEdit.Origin.Profile`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L31)

A profile's own value, as described above.

### enum member `ReDefinition.Settings.SettingsEdit.Origin.Released`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L33)

What the chosen profile hands back to its mod.

### enum member `ReDefinition.Settings.SettingsEdit.Origin.Reset`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L35)

The default the reset filled in.

### enum `ReDefinition.Settings.SettingsEdit.StepKind`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L39)

What Apply does with a row.

### enum member `ReDefinition.Settings.SettingsEdit.StepKind.Set`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L42)

The row's value becomes the choice (BundledSettings.Set).

### enum member `ReDefinition.Settings.SettingsEdit.StepKind.Release`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L44)

Back to its mod, with what it had before ReDefinition.

### enum member `ReDefinition.Settings.SettingsEdit.StepKind.Reset`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L46)

The default the reset filled in (BundledSettings.ResetTo).

### struct `ReDefinition.Settings.SettingsEdit.Step`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L50)

One step of Apply: the setting, what is done with it, and the row's value.

### field `ReDefinition.Settings.SettingsEdit.Step.Setting`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L53)

The setting, what Apply does with it, and the value the row holds.

### field `ReDefinition.Settings.SettingsEdit.Step.Kind`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingsEdit.Step.Value`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L55)

(with the comment of the run above)

### struct `ReDefinition.Settings.SettingsEdit.Filled`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L59)

What filled a row, and with which value.

### field `ReDefinition.Settings.SettingsEdit.Filled.From`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L62)

What filled the row, and the value it filled in.

### field `ReDefinition.Settings.SettingsEdit.Filled.Value`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingsEdit.pending`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L67)

What each row holds now, by setting key: as read, or as the player, a profile or the reset changed it.

### field `ReDefinition.Settings.SettingsEdit.opened`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L70)

What each row held as it was read -- as the window opened, after Apply,
or as a sync found the mod's value changed.

### field `ReDefinition.Settings.SettingsEdit.filled`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingsEdit.resetValues`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L78)

The defaults \*Reset to defaults\* filled in, the settings the window does
not show among them: Apply sets each row still holding its default
through BundledSettings.ResetTo, even where the mod shows it already,
since a value ReDefinition keeps may still stand over it
(docs/player/graphics-profiles.md). Empty where no reset is chosen.

### field `ReDefinition.Settings.SettingsEdit.profileValues`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L83)

Per profile, what choosing it fills in, and the settings it hands back to
their mods -- ones the applied profile set and it leaves alone: released
at Apply, not set.

### field `ReDefinition.Settings.SettingsEdit.profileReleased`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingsEdit.unreached`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L90)

The chosen profile's values for rows it could not fill while the
bundling was off: filled once it is switched on (SetBundled).

### field `ReDefinition.Settings.SettingsEdit.rowsPendingVersion`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L94)

RowsPending, worked out again only when the rows have changed: the
Advanced and Restore buttons ask for it every frame.

### field `ReDefinition.Settings.SettingsEdit.rowsPending`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingsEdit.Offered`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L99)

A value put into a row: a choice row that does not list it takes it in
front.

### property `ReDefinition.Settings.SettingsEdit.Bundled`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L103)

The bundling switch as the window shows it (SetBundled), and the
profile the rows were last filled from; empty for none.

### field `ReDefinition.Settings.SettingsEdit.Profile`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L105)

The profile the rows were last filled from; empty for none.

### field `ReDefinition.Settings.SettingsEdit.ProfilesStale`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L110)

The profiles' lists were worked out before a mod's value changed: read
again once the values have settled, not in every tick a slider in a
mod's window moves, and before one is chosen.

### property `ReDefinition.Settings.SettingsEdit.Version`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L113)

Counts the changes to the rows, for what is asked every frame.

### property `ReDefinition.Settings.SettingsEdit.Resetting`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L116)

Whether Reset to defaults is chosen and waits for Apply.

### field `ReDefinition.Settings.SettingsEdit.buttons`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L124)

The toolbar buttons the window holds, by mod id: true where the button
is hidden. Filled by OpenButtons after Open, for the mods whose button
ReDefinition can hide at all.

### field `ReDefinition.Settings.SettingsEdit.buttonsOpened`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L125)

(with the comment of the run above)

### method `ReDefinition.Settings.SettingsEdit.OpenButtons(IEnumerable<KeyValuePair<string,bool>>)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L128)

The toolbar buttons as the window opens, with whether each is hidden; nothing changed yet.

### method `ReDefinition.Settings.SettingsEdit.ButtonHidden(string)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L141)

False for a mod the window does not hold: one without a button to hide.

### method `ReDefinition.Settings.SettingsEdit.SetButtonHidden(string,bool)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L148)

A button hidden or shown in the window, for a mod the window holds; set at Apply.

### property `ReDefinition.Settings.SettingsEdit.Buttons`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L157)

Every button the window holds, with whether it is to be hidden.

### method `ReDefinition.Settings.SettingsEdit.ButtonsPending`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L163)

Whether a button is hidden or shown otherwise than as the window opened.

### method `ReDefinition.Settings.SettingsEdit.Open(bool,string,IEnumerable<KeyValuePair<string,string>>)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L176)

The rows as the window opens, or after Apply or Restore: each setting's
value now -- null where it cannot be read, which leaves the row without
a value -- with nothing filled and no reset chosen.

### method `ReDefinition.Settings.SettingsEdit.TryGetPending(string,string)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L198)

The row's value now; false for a row without one.

### method `ReDefinition.Settings.SettingsEdit.HasPending(string)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L204)

Whether the row has a value.

### method `ReDefinition.Settings.SettingsEdit.Change(string,string)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L210)

A row changed -- by hand, by a profile or by the reset.

### method `ReDefinition.Settings.SettingsEdit.FilledBy(string,string,Origin)`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L230)

What filled the row, where it still holds that value: the chosen
profile first, then the reset.

### method `ReDefinition.Settings.SettingsEdit.SetProfiles(Dictionary<string,Dictionary<BundledSetting,string>>,Dictionary<string,HashSet<BundledSetting>>)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L248)

The profiles' values and hand-backs, as ProfileApplier works them out
against the profile applied now and the values the mods hold now.

### method `ReDefinition.Settings.SettingsEdit.ChooseDefaults(IDictionary<BundledSetting,string>,Func<BundledSetting,bool>)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L261)

Every setting's default, as choosing a profile fills its rows -- the
settings the window does not show included -- and the bundling on,
which the reset of the other mods' settings needs. A setting `direct`
names is set straight into its mod and cannot wait for it: filled only
where its row has a value now. Nothing is set until Apply, and no
profile is chosen.

### method `ReDefinition.Settings.SettingsEdit.ChooseProfile(string,Func<BundledSetting,bool>)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L283)

Fills the rows of every tab with the profile's values; nothing is set
until Apply. False where the profile is not known. `reaches`: whether
a row can take its value now -- null for every row; the window's
leaves out the rows that go through the bundling while it is off,
which take theirs once it is switched on (SetBundled). After the reset
nothing is handed back: a row the profile leaves keeps the reset's
default.

### method `ReDefinition.Settings.SettingsEdit.SetBundled(bool)`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L318)

The bundling switch. Switched on, the rows the chosen profile could not
fill while it was off take its values.

### method `ReDefinition.Settings.SettingsEdit.Fill(string,Dictionary<BundledSetting,string>)`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L331)

The profile's values into their rows, each marked as the profile's or
as one it hands back.

### method `ReDefinition.Settings.SettingsEdit.OwnValues(string,Dictionary<BundledSetting,string>)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L345)

A profile's values as choosing it fills them in: without its hand-backs
while a reset is chosen.

### method `ReDefinition.Settings.SettingsEdit.Sync(string,string)`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L362)

A change made meanwhile outside the window -- in a mod's own window, in
KSP's settings: a row not changed here takes the mod's value; one changed
here keeps the change, which Apply sets. A row a chosen profile hands
back, or a profile or the reset filled and that still holds its value --
as Apply asks it -- is theirs, even where it holds what the mod had:
Apply still sets or releases it. True where the mod's value is new to the
window.

### method `ReDefinition.Settings.SettingsEdit.Reread(string,string)`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L385)

The mod's value changed under the window as Apply runs -- KSP's own
reset ahead of the rows: what each row holds stays, and is compared
with the value the mod holds now.

### method `ReDefinition.Settings.SettingsEdit.Changed(string)`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L394)

Whether one row holds something other than what it was read with --
changed by hand, by a profile or by the reset.

### method `ReDefinition.Settings.SettingsEdit.RowsPending`

[line 404](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L404)

Whether a row holds something other than what it was read with.

### method `ReDefinition.Settings.SettingsEdit.Unapplied(bool,bool,string)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L421)

Whether anything in the window still waits for Apply.

### method `ReDefinition.Settings.SettingsEdit.Status(string,bool,bool,string,Func<Dictionary<BundledSetting,string>,int>)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L433)

The Profiles tab's line: what the rows hold against the profile they
were filled from -- `chosenTitle` that profile's title, null where it is
not installed -- and whether any of it still waits for Apply. Asked of
the rows, not of the profile's name: High applied, rows changed, High
chosen again -- the name is the applied one, the rows are not.
`differences` counts the values that no longer match it.

### method `ReDefinition.Settings.SettingsEdit.Steps(IEnumerable<BundledSetting>,Func<BundledSetting,string,bool>)`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L469)

Apply, row by row in the order given, worked out as the steps are taken:
a row the reset filled is reset, one a profile hands back is released,
and one the player, a profile or a sync changed is set. Handed back even
where the row shows no change: in the main menu a per-save mod's row
shows its own answer, and the saves still hold the choice kept here. A profile's value
the mod holds already is set where the mod holding it is not all a
choice needs (`holds`), and always with a reset: KSP's own reset
(KspReset) runs before these steps and puts KSP's defaults over what
the row was read with.

### method `ReDefinition.Settings.SettingsEdit.Offer(string,string)`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingsEdit.cs#L494)

Tells the window a value went into a row, so a choice row lists it (Offered).

