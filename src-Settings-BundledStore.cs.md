# src/Settings/BundledStore.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs)

## class `ReDefinition.Settings.BundledStore`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L23)

The other mods' settings as the player chose them in ReDefinition's window, and the
switch that bundles them here: the hand-over of the store
(docs/development/flow-setting.md) -- what reaches the mods, and when.
What is kept is the ledger's (BundledLedger), bundled.cfg BundledFile's, and
what this needs of the game its host's (IStoreHost; the game's own in
BundledSettings).

A value set here is saved as if it had been set in the mod's own window,
through the mod's own save routine, so that the mod's window shows what
ReDefinition's shows. How it lasts depends on the mod (SettingsSaving).

Before the first change of a setting through this window, the value its
mod had is kept, for good: for a per-save setting, per save
(BundledSetting.Context).
RestoreBackup, or a profile that no longer sets the setting (Release), marks each kept value
to be put back once, with the bundling on or off (ContinueRestore).

### field `ReDefinition.Settings.BundledStore.host`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L27)

The game as the store needs it; what is kept; the state (switch, buttons, notice, profile); whether
bundled.cfg has been read; how many scenes have loaded, by which a value put back is tried once a scene.

### field `ReDefinition.Settings.BundledStore.ledger`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.state`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.loaded`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.sceneLoads`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.waiting`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L35)

Mods a value could not reach because they could not take it then --
Trajectories before its first flight: asked again on the add-on's tick in
every scene until they can.

### constructor `ReDefinition.Settings.BundledStore.BundledStore(IStoreHost)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L38)

A store reading and writing through the host; nothing is read before the first ask.

### property `ReDefinition.Settings.BundledStore.Ledger`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L44)

What is kept, bundled.cfg read first.

### method `ReDefinition.Settings.BundledStore.NoteSceneLoaded`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L55)

A scene has loaded: what was tried in the scene before is tried again
in this one.

### property `ReDefinition.Settings.BundledStore.ProfileName`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L66)

The graphics profile last chosen, by name; empty when none was
(ProfileApplier), and again once the settings are restored. It stays
with the bundling switched off: the upscaler's part of it does not
depend on the other mods. Whether the values still match it is the
window's to tell -- a value changed after it makes it Custom. Saved by
the caller's SaveNow, in one write with the values it came with.

### method `ReDefinition.Settings.BundledStore.NoteProfileApplied`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L83)

The mods the chosen profile has been applied to, with the build they
had. Called wherever a profile becomes the applied one.

### method `ReDefinition.Settings.BundledStore.ModsWithoutTheProfile`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L96)

The mods that have not had the chosen profile: installed since, or
built differently now -- Volumetric Clouds brings another build of EVE
and of Scatterer, and its TUFX profile, all of which a chosen profile
has values for. Empty with no profile chosen or the bundling off.

### property `ReDefinition.Settings.BundledStore.Enabled`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L111)

Whether the bundling is on (BundledSettings.Enabled).

### method `ReDefinition.Settings.BundledStore.HidesButton(string)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L123)

Whether a mod's toolbar button is hidden: with the bundling on, and
unless the player kept that one button. What a mod's button is, and
whether there is one to hide, is the window's question (ToolbarTakeover).

### method `ReDefinition.Settings.BundledStore.SetHidesButton(string,bool)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L130)

A mod's toolbar button hidden with the bundling on, or kept by the player; written at once.

### property `ReDefinition.Settings.BundledStore.AnyAsked`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L140)

Whether the main-menu notice has had an answer before.

### property `ReDefinition.Settings.BundledStore.CanRestore`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L150)

Whether Restore has anything to do (BundledLedger.CanRestore).

### method `ReDefinition.Settings.BundledStore.Current(BundledSetting)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L163)

The value the window starts from.
That is the one kept here where there is one: a value waiting to be handed over or saved,
or one set at every start or load.
Otherwise it is the mod's own, which for a mod that saves is the value saved.

### method `ReDefinition.Settings.BundledStore.BeforeReDefinition(BundledSetting)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L175)

What a setting had before ReDefinition first changed it -- in the save
loaded now, for a per-save setting. Where there is no such value, what
the mod itself holds, the value kept here left out: in the main menu that is a
per-save mod's own answer, not the choice kept here for every save.

