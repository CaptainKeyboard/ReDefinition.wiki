# src/Settings/BundledLedger.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs)

## class `ReDefinition.Settings.BundledLedger`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L11)

What the store keeps (docs/development/architecture.md): the values kept for
the mods, the values from before ReDefinition per save with their marks to be
put back, and what waits for a mod's save.
It also knows whether any of it changed since bundled.cfg was written.
Plain data: no mod is reached from here (BundledStore).

### field `ReDefinition.Settings.BundledLedger.Backup.Value`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L17)

The value as text, and whether it is marked to be put back.

### field `ReDefinition.Settings.BundledLedger.Backup.Restore`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.Backup.TriedAt`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L22)

The scene load in which it was last tried -- written, or refused, or
waiting for its mod's save: tried again in the next scene or at a
restore, not on every tick. Not saved.

### field `ReDefinition.Settings.BundledLedger.stored`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L26)

The values kept for the mods, by key.

### field `ReDefinition.Settings.BundledLedger.backups`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L29)

Per save a per-save setting keeps values for -- "" for everything else
-- the values from before ReDefinition, by key.

### field `ReDefinition.Settings.BundledLedger.unsaved`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.afterSave`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L33)

What becomes true only once a mod has saved.

### field `ReDefinition.Settings.BundledLedger.version`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L36)

Counts the changes to what is kept, for what is asked every frame or
tick.

### field `ReDefinition.Settings.BundledLedger.canRestoreVersion`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.canRestore`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.markedVersion`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.anyMarked`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L40)

(with the comment of the run above)

### property `ReDefinition.Settings.BundledLedger.Dirty`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L43)

bundled.cfg differs from what is kept here.

### method `ReDefinition.Settings.BundledLedger.Contains(string)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L46)

Whether a value is kept for the setting of that key.

### method `ReDefinition.Settings.BundledLedger.TryStored(string,string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L52)

The value kept for the setting of that key, where there is one.

### method `ReDefinition.Settings.BundledLedger.StoredCopy`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L58)

A copy, in the order they were kept: what is walked over may change.

### method `ReDefinition.Settings.BundledLedger.Keep(string,string)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L64)

The value kept for the setting from now on.

### method `ReDefinition.Settings.BundledLedger.Forget(string)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L71)

No value kept for the setting any more; false where there was none.

### method `ReDefinition.Settings.BundledLedger.ForgetAll`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L79)

No value kept for any setting any more.

### property `ReDefinition.Settings.BundledLedger.CanRestore`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L90)

Whether Restore has anything to do: a value kept for a mod, or one from
before ReDefinition not marked to be put back. One that waits for a mod
not installed or a save not loaded again does not keep the button
enabled, and one put back is no longer kept.

### method `ReDefinition.Settings.BundledLedger.TryBackup(string,string,Backup)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L104)

The value from before ReDefinition kept for the setting in that save, where there is one.

### method `ReDefinition.Settings.BundledLedger.SetBackup(string,string,string)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L112)

The value from before ReDefinition for the setting in that save, unmarked.

### method `ReDefinition.Settings.BundledLedger.RemoveBackup(string,string)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L121)

The setting's value from before ReDefinition in that save no longer kept.

### method `ReDefinition.Settings.BundledLedger.MarkRestore(string,bool)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L130)

Every value from before kept for `key`, in every save.

### method `ReDefinition.Settings.BundledLedger.MarkAll`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L142)

Every value from before, in every save, to be put back.

### method `ReDefinition.Settings.BundledLedger.AnyBackup(bool)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L156)

Whether any value from before, in any save, is marked to be put back (true) or is not (false).

### method `ReDefinition.Settings.BundledLedger.AnyMarked`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L167)

Whether any value from before is marked to be put back, counted again only after a change.

### method `ReDefinition.Settings.BundledLedger.AddMarked(List<KeyValuePair<string,string>>,string)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L178)

The keys marked to be put back in a save -- "" for the game as a whole.

### method `ReDefinition.Settings.BundledLedger.MarkedKeys`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L187)

Every key marked to be put back, once for each save it is kept for.

### method `ReDefinition.Settings.BundledLedger.Contexts`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L199)

The saves values from before are kept for, "" among them where any.

### method `ReDefinition.Settings.BundledLedger.BackupsIn(string)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L205)

The values from before kept for that save, by key; null where there are none.

### method `ReDefinition.Settings.BundledLedger.Unsaved(IBundledMod)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L212)

A mod with changes not saved yet.

### method `ReDefinition.Settings.BundledLedger.AfterSave(IBundledMod,Action)`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L218)

An action done once the mod has saved (TakeAfterSave).

### method `ReDefinition.Settings.BundledLedger.UnsavedMods`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L226)

The mods with changes not saved yet, as a copy.

### method `ReDefinition.Settings.BundledLedger.Saved(IBundledMod)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L232)

The mod's changes are being saved: no longer unsaved.

### method `ReDefinition.Settings.BundledLedger.DropAfterSave(IBundledMod)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L239)

What waited for a save that failed: asked for again at the next scene
change.

### method `ReDefinition.Settings.BundledLedger.TakeAfterSave(IBundledMod)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L245)

What waited for the mod's save, taken; null where nothing did.

### method `ReDefinition.Settings.BundledLedger.Changed`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L254)

What is kept changed: bundled.cfg differs, and what is counted per version is counted again.

## class `ReDefinition.Settings.BundledLedger.Backup`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L14)

A value from before ReDefinition, and whether it is to be put back.

