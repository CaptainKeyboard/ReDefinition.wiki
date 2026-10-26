# src/Settings/BundledFile.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs)

## class `ReDefinition.Settings.BundledState`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L9)

The switch, the mods the main-menu notice asked about, and the profile last
chosen -- what bundled.cfg keeps beside the ledger.

### field `ReDefinition.Settings.BundledState.Enabled`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L13)

Whether the other mods' settings are bundled here and their buttons
hidden. On until the player chooses otherwise.

### field `ReDefinition.Settings.BundledState.Asked`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledState.ProfileName`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledState.ButtonKept`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L21)

The mods whose toolbar button stays where it is, by id. Everything else
with a button ReDefinition can open its window through is hidden while
the bundling is on, so a mod installed later follows the rule rather
than an old file.

### field `ReDefinition.Settings.BundledState.ProfileApplied`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L27)

What the chosen profile was applied to: the build each mod had at the
time, by id. A mod that is not in here, or one whose build has changed
since, never had this profile's values -- it is installed or updated
after the fact, and gets them without the player pressing Apply.

## interface `ReDefinition.Settings.IStoreHost`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L34)

What the store needs of the game (docs/development/architecture.md):
bundled.cfg, the mods, the save loaded, what installed mods require, and
ReDefinition's log -- the game's own in BundledSettings, a stand-in in the
tests.

### method `ReDefinition.Settings.IStoreHost.Read(BundledLedger,BundledState)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L37)

bundled.cfg, read into the ledger and the state once.

### method `ReDefinition.Settings.IStoreHost.Write(BundledLedger,BundledState)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L39)

The ledger and the state written whole; false where that failed.

### method `ReDefinition.Settings.IStoreHost.Find(string)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L42)

An installed mod's setting by its key; null where there is none.

### method `ReDefinition.Settings.IStoreHost.Installed`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L44)

The installed mods, in the registrations' order.

### method `ReDefinition.Settings.IStoreHost.LoadedSave`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L47)

The save a per-save mod keeps its values for now; empty outside a save.

### method `ReDefinition.Settings.IStoreHost.Adjust(BundledSetting,string)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L50)

The value the installed mods' requirements allow for the setting: `value` itself where it passes (Requirements).

### method `ReDefinition.Settings.IStoreHost.Allows(BundledSetting,string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L52)

Whether their requirements allow the value.

### method `ReDefinition.Settings.IStoreHost.Tell(BundledSetting,string)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L54)

On screen, the reasons the value fails them, once per run each.

### method `ReDefinition.Settings.IStoreHost.Info(string)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L58)

A line in the log, a warning, and a warning of a kind said a few times
at most (CompatibilityLog).

### method `ReDefinition.Settings.IStoreHost.Warning(string)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L60)

A warning in the log.

### method `ReDefinition.Settings.IStoreHost.Warn(string,string)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L62)

A warning of its kind, said a few times at most.

## class `ReDefinition.Settings.BundledFile`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L68)

ReDefinition's file GameData/ReDefinition/PluginData/bundled.cfg: the state,
the values kept here, and the values from before ReDefinition with their marks. The part of
the store that touches KSP's ConfigNode and the disk.

### constant `ReDefinition.Settings.BundledFile.RootName`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L74)

The file's root node.
Its children are the values, the values from before ReDefinition with a SAVE node per save, and the
profile's builds per mod.
Also named here are a SAVE node's name key and the key that lists the keys marked to be put back.

### constant `ReDefinition.Settings.BundledFile.ValuesName`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L75)

(with the comment of the run above)

### constant `ReDefinition.Settings.BundledFile.BackupName`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L76)

(with the comment of the run above)

### constant `ReDefinition.Settings.BundledFile.AppliedName`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L77)

(with the comment of the run above)

### constant `ReDefinition.Settings.BundledFile.SaveName`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L78)

(with the comment of the run above)

### constant `ReDefinition.Settings.BundledFile.RestoreName`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L79)

(with the comment of the run above)

### method `ReDefinition.Settings.BundledFile.Read(string,BundledLedger,BundledState,IStoreHost)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L83)

A file that cannot be read is set aside, not written over: what it held
stays there for a look, and the main-menu notice asks again.

### method `ReDefinition.Settings.BundledFile.Write(string,BundledLedger,BundledState,IStoreHost)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L159)

The ledger and the state written whole, the folder made where it is missing; false, with a warning,
where that failed.

### method `ReDefinition.Settings.BundledFile.ReadBackups(BundledLedger,string,ConfigNode)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L205)

One save's values from before ReDefinition into the ledger, with their marks to be put back.

### method `ReDefinition.Settings.BundledFile.WriteBackups(ConfigNode,Dictionary<string,BundledLedger.Backup>)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L220)

One save's values from before ReDefinition, and the list of those marked to be put back.

### method `ReDefinition.Settings.BundledFile.SetAside(string,IStoreHost)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledFile.cs#L233)

The unreadable file renamed to .unreadable, so it is not written over; the bundled settings start
afresh.

