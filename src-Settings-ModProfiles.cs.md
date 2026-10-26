# src/Settings/ModProfiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModProfiles.cs)

### class `ReDefinition.Settings.ModProfiles`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModProfiles.cs#L10)

What a graphics profile sets for each registered mod: the PROFILE blocks of its
registration with the profile's name that fit the installed build, taken as the
defaults' blocks are (ModDefaults.Fitting; docs/modders/registering-a-mod.md). A
profile starts from the defaults (ModDefaults), and what installed mods require
counts over both (ProfileApplier.Values).

### method `ReDefinition.Settings.ModProfiles.Select(IEnumerable<IBundledMod>,string)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModProfiles.cs#L14)

By mod id, the values `profile` gives the installed registered mods among
`mods`. The check outside the game selects the same way.

### method `ReDefinition.Settings.ModProfiles.SelectAll(IEnumerable<IBundledMod>)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModProfiles.cs#L37)

By mod id, what every profile sets for the installed registered mods among
`mods`, whatever the setting's kind: their ALL\_PROFILES blocks that fit the
installed build -- what makes a mod fit ReDefinition.

### method `ReDefinition.Settings.ModProfiles.Unknown(IEnumerable<IBundledMod>,ICollection<string>)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModProfiles.cs#L58)

A block for a profile no GRAPHICS\_PROFILE defines sets nothing: said,
once for each mod and name -- usually a typo, or a pack's profile that is
not installed.