### method `ReDefinition.Settings.BundledStore.Holds(BundledSetting,string)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L188)

Whether the mod holding `value` is all a choice of it needs: a
per-save value is a choice for every save only when kept here, so a
profile sets it even where the save loaded now holds it already.

### method `ReDefinition.Settings.BundledStore.Set(BundledSetting,string,bool)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L200)

The player's change, from the window or a profile. The mods that save
are saved once after all of a batch's changes, by the caller's SaveNow
-- as is bundled.cfg, so `save` is asked for.
A new choice unmarks a value marked to be put back.

### method `ReDefinition.Settings.BundledStore.KeepBefore(IEnumerable<KeyValuePair<BundledSetting,string>>)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L226)

After something outside the store changed settings it is about to set.
An example is KSP's own reset ahead of the window's steps, before KSP saves.
The value each had before, given here, becomes its value from before
ReDefinition where its mod holds another now and none is kept yet.
Written to bundled.cfg at once, as WriteToMod writes a backup before the
mod can save the new value. False where that write failed.

### method `ReDefinition.Settings.BundledStore.Release(BundledSetting)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L252)

A setting a newly chosen profile leaves alone while it still holds the
profile applied before (ProfileApplier.WithReleased).
No value is kept for it any more, and every value from before ReDefinition kept
for it is put back, as by Restore. Saved by the caller's SaveNow.
A value kept for the game as a whole is put back at once, a per-save value
in its save the next time that save is loaded.

### method `ReDefinition.Settings.BundledStore.ResetTo(BundledSetting,string)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L270)

The value \*Reset to defaults\* gives a setting
(docs/player/graphics-profiles.md).
For a mod that saves it is as Set: kept as the choice, per-save ones for every save.
For a mod without a save routine of its own it is only its
running value, with no value kept here, so its own config stands at
the next start. Backed up as any change is, so Restore can undo it.
Quiet: the caller logs the reset once. Saved by the caller's SaveNow.

### method `ReDefinition.Settings.BundledStore.Correct(BundledSetting,string)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L303)

A value a requirement puts right (Requirements.Enforce). Where a choice
for every save is kept, or the mod keeps the value for the game as a
whole, it is a new choice, as Set makes it. A per-save value with no
choice kept here is the loaded save's own: put right in that save only,
as a change in the mod's own window would be, and every other save
keeps its own. False where it cannot be written now. Saved by the
caller's SaveNow.

### method `ReDefinition.Settings.BundledStore.TakeFromMod(BundledSetting,string,bool)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L322)

A change made in the own window of a mod that keeps its values per save
(the hooks on TUFX and Distant Object), to a choice kept here.
That choice follows it, so both windows keep showing the same and the next
save that loads gets it. True where it did. bundled.cfg is written by
`save`, or by the caller's SaveIfDirty.

### method `ReDefinition.Settings.BundledStore.SaveIfDirty`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L346)

bundled.cfg written where the ledger changed since it was last written.

### method `ReDefinition.Settings.BundledStore.SaveNow`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L354)

bundled.cfg, and every mod with changes not yet saved, through its own
save routine.

### method `ReDefinition.Settings.BundledStore.SaveNow(IEnumerable<IBundledMod>)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L361)

With the mods `also` names, which were written past the store -- the
settings window's direct rows: every mod saved once.

### method `ReDefinition.Settings.BundledStore.ReapplyStored(string,IBundledMod,bool)`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L379)

After the mods' own applies: at every scene change, on the main
menu's tick, at camera changes, and after a mod read its own file.
What is to be put back goes to the mods first, then what is kept here, where it is not
there yet.
`only` limits both, and the saving, to one mod. It serves a mod
that has just read its own file, where saving the others from inside it
would run them at a moment their own timing was never meant for.
What failed, a save or a refused value, is tried again only at a scene
change (`sceneChange`).

### method `ReDefinition.Settings.BundledStore.ReapplyWaiting(string)`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L420)

The mods a value could not reach before, each asked again on its own --
outside the main menu the add-on's tick hands over to these only.

### method `ReDefinition.Settings.BundledStore.RestoreBackup`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L437)

