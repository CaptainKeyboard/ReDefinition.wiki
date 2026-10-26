# src/Settings/BundledStore.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs)

### class `ReDefinition.Settings.BundledStore`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L38)

The other mods' settings as the player chose them in ReDefinition's window, and the
switch that bundles them here: the hand-over of the store
(docs/development/settings-store.md) -- what reaches the mods, and when.
What is kept is the ledger's (BundledLedger), bundled.cfg BundledFile's, and
what this needs of the game its host's (IStoreHost; the game's own in
BundledSettings).

A value set here is saved as if it had been set in the mod's own window,
through the mod's own save routine, so that the mod's window shows what
ReDefinition's shows. How it lasts depends on the mod (IBundledMod.Saving):
\* InModFiles -- KSP, Scatterer, EVE, Parallax, Firefly: the mod keeps it.
Kept here as well until the mod has saved it, or while the mod cannot
take it yet, and handed over at the next chance.
\* PerSave -- TUFX, Distant Object: the mod keeps it per save. A choice
here is for the game, not one save, so it is kept here and goes into
every save as that save loads; a change made in the mod's own window
to a choice kept here becomes that choice (TakeFromMod).
\* AtEveryStart -- Deferred, Waterfall: no save routine of their own;
kept here, and set at every start and scene change.

Before the first change of a setting through this window, the value its
mod had is kept, for good -- for a per-save setting, per save
(BundledSetting.Context). Restore, or a profile that no longer sets it
(Release), marks each kept value to be put back once, with the bundling
on or off: a value kept for the game as a whole at once, a per-save value
in its save the next time that save is loaded. Once it is in its mod, and
saved where the mod saves, it is done and no longer kept; a new choice
before then unmarks it. A per-save value put back is a change to its save
like one made in the mod's own window: TUFX keeps it in the game, which
KSP writes when it saves, so a quicksave made before brings back what it
holds; Distant Object writes the save's own file at once.

### field `ReDefinition.Settings.BundledStore.host`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L42)

The game as the store needs it; what is kept; the state (switch, buttons, notice, profile); whether
bundled.cfg has been read; how many scenes have loaded, by which a value put back is tried once a scene.

### field `ReDefinition.Settings.BundledStore.ledger`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.state`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.loaded`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.sceneLoads`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledStore.waiting`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L50)

Mods a value could not reach because they could not take it then --
Trajectories before its first flight: asked again on the add-on's tick in
every scene until they can.

### constructor `ReDefinition.Settings.BundledStore.BundledStore(IStoreHost)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L53)

A store reading and writing through the host; nothing is read before the first ask.

### property `ReDefinition.Settings.BundledStore.Ledger`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L59)

What is kept, bundled.cfg read first.

### method `ReDefinition.Settings.BundledStore.NoteSceneLoaded`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L70)

A scene has loaded: what was tried in the scene before is tried again
in this one.

### property `ReDefinition.Settings.BundledStore.ProfileName`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L81)

The graphics profile last chosen, by name; empty when none was
(ProfileApplier), and again once the settings are restored. It stays
with the bundling switched off: the upscaler's part of it does not
depend on the other mods. Whether the values still match it is the
window's to tell -- a value changed after it makes it Custom. Saved by
the caller's SaveNow, in one write with the values it came with.

### method `ReDefinition.Settings.BundledStore.NoteProfileApplied`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L98)

The mods the chosen profile has been applied to, with the build they
had. Called wherever a profile becomes the applied one.

### method `ReDefinition.Settings.BundledStore.ModsWithoutTheProfile`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L111)

The mods that have not had the chosen profile: installed since, or
built differently now -- Volumetric Clouds brings another build of EVE
and of Scatterer, and its TUFX profile, all of which a chosen profile
has values for. Empty with no profile chosen or the bundling off.

### property `ReDefinition.Settings.BundledStore.Enabled`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L126)

Whether the bundling is on (BundledSettings.Enabled).

### method `ReDefinition.Settings.BundledStore.HidesButton(string)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L138)

Whether a mod's toolbar button is hidden: with the bundling on, and
unless the player kept that one button. What a mod's button is, and
whether there is one to hide, is the window's question (ToolbarTakeover).

### method `ReDefinition.Settings.BundledStore.SetHidesButton(string,bool)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L145)

A mod's toolbar button hidden with the bundling on, or kept by the player; written at once.

### property `ReDefinition.Settings.BundledStore.AnyAsked`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L155)

