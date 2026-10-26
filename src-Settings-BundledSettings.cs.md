# src/Settings/BundledSettings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs)

## class `ReDefinition.Settings.BundledSettings`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L13)

The bundled mods and their settings as the rest of ReDefinition reaches them
(docs/development/architecture.md): the mods, built from their registrations,
and the store (BundledStore) with the game as its host.
The game supplies bundled.cfg in GameData/ReDefinition/PluginData, KSP's loaded save, what installed mods
require, and ReDefinition's log.

### constant `ReDefinition.Settings.BundledSettings.FileName`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L16)

ReDefinition's file in its PluginData.

### field `ReDefinition.Settings.BundledSettings.store`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L19)

The store, with the game as its host.

### field `ReDefinition.Settings.BundledSettings.mods`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L22)

The mods once built (Mods), and their installed settings by key once asked for (Find).

### field `ReDefinition.Settings.BundledSettings.byKey`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSettings.built`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L27)

Whether the mods are there, all of them, without building them: what
only asks must not start the building.

### field `ReDefinition.Settings.BundledSettings.building`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSettings.none`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSettings.registrationProblems`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L30)

(with the comment of the run above)

### method `ReDefinition.Settings.BundledSettings.NoteSceneLoaded`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L34)

A scene has loaded: what was tried in the scene before is tried again
in this one.

### property `ReDefinition.Settings.BundledSettings.ProfileName`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L40)

The graphics profile last chosen, by name (BundledStore.ProfileName).

### property `ReDefinition.Settings.BundledSettings.ProfileChosen`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L48)

Whether a graphics profile is chosen: only then is ReDefinition active --
the upscaler, frame generation, what is taken from other mods for the upscaler.

### property `ReDefinition.Settings.BundledSettings.Path`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L54)

bundled.cfg's full path.

### property `ReDefinition.Settings.BundledSettings.Enabled`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L62)

Whether the other mods' settings are bundled here and their buttons
hidden. On until the player chooses otherwise -- in the main-menu
notice or under "Mods and toolbar" in the window.

### property `ReDefinition.Settings.BundledSettings.AnyAsked`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L68)

Whether the main-menu notice has had an answer before.

### property `ReDefinition.Settings.BundledSettings.CanRestore`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L74)

Whether Restore has anything to do (BundledLedger.CanRestore).

### property `ReDefinition.Settings.BundledSettings.Built`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L80)

Whether the mods have been built from their registrations.

### property `ReDefinition.Settings.BundledSettings.RegistrationProblems`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L87)

What was wrong in the registrations and in building the mods from them --
in the log as well.

### property `ReDefinition.Settings.BundledSettings.Mods`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L96)

The mods, built once from their registrations (docs/modders/registering-a-mod.md)
as the GameDatabase holds them with ModuleManager's patches, in its order.
Until then none, and nothing is kept of that (ModRegistry.Ready); asked
again while they are being built, none either.

### method `ReDefinition.Settings.BundledSettings.Report(IBundledMod)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L134)

Its hooks where it is bundled; what it leaves out logged whether or not
it is: where a missing member takes the whole mod with it, the name of
that member is what says why.

### method `ReDefinition.Settings.BundledSettings.InstallHooks(IBundledMod)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L144)

The mod's hooks on its own window and save; a failure is a warning, the mod stays bundled.

### method `ReDefinition.Settings.BundledSettings.Installed`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L159)

The mods that are installed, in the registrations' order.

### method `ReDefinition.Settings.BundledSettings.Find(string)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L168)

An installed mod's setting by its key.

### method `ReDefinition.Settings.BundledSettings.Current(BundledSetting)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L187)

The value the window starts from (BundledStore.Current).

### method `ReDefinition.Settings.BundledSettings.BeforeReDefinition(BundledSetting)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L193)

What a setting had before ReDefinition first changed it (BundledStore.BeforeReDefinition).

### method `ReDefinition.Settings.BundledSettings.Holds(BundledSetting,string)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L199)

Whether the mod holding the value is all a choice of it needs (BundledStore.Holds).

### method `ReDefinition.Settings.BundledSettings.Set(BundledSetting,string,bool)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L205)

The player's change, from the window or a profile (BundledStore.Set).

### method `ReDefinition.Settings.BundledSettings.Release(BundledSetting)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L211)

A setting the new profile leaves alone goes back to what it had (BundledStore.Release).

### method `ReDefinition.Settings.BundledSettings.ResetTo(BundledSetting,string)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L217)

The value Reset to defaults gives a setting (BundledStore.ResetTo).

### method `ReDefinition.Settings.BundledSettings.KeepBefore(IEnumerable<KeyValuePair<BundledSetting,string>>)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L223)