Every setting back to what its mod had before ReDefinition first
changed it, saved as the change was.
That happens at once where it can, and otherwise at the next chance: a save not loaded now,
a mod that cannot take it yet or is not installed.
No value stays kept here: a value still
waiting for its mod, or one no different from a save's own, would be
handed over later. With the bundling on or off.
A per-save value put back is a change to its save (SettingsSaving.PerSave).

### method `ReDefinition.Settings.BundledStore.SetEnabled(bool)`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L468)

Off: each mod's own window decides again, and what is kept here only
-- values set at every start, choices for every save, values still
waiting -- is dropped. What the mods saved stays theirs; RestoreBackup
is the way back to before. The profile stays chosen. On: the mods
installed now count as having had it, so that the next start does not
put its values over what they hold.

### method `ReDefinition.Settings.BundledStore.NotYetAsked`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L490)

Installed mods the main-menu notice has not asked about.

### method `ReDefinition.Settings.BundledStore.MarkAsked(IEnumerable<IBundledMod>)`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L500)

The mods as asked about by the main-menu notice, written at once.

### method `ReDefinition.Settings.BundledStore.SafeRead(BundledSetting)`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L509)

The mod's value now; null, with a warning, where reading it threw.

### method `ReDefinition.Settings.BundledStore.When(ApplyWindow)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L524)

When a change takes effect, as a log line says it.

### method `ReDefinition.Settings.BundledStore.Kept(BundledSetting)`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L537)

Where a value set here is kept, as the window says it -- per setting:
TUFX's main-menu profile is its configuration's, one for the game.

### method `ReDefinition.Settings.BundledStore.PerSave(BundledSetting)`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L546)

A value the mod keeps per save: every setting of a per-save mod but one
it keeps for the game as a whole, TUFX's main-menu profile.

### method `ReDefinition.Settings.BundledStore.ContinueRestore(string,IBundledMod,bool)`

[line 558](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L558)

What is marked to be put back, where its setting's save is loaded now
and its mod can take it.
It is done once the mod holds it and has saved it, and is then no longer kept.
A per-save value its save already holds is saved once more.
A whole-game value already in its mod is written and saved again only at a restore
or scene change (`force`), since the mod's file may still hold ReDefinition's value.
Each is tried once per scene load (TriedAt).

### method `ReDefinition.Settings.BundledStore.Settle(IBundledMod,Action)`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L614)

Done once the mod has saved -- at once for a mod set at every start.

### method `ReDefinition.Settings.BundledStore.Due(BundledSetting)`

[line 627](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L627)

The mod saves at the end of the batch; a value of a mod that keeps it
in its files leaves the ledger only once that save has worked.

### method `ReDefinition.Settings.BundledStore.SaveMods(IBundledMod)`

[line 646](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L646)

Every mod with values not yet saved -- `only` alone where given -- saved through its own routine, and
what waited for that save done; a save that throws is tried again at the next scene change.

### method `ReDefinition.Settings.BundledStore.Context(BundledSetting)`

[line 674](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L674)

The save a per-save setting keeps this value for now; "" for a value
kept for the game as a whole; null where that cannot be told.

### method `ReDefinition.Settings.BundledStore.SafeApplicable(BundledSetting)`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L690)

Whether the setting can be written now (BundledSetting.Applicable); false where asking threw.

### method `ReDefinition.Settings.BundledStore.Offers(BundledSetting,string)`

[line 709](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L709)

Whether the row offers the value. A choice kept here that the mod no
longer has -- a TUFX profile from a pack since removed -- waits rather
than going into the mod; a value from before ReDefinition goes back as
it was. As a profile's value is judged.

### method `ReDefinition.Settings.BundledStore.WriteToMod(BundledSetting,string,bool)`

[line 718](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L718)

False when the mod cannot take it now, or its objects are not there.
`remember`, for a choice: keep the value it had, the first time ever --
per save for a per-save setting. Without it the write puts back a value
from before, which goes back as it was, offered or not.

### method `ReDefinition.Settings.BundledStore.Load`

[line 764](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L764)

bundled.cfg, read once, at the first ask.

### method `ReDefinition.Settings.BundledStore.Save`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L772)

Clean only once written: a failed write stays due for the next save.