Whether the main-menu notice has had an answer before.

### property `ReDefinition.Settings.BundledStore.CanRestore`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L165)

Whether Restore has anything to do (BundledLedger.CanRestore).

### method `ReDefinition.Settings.BundledStore.Current(BundledSetting)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L178)

The value the window starts from: the one kept here where there is one --
a value waiting to be handed over or saved, or one set at every start or
load -- otherwise the mod's own, which for a mod that saves is the value
saved.

### method `ReDefinition.Settings.BundledStore.BeforeReDefinition(BundledSetting)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L190)

What a setting had before ReDefinition first changed it -- in the save
loaded now, for a per-save setting. Where there is no such value, what
the mod itself holds, the value kept here left out: in the main menu that is a
per-save mod's own answer, not the choice kept here for every save.

### method `ReDefinition.Settings.BundledStore.Holds(BundledSetting,string)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L203)

Whether the mod holding `value` is all a choice of it needs: a
per-save value is a choice for every save only when kept here, so a
profile sets it even where the save loaded now holds it already.

### method `ReDefinition.Settings.BundledStore.Set(BundledSetting,string,bool)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L214)

The player's change, from the window or a profile. The mods that save
are saved once after all of a batch's changes, by the caller's SaveNow
-- as is bundled.cfg, so `save` is asked for.

### method `ReDefinition.Settings.BundledStore.KeepBefore(IEnumerable<KeyValuePair<BundledSetting,string>>)`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L240)

After something outside the store changed settings it is about to set
-- KSP's own reset ahead of the window's steps, before KSP saves: the
value each had before, given here, becomes its value from before
ReDefinition where its mod holds another now and none is kept yet.
Written to bundled.cfg at once, as WriteToMod writes a backup before the
mod can save the new value. False where that write failed.

### method `ReDefinition.Settings.BundledStore.Release(BundledSetting)`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L264)

A setting a newly chosen profile leaves alone while it still holds the
profile applied before (ProfileApplier.WithReleased): no value is kept
for it any more, and every value from before ReDefinition kept
for it is put back, as by Restore. Saved by the caller's SaveNow.

### method `ReDefinition.Settings.BundledStore.ResetTo(BundledSetting,string)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L281)

The value \*Reset to defaults\* gives a setting
(docs/player/graphics-profiles.md): as Set for a mod that saves -- kept as the choice, per-save ones for
every save -- and for a mod without a save routine of its own only its
running value, with no value kept here, so its own config stands at
the next start. Backed up as any change is, so Restore can undo it.
Quiet: the caller logs the reset once. Saved by the caller's SaveNow.

### method `ReDefinition.Settings.BundledStore.Correct(BundledSetting,string)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L314)

A value a requirement puts right (Requirements.Enforce). Where a choice
for every save is kept, or the mod keeps the value for the game as a
whole, it is a new choice, as Set makes it. A per-save value with no
choice kept here is the loaded save's own: put right in that save only,
as a change in the mod's own window would be, and every other save
keeps its own. False where it cannot be written now. Saved by the
caller's SaveNow.

### method `ReDefinition.Settings.BundledStore.TakeFromMod(BundledSetting,string,bool)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L333)

A change made in the own window of a mod that keeps its values per save
(the hooks on TUFX and Distant Object), to a choice kept here: that
choice follows it, so both windows keep showing the same and the next
save that loads gets it. True where it did. bundled.cfg is written by
`save`, or by the caller's SaveIfDirty.

### method `ReDefinition.Settings.BundledStore.SaveIfDirty`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L357)

bundled.cfg written where the ledger changed since it was last written.

### method `ReDefinition.Settings.BundledStore.SaveNow`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L365)

bundled.cfg, and every mod with changes not yet saved, through its own
save routine.

### method `ReDefinition.Settings.BundledStore.SaveNow(IEnumerable<IBundledMod>)`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L372)

With the mods `also` names, which were written past the store -- the
settings window's direct rows: every mod saved once.

### method `ReDefinition.Settings.BundledStore.ReapplyStored(string,IBundledMod,bool)`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L389)

After the mods' own applies -- at every scene change, on the main
menu's tick, at camera changes, and after a mod read its own file: what
is to be put back, then what is kept here, to the mods where it is not
there yet. `only` limits both, and the saving, to one mod -- for a mod
that has just read its own file, where saving the others from inside it
would run them at a moment their own timing was never meant for. What
failed -- a save, a refused value -- is tried again only at a scene
change (`sceneChange`).