The values settings had before something outside the store changed them (BundledStore.KeepBefore).

### method `ReDefinition.Settings.BundledSettings.Correct(BundledSetting,string)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L229)

A value a requirement puts right (BundledStore.Correct).

### method `ReDefinition.Settings.BundledSettings.TakeFromMod(BundledSetting,string,bool)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L235)

A change made in a per-save mod's own window, followed here (BundledStore.TakeFromMod).

### method `ReDefinition.Settings.BundledSettings.SaveIfDirty`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L241)

bundled.cfg written where something changed since.

### method `ReDefinition.Settings.BundledSettings.SaveNow`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L247)

bundled.cfg and every mod with changes not yet saved (BundledStore.SaveNow).

### method `ReDefinition.Settings.BundledSettings.SaveNow(IEnumerable<IBundledMod>)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L253)

As SaveNow, with the mods the window wrote directly saved too.

### method `ReDefinition.Settings.BundledSettings.ReapplyStored(string,IBundledMod,bool)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L259)

What is kept here, to the mods where it is not there yet (BundledStore.ReapplyStored).

### method `ReDefinition.Settings.BundledSettings.ReapplyWaiting(string)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L265)

The mods a value could not reach before, asked again (BundledStore.ReapplyWaiting).

### method `ReDefinition.Settings.BundledSettings.RestoreBackup`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L271)

Every setting back to what it had before ReDefinition (BundledStore.RestoreBackup).

### method `ReDefinition.Settings.BundledSettings.SetEnabled(bool)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L277)

The bundling switched on or off (BundledStore.SetEnabled).

### method `ReDefinition.Settings.BundledSettings.NoteProfileApplied`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L283)

The mods the chosen profile was applied to noted, with their builds (BundledStore.NoteProfileApplied).

### method `ReDefinition.Settings.BundledSettings.ModsWithoutTheProfile`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L289)

The mods that have not had the chosen profile (BundledStore.ModsWithoutTheProfile).

### method `ReDefinition.Settings.BundledSettings.HidesButton(string)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L295)

Whether a mod's toolbar button is hidden (BundledStore.HidesButton).

### method `ReDefinition.Settings.BundledSettings.SetHidesButton(string,bool)`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L301)

A mod's toolbar button hidden, or kept by the player.

### method `ReDefinition.Settings.BundledSettings.NotYetAsked`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L307)

Installed mods the main-menu notice has not asked about.

### method `ReDefinition.Settings.BundledSettings.MarkAsked(IEnumerable<IBundledMod>)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L313)

The mods as asked about by the main-menu notice.

### method `ReDefinition.Settings.BundledSettings.SafeRead(BundledSetting)`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L319)

The mod's value now; null, with a warning, where reading it threw.

### method `ReDefinition.Settings.BundledSettings.GameHost.Read(BundledLedger,BundledState)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L328)

Fills the ledger and the state from bundled.cfg in ReDefinition's PluginData (BundledFile.Read).

### method `ReDefinition.Settings.BundledSettings.GameHost.Write(BundledLedger,BundledState)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L334)

The ledger and the state into bundled.cfg; false where that failed.

### method `ReDefinition.Settings.BundledSettings.GameHost.Find(string)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L340)

An installed mod's setting by key (BundledSettings.Find).

### method `ReDefinition.Settings.BundledSettings.GameHost.Installed`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L346)

The installed mods (BundledSettings.Installed).

### method `ReDefinition.Settings.BundledSettings.GameHost.LoadedSave`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L352)

The save loaded now, as RegisteredMod tells it.

### method `ReDefinition.Settings.BundledSettings.GameHost.Adjust(BundledSetting,string)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L358)

The value as installed mods' requirements allow it (Requirements.Adjust).

### method `ReDefinition.Settings.BundledSettings.GameHost.Allows(BundledSetting,string)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L364)

Whether installed mods' requirements allow the value (Requirements.Allows).

### method `ReDefinition.Settings.BundledSettings.GameHost.Tell(BundledSetting,string)`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L370)

On screen, why installed mods' requirements refuse the value (Requirements.Tell).

### method `ReDefinition.Settings.BundledSettings.GameHost.Info(string)`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L376)

A line in ReDefinition's log.

### method `ReDefinition.Settings.BundledSettings.GameHost.Warning(string)`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L382)

A warning in ReDefinition's log.

### method `ReDefinition.Settings.BundledSettings.GameHost.Warn(string,string)`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L388)

A warning of a kind said a few times at most (CompatibilityLog.Warn).

## class `ReDefinition.Settings.BundledSettings.GameHost`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettings.cs#L325)

The game as the store's host.

