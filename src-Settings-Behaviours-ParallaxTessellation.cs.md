# src/Settings/Behaviours/ParallaxTessellation.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs)

## class `ReDefinition.Settings.Behaviours.ParallaxTessellation`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L32)

Parallax's tessellation edge length for the time the upscaler runs.

Parallax subdivides a terrain triangle's edge once per that many pixels of
the target it renders into.
EdgeTessellationFactor takes the edge's length in normalized device coordinates times \_ScreenParams.y over
\_TessellationEdgeLength (Parallax-Continued Assets/Shaders/Terrain/ParallaxUtils.cginc:83-91).
The terrain materials get the setting as it stands (ToolbarMenu.UpdateTerrainMaterials,
ParallaxTerrainBody: ConfigLoader.parallaxGlobalSettings
.terrainGlobalSettings.tessellationEdgeLength, ParallaxContinued.dll,
decompiled).
At the upscaler's lower render height the same edge covers
fewer pixels and the ground turns coarser than at display size.
The registered setting (parallax.tessellationEdgeLength) is divided by display
height over render height while the upscaler runs, with the LOD bias
(QualityOverrides), and put back when it stops (Restore).
Parallax's scaled-space bodies take a quarter of it once, as they are set
up (ParallaxScaledBody), and keep that.

While scaled, the setting reads and takes the player's value: ReDefinition's
window, its store and the profiles see the unscaled one, and a value set
there is scaled as it is written (ReadPlayer, WritePlayer).
Without the hook on Parallax's save (Hook) nothing is scaled, so the
scaled value never reaches Parallax's file.

### constant `ReDefinition.Settings.Behaviours.ParallaxTessellation.Key`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L35)

The registered setting's key, Parallax's settings type whose save is hooked, and the hook's Harmony id.

### constant `ReDefinition.Settings.Behaviours.ParallaxTessellation.SettingsTypeName`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Settings.Behaviours.ParallaxTessellation.HarmonyId`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.setting`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L40)

The registered setting, taken over while scaled.

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.read`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L42)

The setting's own read and write, as registered.

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.write`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.playerValue`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L46)

The player's value, the value written while scaled, the factor (render over display height), whether
it is scaled now, and whether the save's hook is in or could not be.

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.applied`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.factor`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.scaled`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.hooked`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.hookFailed`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L51)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Describe`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L54)

The edge length as the diagnostics show it: the player's value and the one written, or untouched.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Scale(bool,float)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L63)

`ratio`: display height over render height, as for the LOD bias.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Restore`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L101)

The setting's own read and write back, and the player's value into Parallax where it still holds the
scaled one.
Only a value that still is the one written here is replaced: a value the player set in Parallax's own
window in the meantime stands, and is the one scaled from the next refresh on (Scale).

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Apply`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L114)

The player's value times the factor into Parallax, where it does not hold that already.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.ReadPlayer`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L124)

The setting's read while scaled: the player's value where Parallax holds the one written here.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.WritePlayer(string)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L133)

The setting's write while scaled: the player's value, scaled into Parallax.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Hook`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L147)

The hook on Parallax's save, once, where the build is the one checked; false where it is not in.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.BeforeSave`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L186)

Runs inside Parallax: nothing may escape.
Parallax's save (ParallaxSettings.SaveSettings, from its window's button and from ReDefinition's save of the
registration) writes the player's value: the member holds it for the call, and the scaled one again after
(AfterSave).

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.AfterSave(Exception)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L203)

Runs inside Parallax after its save, its exception passed on: the scaled value back in.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.SafeRead(Func<string>)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L223)

The reader's value; null where it throws.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.SafeWrite(string)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L237)

Called from the upscaler's setup and teardown: another build of Parallax costs the
scaling, never the rest of them.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Parse(string,float)`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L251)

A float read invariantly.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Format(float)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L257)

A float written invariantly, round-trip exact.

