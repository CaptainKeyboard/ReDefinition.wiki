# src/Settings/BundledLedger.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs)

### class `ReDefinition.Settings.BundledLedger`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L10)

What the store keeps (docs/development/architecture.md): the values kept for
the mods, the values from before ReDefinition per save with their marks to be
put back, what waits for a mod's save -- and whether any of it changed since
bundled.cfg was written. Plain data: no mod is reached from here (BundledStore).

### class `ReDefinition.Settings.BundledLedger.Backup`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L13)

A value from before ReDefinition, and whether it is to be put back.

### field `ReDefinition.Settings.BundledLedger.Backup.Value`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L16)

The value as text, and whether it is marked to be put back.

### field `ReDefinition.Settings.BundledLedger.Backup.Restore`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.Backup.TriedAt`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L21)

The scene load in which it was last tried -- written, or refused, or
waiting for its mod's save: tried again in the next scene or at a
restore, not on every tick. Not saved.

### field `ReDefinition.Settings.BundledLedger.stored`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L25)

The values kept for the mods, by key.

### field `ReDefinition.Settings.BundledLedger.backups`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L28)

Per save a per-save setting keeps values for -- "" for everything else
-- the values from before ReDefinition, by key.

### field `ReDefinition.Settings.BundledLedger.unsaved`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.afterSave`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L32)

What becomes true only once a mod has saved.

### field `ReDefinition.Settings.BundledLedger.version`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L35)

Counts the changes to what is kept, for what is asked every frame or
tick.

### field `ReDefinition.Settings.BundledLedger.canRestoreVersion`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.canRestore`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.markedVersion`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledLedger.anyMarked`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L39)

(with the comment of the run above)

### property `ReDefinition.Settings.BundledLedger.Dirty`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L42)

bundled.cfg differs from what is kept here.

### method `ReDefinition.Settings.BundledLedger.Contains(string)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L45)

Whether a value is kept for the setting of that key.

### method `ReDefinition.Settings.BundledLedger.TryStored(string,string)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L51)

The value kept for the setting of that key, where there is one.

### method `ReDefinition.Settings.BundledLedger.StoredCopy`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L57)

A copy, in the order they were kept: what is walked over may change.

### method `ReDefinition.Settings.BundledLedger.Keep(string,string)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L63)

The value kept for the setting from now on.

### method `ReDefinition.Settings.BundledLedger.Forget(string)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L70)

No value kept for the setting any more; false where there was none.

### method `ReDefinition.Settings.BundledLedger.ForgetAll`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L78)

No value kept for any setting any more.

### property `ReDefinition.Settings.BundledLedger.CanRestore`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L89)

Whether Restore has anything to do: a value kept for a mod, or one from
before ReDefinition not marked to be put back. One that waits for a mod
not installed or a save not loaded again does not keep the button
enabled, and one put back is no longer kept.

### method `ReDefinition.Settings.BundledLedger.TryBackup(string,string,Backup)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L103)

The value from before ReDefinition kept for the setting in that save, where there is one.

### method `ReDefinition.Settings.BundledLedger.SetBackup(string,string,string)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L111)

The value from before ReDefinition for the setting in that save, unmarked.

### method `ReDefinition.Settings.BundledLedger.RemoveBackup(string,string)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L120)

The setting's value from before ReDefinition in that save no longer kept.

### method `ReDefinition.Settings.BundledLedger.MarkRestore(string,bool)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L129)

Every value from before kept for `key`, in every save.

### method `ReDefinition.Settings.BundledLedger.MarkAll`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L141)

Every value from before, in every save, to be put back.

### method `ReDefinition.Settings.BundledLedger.AnyBackup(bool)`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L155)

Whether any value from before, in any save, is marked to be put back (true) or is not (false).

### method `ReDefinition.Settings.BundledLedger.AnyMarked`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L166)

Whether any value from before is marked to be put back, counted again only after a change.

### method `ReDefinition.Settings.BundledLedger.AddMarked(List<KeyValuePair<string,string>>,string)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L177)

The keys marked to be put back in a save -- "" for the game as a whole.

### method `ReDefinition.Settings.BundledLedger.MarkedKeys`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L186)

Every key marked to be put back, once for each save it is kept for.

### method `ReDefinition.Settings.BundledLedger.Contexts`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L198)

The saves values from before are kept for, "" among them where any.

### method `ReDefinition.Settings.BundledLedger.BackupsIn(string)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L204)

The values from before kept for that save, by key; null where there are none.

### method `ReDefinition.Settings.BundledLedger.Unsaved(IBundledMod)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L211)

A mod with changes not saved yet.

### method `ReDefinition.Settings.BundledLedger.AfterSave(IBundledMod,Action)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L217)

An action done once the mod has saved (TakeAfterSave).

### method `ReDefinition.Settings.BundledLedger.UnsavedMods`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L225)

The mods with changes not saved yet, as a copy.

### method `ReDefinition.Settings.BundledLedger.Saved(IBundledMod)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L231)

The mod's changes are being saved: no longer unsaved.

### method `ReDefinition.Settings.BundledLedger.DropAfterSave(IBundledMod)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L238)

What waited for a save that failed: asked for again at the next scene
change.

### method `ReDefinition.Settings.BundledLedger.TakeAfterSave(IBundledMod)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L244)

What waited for the mod's save, taken; null where nothing did.

### method `ReDefinition.Settings.BundledLedger.Changed`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledLedger.cs#L253)

What is kept changed: bundled.cfg differs, and what is counted per version is counted again.

