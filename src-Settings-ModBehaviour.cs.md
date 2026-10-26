# src/Settings/ModBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs)

## class `ReDefinition.Settings.ModBehaviour`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L14)

What a registration cannot say in data (docs/development/architecture.md):
a mod that keeps its settings per scene, in a config node beside its
running object, behind hooks. Named from a registration with `behaviour =`,
on the mod or on one setting; a class of ReDefinition's own, or one that the mod brings (ProvidedSettings).

Every step has a default that does nothing, so a behaviour says only what
is its mod's alone.

### method `ReDefinition.Settings.ModBehaviour.Attach(RegisteredMod)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L19)

Before the settings are built. False: the mod is not the shape this was
written against, and is not bundled -- the behaviour drops with its
reason (RegisteredMod.Drop).

### method `ReDefinition.Settings.ModBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L27)

How a setting is read and written where its member path cannot say it,
and its value's type; false leaves it to its member path. True with no
read: the behaviour has left the setting out.

### method `ReDefinition.Settings.ModBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L38)

After a setting is built from its registration: choices only the
running mod knows, when it can take a value, which save it belongs to.

### method `ReDefinition.Settings.ModBehaviour.Complete(RegisteredMod)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L43)

After every setting of the registration is built: settings only the behaviour finds.

### method `ReDefinition.Settings.ModBehaviour.Build(RegisteredMod)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L49)

The build and version where the mod's members or assembly cannot tell
them; null leaves them to the registration.

### method `ReDefinition.Settings.ModBehaviour.Version(RegisteredMod)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L55)

The installed version, where the assembly cannot tell it; empty: it cannot be told at all.

### method `ReDefinition.Settings.ModBehaviour.Default(RegisteredMod,string)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L63)

A default only the running game can tell, for a setting whose default
depends on it -- KSP's UI scale on the screen's height; null keeps the
registration's.

### method `ReDefinition.Settings.ModBehaviour.Save(RegisteredMod)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L69)

As the mod's own window saves, before a `save` the registration names.

### property `ReDefinition.Settings.ModBehaviour.Saves`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L75)

Whether values reach the mod's files through this behaviour, for a
registration that says they are kept there.

### method `ReDefinition.Settings.ModBehaviour.InstallHooks(RegisteredMod)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L82)

Once, as the mod is built in the game: hooks that let a change in the mod's own window reach
ReDefinition's (IBundledMod.InstallHooks).

### method `ReDefinition.Settings.ModBehaviour.Check(RegisteredMod,string,string)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L88)

A check a REQUIRES names for a setting of this mod: whether `value`
passes it; null where that cannot be told now.

### method `ReDefinition.Settings.ModBehaviour.Provides(string)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L94)

Whether this behaviour answers the check of that name.

### method `ReDefinition.Settings.ModBehaviour.HeldAtRunTime(string)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L103)

Whether a REQUIRES with the check of that name holds only while
something runs, such as DLSS frame generation's limits on V-Sync.
The setting's own value, the player's, stays as it is, and what runs is held
to the fix instead (Hold).

### method `ReDefinition.Settings.ModBehaviour.Hold(RegisteredMod,BundledSetting,string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L110)

Holds what runs of the setting at `value`, its own value left as it is;
null lets go and puts its own value back into what runs.

## class `ReDefinition.Settings.ModBehaviours`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L116)

The behaviours by the names registrations give them.

### field `ReDefinition.Settings.ModBehaviours.known`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L119)

A new behaviour for each name, made for each mod that names it.

### method `ReDefinition.Settings.ModBehaviours.Create(string)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModBehaviour.cs#L132)

A new behaviour of that name; null for a name this ReDefinition has none of.

