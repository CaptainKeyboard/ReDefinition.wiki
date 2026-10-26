# src/Settings/ProfileApplier.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs)

### class `ReDefinition.Settings.ProfileApplier`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L20)

Carries a graphics profile out (docs/player/graphics-profiles.md): the
PROFILE blocks of the registrations onto the settings of the registered
mods, the same way the settings window commits a change, so that a profile
is nothing but many rows set at once, saved like every other. Its MODULE
nodes are ModuleProfiles'.

A mod that is not installed is skipped without a word: a profile covers
every mod it knows, a player has only some of them. So is a setting an
installed mod's registration or behaviour leaves out -- KSP's aerodynamic FX
next to Firefly. A key an installed mod does not offer at all, or a value its
control cannot take, is reported and left out.

### field `ReDefinition.Settings.ProfileApplier.reported`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L23)

Problems already in the log this run.

### method `ReDefinition.Settings.ProfileApplier.Ordered(List<string>)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L27)

Every profile in the GameDatabase, Low before Max: by their order,
then by name.

### method `ReDefinition.Settings.ProfileApplier.Find(IList<GraphicsProfile>,string)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L37)

The profile of that name among the profiles; null for none or an empty name.

### method `ReDefinition.Settings.ProfileApplier.Values(GraphicsProfile,List<string>)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L52)

The profile's values for the mods installed now, by setting -- each
looked up in its own mod's settings, not across all of them: every
quality setting at the default of the installed build, the values each
mod's registration gives this profile (ModProfiles.Select), what every
profile sets so that the mods fit ReDefinition, whatever the kind, over
them (ModProfiles.SelectAll), and what installed mods require over all of
it (Requirements).

### method `ReDefinition.Settings.ProfileApplier.DefaultValues(List<string>)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L72)

What \*Reset to defaults\* fills in: every setting of every kind at the
default of the installed build, with what an installed mod requires
over it -- KSP's terrain shader quality, which has no default, left as
it is (docs/player/graphics-profiles.md).

### method `ReDefinition.Settings.ProfileApplier.Take(Dictionary<BundledSetting,string>,string,string,Dictionary<string,string>,bool,bool,List<string>)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L86)

One mod's values into `values`: quality settings only -- a profile
never sets a mod's taste or its other switches. `inherited` for the
defaults, which hold every kind and are not reported for the ones a
profile leaves.

### method `ReDefinition.Settings.ProfileApplier.WithReleased(Dictionary<BundledSetting,string>,Dictionary<BundledSetting,string>,ICollection<BundledSetting>)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L131)

What choosing a profile fills in: its own values, and for every
setting the profile applied now set but this one leaves alone, what it
had before ReDefinition first changed it -- or a TUFX profile Low
strips would stay stripped under Medium, whose rows leave the pack's
own choice in place. Only where it still holds the applied profile's
value: one changed since, here or in the mod's own window, is the
player's and stays. Those settings also go into `released`: they are
released rather than set, since a per-save mod's value from before
differs from save to save. `applied` is null where no profile is
applied; settings no profile names stay as well.

### method `ReDefinition.Settings.ProfileApplier.FullValues(GraphicsProfile,IList<GraphicsProfile>,List<string>,ICollection<BundledSetting>)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L151)

The full values of `profile` among `all`, as WithReleased has them
against the profile applied now.

### method `ReDefinition.Settings.ProfileApplier.Differences(Dictionary<BundledSetting,string>,Func<BundledSetting,string>)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L163)

How many of the given values no longer match the profile -- with
ModuleProfiles.Differences, what makes it Custom. valueOf gives a
setting's value as the caller holds it.

### method `ReDefinition.Settings.ProfileApplier.ApplyNow(GraphicsProfile,IList<GraphicsProfile>,List<string>)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L180)

The registered mods' part right away, without the window
(ModuleProfiles.ApplyNow). Bundling must be on already.

### method `ReDefinition.Settings.ProfileApplier.CatchUpNewMods(List<string>)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L211)

A mod the chosen profile never reached gets its values now: one
installed since the profile was applied, or one built differently --
Volumetric Clouds brings another build of EVE and of Scatterer, and its
TUFX profile. Only those mods are set, so what the player changed in the
others stays. Nothing happens with no profile chosen, with the bundling
off, or where the profile is no longer in the GameDatabase.

### method `ReDefinition.Settings.ProfileApplier.Report(string,List<string>)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L257)

Each problem once per run, however often the window opens -- and one
that appears only at a later opening, TUFX's profile list known by
then, still reaches the log.

### method `ReDefinition.Settings.ProfileApplier.Refusal(BundledSetting,string)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L268)

Null where the setting's control can take the value; otherwise why
not. Internal: the check outside the game asks the same.

### method `ReDefinition.Settings.ProfileApplier.Mod(string)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L324)

The registered mod of that id, installed or not; null where there is none.

### method `ReDefinition.Settings.ProfileApplier.Setting(IBundledMod,string)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L334)

Through the index by key, not along the list: some 180 lookups a
profile, whenever the profiles are read. Take asks of installed mods
only, which the index holds.

### method `ReDefinition.Settings.ProfileApplier.Dropped(IBundledMod,string)`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileApplier.cs#L341)

Left out by its registration or behaviour, with the reason kept.

