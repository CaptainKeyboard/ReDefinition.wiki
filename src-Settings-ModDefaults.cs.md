# src/Settings/ModDefaults.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs)

### class `ReDefinition.Settings.ModDefaults`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L15)

The defaults of every bundled mod, per build (docs/reference/mod-defaults.md):
what the reset sets, and what a profile starts from
(docs/player/graphics-profiles.md). From each mod's registration
(docs/modders/registering-a-mod.md): a setting's `default`, then the DEFAULTS
blocks that fit the installed build (Fitting). The version a value used was
read from -- its block's, or the registration's -- is reported where it is not
the installed one, and the values are still used for the settings that build
has. A setting without a default is left as it is by the reset: KSP's terrain
shader quality, which KSP's own reset leaves alone and no code of KSP assigns.

### field `ReDefinition.Settings.ModDefaults.frameValues`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L20)

The defaults as last worked out, with the problems found then: the
profiles are read together, each from the defaults, so these are worked
out once a frame rather than once a profile.

### field `ReDefinition.Settings.ModDefaults.frameProblems`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Settings.ModDefaults.valuesFrame`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L22)

(with the comment of the run above)

### method `ReDefinition.Settings.ModDefaults.Values(List<string>)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L26)

By mod id, the defaults of the mods installed now. Not to be changed by
the caller: it is shared.

### method `ReDefinition.Settings.ModDefaults.Fitting(IBundledMod,IEnumerable<T>)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L43)

The blocks that fit the build of the mod installed: those for every build
first, then those for its build, each in their order, a later value over an
earlier one -- so a block for the build counts over one for every build
wherever a patch adds it. The profiles' blocks are taken the same way.

### method `ReDefinition.Settings.ModDefaults.Read(List<string>)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L70)

The defaults of the installed registered mods, by mod id; empty, with the problem said, while the
game is still loading.

### method `ReDefinition.Settings.ModDefaults.Select(IEnumerable<IBundledMod>,List<string>)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L83)

By mod id, the defaults of the installed registered mods given. The check
outside the game selects the same way, from the mods it builds.

### method `ReDefinition.Settings.ModDefaults.Version(IBundledMod,string,List<string>)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L137)

A problem where defaults read from one version of the mod meet another installed, said once.

### method `ReDefinition.Settings.ModDefaults.Known(string)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModDefaults.cs#L146)

An assembly without a version of its own reads 0.0.0.0.

