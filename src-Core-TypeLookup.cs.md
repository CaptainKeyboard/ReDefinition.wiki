# src/Core/TypeLookup.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/TypeLookup.cs)

## class `ReDefinition.Core.TypeLookup`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/TypeLookup.cs#L11)

Another mod's type by its full name, from whatever assemblies are loaded.
Its own class, free of
Unity: HostStack's statics call into the engine, and the registered mods
are built outside the game too (tools/checks/check\_bundled\_mods.ps1).

### constant `ReDefinition.Core.TypeLookup.Any`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/TypeLookup.cs#L15)

Every member, public or not, static or not: what the lookups into other
mods ask for.

### field `ReDefinition.Core.TypeLookup.cache`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/TypeLookup.cs#L19)

The types found so far, by full name.

### method `ReDefinition.Core.TypeLookup.Find(string)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/TypeLookup.cs#L22)

The type of that full name from the first loaded assembly that has it; null when none has it.