### method `ReDefinition.Settings.BundledStore.ReapplyWaiting(string)`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L430)

The mods a value could not reach before, each asked again on its own --
outside the main menu the add-on's tick hands over to these only.

### method `ReDefinition.Settings.BundledStore.RestoreBackup`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L445)

Every setting back to what its mod had before ReDefinition first
changed it, saved as the change was: at once where it can be, and where
not -- a save not loaded now, a mod that cannot take it yet or is not
installed -- at the next chance. No value stays kept here: a value still
waiting for its mod, or one no different from a save's own, would be
handed over later. With the bundling on or off.

### method `ReDefinition.Settings.BundledStore.SetEnabled(bool)`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L476)

Off: each mod's own window decides again, and what is kept here only
-- values set at every start, choices for every save, values still
waiting -- is dropped. What the mods saved stays theirs; RestoreBackup
is the way back to before. The profile stays chosen. On: the mods
installed now count as having had it, so that the next start does not
put its values over what they hold.

### method `ReDefinition.Settings.BundledStore.NotYetAsked`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L498)

Installed mods the main-menu notice has not asked about.

### method `ReDefinition.Settings.BundledStore.MarkAsked(IEnumerable<IBundledMod>)`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L508)

The mods as asked about by the main-menu notice, written at once.

### method `ReDefinition.Settings.BundledStore.SafeRead(BundledSetting)`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L517)

The mod's value now; null, with a warning, where reading it threw.

### method `ReDefinition.Settings.BundledStore.When(ApplyWindow)`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L532)

When a change takes effect, as a log line says it.

### method `ReDefinition.Settings.BundledStore.Kept(BundledSetting)`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L545)

Where a value set here is kept, as the window says it -- per setting:
TUFX's main-menu profile is its configuration's, one for the game.

### method `ReDefinition.Settings.BundledStore.PerSave(BundledSetting)`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L554)

A value the mod keeps per save: every setting of a per-save mod but one
it keeps for the game as a whole, TUFX's main-menu profile.

### method `ReDefinition.Settings.BundledStore.ContinueRestore(string,IBundledMod,bool)`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L565)

What is marked to be put back, where its setting's save is loaded now
and its mod can take it; done once the mod holds it and has saved it. A
per-save value its save already holds is saved once more; a whole-game
value already in its mod is written and saved again only at a restore
or scene change (`force`), since the mod's file may still hold ReDefinition's value.
Each is tried once per scene load (TriedAt).

### method `ReDefinition.Settings.BundledStore.Settle(IBundledMod,Action)`

[line 621](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L621)

Done once the mod has saved -- at once for a mod set at every start.

### method `ReDefinition.Settings.BundledStore.Due(BundledSetting)`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L634)

The mod saves at the end of the batch; a value of a mod that keeps it
in its files leaves the ledger only once that save has worked.

### method `ReDefinition.Settings.BundledStore.SaveMods(IBundledMod)`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L653)

Every mod with values not yet saved -- `only` alone where given -- saved through its own routine, and
what waited for that save done; a save that throws is tried again at the next scene change.

### method `ReDefinition.Settings.BundledStore.Context(BundledSetting)`

[line 681](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L681)

The save a per-save setting keeps this value for now; "" for a value
kept for the game as a whole; null where that cannot be told.

### method `ReDefinition.Settings.BundledStore.SafeApplicable(BundledSetting)`

[line 697](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L697)

Whether the setting can be written now (BundledSetting.Applicable); false where asking threw.

### method `ReDefinition.Settings.BundledStore.Offers(BundledSetting,string)`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L716)

Whether the row offers the value. A choice kept here that the mod no
longer has -- a TUFX profile from a pack since removed -- waits rather
than going into the mod; a value from before ReDefinition goes back as
it was. As a profile's value is judged.

### method `ReDefinition.Settings.BundledStore.WriteToMod(BundledSetting,string,bool)`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L725)

False when the mod cannot take it now, or its objects are not there.
`remember`, for a choice: keep the value it had, the first time ever --
per save for a per-save setting. Without it the write puts back a value
from before, which goes back as it was, offered or not.

### method `ReDefinition.Settings.BundledStore.Load`

[line 771](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L771)

bundled.cfg, read once, at the first ask.

### method `ReDefinition.Settings.BundledStore.Save`

[line 779](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledStore.cs#L779)

Clean only once written: a failed write stays due for the next save.

