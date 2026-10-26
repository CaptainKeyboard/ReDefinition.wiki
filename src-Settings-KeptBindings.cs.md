# src/Settings/KeptBindings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs)

### class `ReDefinition.Settings.KeptBindings`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L15)

The bindings ReDefinition keeps for a mod that has no member of its own: a
KEY without `member` in a registration. The mod asks ReDefinition.Api whether
its binding is pressed, and never holds a key itself.

ReDefinition's own, not the mod's: never bundled, set straight from the
settings window with the bundling on or off, and kept in bindings.cfg in
ReDefinition's PluginData, written at every change.

### constant `ReDefinition.Settings.KeptBindings.FileName`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L18)

The file in ReDefinition's PluginData, and its root node.

### constant `ReDefinition.Settings.KeptBindings.NodeName`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Settings.KeptBindings.bindings`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L22)

The bindings by setting key, as text; whether bindings.cfg has been read.

### field `ReDefinition.Settings.KeptBindings.loaded`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L23)

(with the comment of the run above)

### method `ReDefinition.Settings.KeptBindings.Get(string,string)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L26)

The binding kept for the key; the fallback where none is kept.

### method `ReDefinition.Settings.KeptBindings.Set(string,string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L34)

The binding kept for the key from now on, None for none, and bindings.cfg written at once.

### method `ReDefinition.Settings.KeptBindings.Load`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L42)

bindings.cfg, read once; a value that is no binding is left out.

### method `ReDefinition.Settings.KeptBindings.FilePath`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L64)

Null outside the game, where KSP has no folder to ask for: the bindings
are kept in memory only.

### method `ReDefinition.Settings.KeptBindings.Save`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KeptBindings.cs#L77)

Every binding into bindings.cfg; throws where KSP could not write it.

