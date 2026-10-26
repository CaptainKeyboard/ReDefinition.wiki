# src/Modules/ModuleProfiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs)

## class `ReDefinition.Modules.ModuleProfiles`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs#L12)

A graphics profile's MODULE nodes (docs/player/graphics-profiles.md) onto
ReDefinition's own modules (OurModules); the registered mods' part is
ProfileApplier's.

### method `ReDefinition.Modules.ModuleProfiles.Apply(GraphicsProfile,OwnSettings,List<string>,bool)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs#L17)

Each MODULE node's values onto the settings they name, in `settings`.
`active`: a profile is chosen already, so the settings only the first
one sets (ModuleSetting.OnlyActivates) stay as the player has them.

### method `ReDefinition.Modules.ModuleProfiles.CanSet(ModuleSetting)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs#L26)

Whether a profile can set the setting: the graphics settings of ReDefinition's modules, not
taste (the sharpness), the hotkeys, the interface or the raytracing's single settings.

### method `ReDefinition.Modules.ModuleProfiles.Values(GraphicsProfile,List<string>,GpuClass?)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs#L38)

The values a profile's MODULE nodes set, each as its setting holds it --
read as any mod's block is: a module, a setting or a value that cannot be
taken is reported and left out. A profile sets what its own modules offer in
the graphics settings, but neither taste (the sharpness) nor the hotkeys and the
interface. A value may differ by the card (ProfileValue); `gpu` null takes the
card KSP runs on. `problems` may be null. Internal: the check outside the game
asks the same.

### method `ReDefinition.Modules.ModuleProfiles.Differences(GraphicsProfile,OwnSettings,bool)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs#L98)

How many of the modules' settings in `settings` no longer match the
profile: each that differs counts as one, as a mod's setting does --
with `active` as for Apply, not the ones it leaves to the player.

### method `ReDefinition.Modules.ModuleProfiles.ApplyNow(GraphicsProfile,IList<GraphicsProfile>,List<string>)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ModuleProfiles.cs#L112)

Right away, without the window -- the main menu's first question: the
registered mods' part, then the modules'. Bundling must be on already.

