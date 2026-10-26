# tests/ReDefinition.Tests/BundledStoreTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs)

## class `ReDefinition.Tests.BundledStoreTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L10)

What reaches the mods, and when (BundledStore): each test one decision the
store makes, with mods and a game that are stand-ins.

### field `ReDefinition.Tests.BundledStoreTests.host`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L14)

The stand-in game and the store under test.

### field `ReDefinition.Tests.BundledStoreTests.store`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L15)

(with the comment of the run above)

### method `ReDefinition.Tests.BundledStoreTests.NewStore`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L18)

A fresh host and store for each test.

### method `ReDefinition.Tests.BundledStoreTests.Mod(string,SettingsSaving)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L26)

A fake mod of that id, saving as given, installed in the host.

### method `ReDefinition.Tests.BundledStoreTests.PerSave(FakeMod,string,string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L34)

A setting of the mod whose value is kept per save, the host's save telling which.

### method `ReDefinition.Tests.BundledStoreTests.AValueForAModThatSavesIsKeptUntilTheModHasSavedIt`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L43)

A value for a mod that saves it in its own files is kept until the mod has saved it, the value from
before staying for Restore.

### method `ReDefinition.Tests.BundledStoreTests.OurFileIsWrittenOnlyWhenWhatIsKeptChanged`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L63)

bundled.cfg is written with the value from before ahead of the mod getting the new one, otherwise only by a save
while something kept changed.

### method `ReDefinition.Tests.BundledStoreTests.AModThatReadsItsValueAtEveryStartGetsItWithoutOurFileWritten`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L85)

Its own files never hold the value set here, so there is nothing a backup on
disk would have to put back: set and reset reach it while bundled.cfg cannot
be written.

### method `ReDefinition.Tests.BundledStoreTests.NoModGetsAValueWhoseValueFromBeforeIsNotOnDisk`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L105)

No mod gets a value until its value from before is on disk; once the file can be written the kept
choice reaches it.

### method `ReDefinition.Tests.BundledStoreTests.AChoiceTakenFromAModsOwnWindowIsWrittenAtTheNextTick`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L128)

A choice taken from a mod's own window is written not from inside the mod's hook but at the next tick,
once.

### method `ReDefinition.Tests.BundledStoreTests.AValueForAModThatCannotTakeItYetReachesItOnTheTickOnceItCan`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L147)

A value for a mod that cannot take it yet stays kept and reaches it on the tick once it can, saved then.

### method `ReDefinition.Tests.BundledStoreTests.AValueSetAtEveryStartStaysKept`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L173)

A value for a mod that reads it at every start stays kept, without asking the mod to save.

### method `ReDefinition.Tests.BundledStoreTests.TheValueFromBeforeIsKeptPerSave`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L189)

The value from before is kept per save: a choice for every save goes into each save that loads, with
that save's own value kept for it.

### method `ReDefinition.Tests.BundledStoreTests.APerSaveValueIsAChoiceForEverySaveOnlyWhenKeptHere`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L211)

A per-save value counts as held only where a choice for every save is kept here; a value for the game as
a whole is held by the mod holding it.

### method `ReDefinition.Tests.BundledStoreTests.TheResetOfAModWithoutFilesWritesOnlyWhereTheModDiffers`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L228)

The reset of a mod without files of its own writes only where the mod differs from the default, and
keeps nothing, so its own config stands at the next start.

### method `ReDefinition.Tests.BundledStoreTests.TheResetOfAModThatSavesIsWrittenEvenWhereItShowsTheDefault`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L247)

The reset of a mod that saves its values is written even where the mod shows the default already, and
kept until it is saved.

### method `ReDefinition.Tests.BundledStoreTests.RestorePutsBackWhatTheModHadBefore`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L263)

Restore puts back what the mod had before ReDefinition and saves it, leaving nothing to restore and no
profile chosen.

### method `ReDefinition.Tests.BundledStoreTests.APerSaveValueIsPutBackInItsOwnSaveOnly`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L278)

A per-save value is put back in the save it came from only, once that save loads again.

### method `ReDefinition.Tests.BundledStoreTests.ARowAProfileReleasesGoesBackToWhatItHadBefore`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L299)

A row a profile releases goes back to what the mod had before and is no longer kept.

### method `ReDefinition.Tests.BundledStoreTests.ACorrectionOfAPerSaveValueStaysInTheLoadedSave`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L314)

A correction of a per-save value stays in the loaded save unless a choice for every save is kept, which
then becomes the corrected value.

### method `ReDefinition.Tests.BundledStoreTests.AValueTheModsForbidInTheirOwnWindowDoesNotBecomeTheChoice`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L334)

A value from a mod's own window that the other mods forbid is not taken: the kept choice goes back into
the save and the reasons are told; an allowed one becomes the choice.

### method `ReDefinition.Tests.BundledStoreTests.WhatTheModsRequireCountsOverEveryValueSet`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L356)

What the installed mods require of a setting counts over the value set: with a requirement that adjusts every
value to 1, setting 3 leaves the mod at 1.

### method `ReDefinition.Tests.BundledStoreTests.AChoiceTheModDoesNotOfferWaitsUntilItDoes`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L369)

A choice the mod does not offer now stays kept and reaches it once the mod offers it again.

### method `ReDefinition.Tests.BundledStoreTests.AValueWhoseSaveFailedIsSavedAgainAtTheNextSceneChange`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L388)

A value whose mod failed to save it stays kept, with a warning, and is saved again at the next scene
change.

### method `ReDefinition.Tests.BundledStoreTests.SwitchingTheBundlingOffDropsWhatOnlyReDefinitionKept`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L408)

Switching the bundling off drops the values only ReDefinition kept and sets nothing more; the profile
stays chosen, its upscaler part needing no bundling.

### method `ReDefinition.Tests.BundledStoreTests.SwitchingTheBundlingOnAgainCatchesNothingUp`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L426)

Switched on again, the mods installed now count as having had the
profile: the next start does not put its values over what they hold.

### method `ReDefinition.Tests.BundledStoreTests.AValueChangedFromOutsideAheadOfTheStepsKeepsItsValueFromBefore`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L441)

KSP's own reset runs before the window's steps: what KSP held before it
stays the value from before ReDefinition, which Restore puts back --
also for a setting the steps give back the value it had.

### method `ReDefinition.Tests.BundledStoreTests.AValueFromBeforeKeptAlreadyIsNotReplacedAheadOfTheSteps`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L475)

A value from before already kept is not replaced by what KSP holds ahead of the window's steps.

### method `ReDefinition.Tests.BundledStoreTests.AValueFromBeforeThatCannotBeWrittenIsSaid`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L488)

Where the value from before cannot be written to disk, KeepBefore says so.

### method `ReDefinition.Tests.BundledStoreTests.AValueThatCouldNotBePutBackIsTriedAgainInTheNextSceneNotOnEveryTick`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L500)

A value that could not be put back is tried again in the next scene, not on every tick of this one.

### method `ReDefinition.Tests.BundledStoreTests.AModInstalledOrBuiltDifferentlySinceTheProfileIsNamed`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L521)

A mod installed since the profile was applied, or now of another build, is named as lacking the
profile, until the profile is applied again.

### method `ReDefinition.Tests.BundledStoreTests.WithNoProfileOrWithTheBundlingOffNoModIsNamed`

[line 541](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledStoreTests.cs#L541)

Without a profile chosen, or with the bundling off, no mod is named as lacking the profile.

