# tests/ReDefinition.Tests/Fakes.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs)

### class `ReDefinition.Tests.FakeMod`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L9)

A mod as the store sees one: its settings held in a dictionary, read and
written as the mod's own fields would be, and a save routine that counts.

### field `ReDefinition.Tests.FakeMod.Values`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L12)

The settings' values and write counts by name, the settings made, and the members dropped.

### field `ReDefinition.Tests.FakeMod.Writes`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeMod.settings`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeMod.dropped`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeMod.Saves`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L18)

How often the mod's save routine ran, and whether it fails the next time.

### field `ReDefinition.Tests.FakeMod.SaveFails`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeMod.WriteFails`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L21)

Thrown by the next write, once.

### constructor `ReDefinition.Tests.FakeMod.FakeMod(string,SettingsSaving)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L24)

A fake mod of that id whose values last as `saving` says.

### property `ReDefinition.Tests.FakeMod.Id`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L31)

The id the test gave, the prefix of its settings' keys.

### property `ReDefinition.Tests.FakeMod.ModName`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L33)

The mod's name is its id.

### property `ReDefinition.Tests.FakeMod.IsInstalled`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L35)

Always installed, in the shape the store expects.

### property `ReDefinition.Tests.FakeMod.DroppedMembers`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L37)

The members dropped: none, unless a test adds some.

### property `ReDefinition.Tests.FakeMod.ButtonAssembly`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L39)

No toolbar button to take over.

### property `ReDefinition.Tests.FakeMod.ToolbarControlNamespace`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L41)

No button made through ToolbarControl.

### property `ReDefinition.Tests.FakeMod.OwnWindow`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L43)

No own settings window to open.

### property `ReDefinition.Tests.FakeMod.OwnWindowType`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L45)

No own settings window, so no type for it.

### property `ReDefinition.Tests.FakeMod.Settings`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L47)

The settings Add made, in their order.

### property `ReDefinition.Tests.FakeMod.Build`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L49)

The build whose defaults apply, as the test sets it.

### property `ReDefinition.Tests.FakeMod.Version`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L51)

No version to check the defaults against.

### property `ReDefinition.Tests.FakeMod.Saving`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L53)

How a value set here lasts, as the test gave it.

### method `ReDefinition.Tests.FakeMod.Save`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L56)

Counts a save, or fails like a full disk where SaveFails says so.

### method `ReDefinition.Tests.FakeMod.InstallHooks`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L63)

Installs no hooks: there is no mod's window to watch.

### method `ReDefinition.Tests.FakeMod.WritesOf(string)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L68)

How often the setting of that name was written.

### method `ReDefinition.Tests.FakeMod.Add(string,string)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L76)

Adds a toggle setting of that name holding the value, read and written through Values, its writes
counted, the next write throwing WriteFails where that is set.

### class `ReDefinition.Tests.FakeHost`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L106)

The game as the store needs it: the mods given, a save by name, what the
requirements answer, and a log to look into. bundled.cfg is not written.

### field `ReDefinition.Tests.FakeHost.Mods`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L110)

The mods given, the save loaded, what the requirements answer, the keys told on screen, the log's
lines and warnings, and how often bundled.cfg was written or whether that fails.

### field `ReDefinition.Tests.FakeHost.Save`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.AdjustWith`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.AllowsWith`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.Told`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.Lines`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.Warnings`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.FileWrites`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Tests.FakeHost.FileWriteFails`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L118)

(with the comment of the run above)

### method `ReDefinition.Tests.FakeHost.Read(BundledLedger,BundledState)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L121)

Reads nothing: the store starts from an empty bundled.cfg.

### method `ReDefinition.Tests.FakeHost.Write(BundledLedger,BundledState)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L126)

Counts the write instead of writing bundled.cfg, or fails where FileWriteFails says so.

### method `ReDefinition.Tests.FakeHost.Find(string)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L134)

The fake mods' setting of that key, or null.

### method `ReDefinition.Tests.FakeHost.Installed`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L145)

The fake mods given, as the store's installed mods.

### method `ReDefinition.Tests.FakeHost.LoadedSave`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L153)

The save the test set in Save.

### method `ReDefinition.Tests.FakeHost.Adjust(BundledSetting,string)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L159)

Answers as AdjustWith does.

### method `ReDefinition.Tests.FakeHost.Allows(BundledSetting,string)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L165)

Answers as AllowsWith does.

### method `ReDefinition.Tests.FakeHost.Tell(BundledSetting,string)`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L171)

Notes the key of a setting whose reasons would be told on screen.

### method `ReDefinition.Tests.FakeHost.Info(string)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L177)

Collects the log line for the test to look into.

### method `ReDefinition.Tests.FakeHost.Warning(string)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L183)

Collects the warning for the test to look into.

### method `ReDefinition.Tests.FakeHost.Warn(string,string)`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs#L189)

A warning of a kind goes into the same list as any other.

