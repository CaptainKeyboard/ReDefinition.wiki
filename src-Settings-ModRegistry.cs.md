# src/Settings/ModRegistry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs)

### class `ReDefinition.Settings.ModRegistry`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L11)

The registrations of the mods ReDefinition bundles, from the GameDatabase --
its own in GameData/ReDefinition/Mods and any another mod or pack ships -- and
the mods built from them.

### method `ReDefinition.Settings.ModRegistry.Ready`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L21)

Whether the GameDatabase holds the registrations with ModuleManager's
patches applied. GameDatabase.IsReady alone is not that: ModuleManager
puts its PostPatchLoader right after the GameDatabase among the loading
screen's loaders and patches once the database has loaded, and its own
reload waits for the GameDatabase, the PostPatchLoader and PartLoader in
that order (ModuleManager 4.2.3, decompiled: ModuleManager.Awake and
DataBaseReloadWithMM). PartLoader ready is after both, with
ModuleManager or without it.

### method `ReDefinition.Settings.ModRegistry.LoadAll(List<string>)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L29)

Every MOD\_SETTINGS node of the GameDatabase read, once loading is done; what the reading notes goes
to the log.

### method `ReDefinition.Settings.ModRegistry.IsOwn(string)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L47)

Whether a file's place in GameData, as KSP's GameDatabase names it
("ReDefinition/Mods/KSP"), is ReDefinition's own folder.

### method `ReDefinition.Settings.ModRegistry.Read(IEnumerable,List<string>)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L54)

The registrations in the nodes given, all counted as ReDefinition's own:
the check outside the game reads its files this way.

### method `ReDefinition.Settings.ModRegistry.ReadSources(IEnumerable<KeyValuePair<ConfigNode,string>>,List<string>,List<string>)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L66)

Each node with the place of its file in GameData. A registration from
anywhere else -- the mod's own folder, a visual pack -- counts over
ReDefinition's of the same name, whatever order KSP read their folders in,
with a note saying which file counts. Of two alike, the later counts,
reported: a pack meant to change one uses ModuleManager's @.

### method `ReDefinition.Settings.ModRegistry.Build(IList<ModRegistration>,List<string>)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L117)

A mod for every registration, by title, then name; one whose detect type is
not loaded is there, not installed. One that cannot be built is reported and
left out, and the others are built.

By title as the player reads it, a localization tag in their language: the
list of bundled mods, the main-menu notice, the Advanced buttons and rows of
the same order stand the same wherever a registration's file is -- the
GameDatabase holds them in the order of their folders and files.

What one mod holds of another's settings is left out, once all are built,
while the other is loaded -- bundled or not: its own code holds them. Firefly
sets KSP's aerodynamic FX to its lowest as it loads and warns whenever it is
raised (AssetLoader, EventManager.OnGameSettingsApplied; its source), whether
ReDefinition bundles it or not.

### method `ReDefinition.Settings.ModRegistry.Reason(Exception)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistry.cs#L148)

Without CompatibilityLog, which the check outside the game cannot call.

