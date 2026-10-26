# src/Settings/Behaviours/ParallaxTessellation.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs)

### class `ReDefinition.Settings.Behaviours.ParallaxTessellation`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L36)

Parallax's tessellation edge length for the time the upscaler runs.

Parallax subdivides a terrain triangle's edge once per that many pixels of
the target it renders into: EdgeTessellationFactor takes the edge's length
in normalized device coordinates times \_ScreenParams.y over
\_TessellationEdgeLength (Parallax-Continued
Assets/Shaders/Terrain/ParallaxUtils.cginc:83-91), and the terrain materials
get the setting as it stands (ToolbarMenu.UpdateTerrainMaterials,
ParallaxTerrainBody: ConfigLoader.parallaxGlobalSettings
.terrainGlobalSettings.tessellationEdgeLength, ParallaxContinued.dll,
decompiled). At the upscaler's lower render height the same edge covers
fewer pixels and the ground turns coarser than at display size. The
registered setting (parallax.tessellationEdgeLength) is divided by display
height over render height while the upscaler runs, with the LOD bias
(QualityOverrides), and put back when it stops -- only where it still holds
the value written here: a value the player set in Parallax's own window in
the meantime stands, and is the one scaled from the next refresh on.
Parallax's scaled-space bodies take a quarter of it once, as they are set
up (ParallaxScaledBody), and keep that.

While scaled, the setting reads and takes the player's value: ReDefinition's
window, its store and the profiles see the unscaled one, and a value set
there is scaled as it is written. Parallax's save (ParallaxSettings
.SaveSettings -- its window's button, and ReDefinition's save of the
registration) writes the player's value: the member holds it for the call,
and the scaled one again after. Without that hook nothing is scaled, so the
scaled value never reaches Parallax's file.

### constant `ReDefinition.Settings.Behaviours.ParallaxTessellation.Key`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L39)

The registered setting's key, Parallax's settings type whose save is hooked, and the hook's Harmony id.

### constant `ReDefinition.Settings.Behaviours.ParallaxTessellation.SettingsTypeName`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Settings.Behaviours.ParallaxTessellation.HarmonyId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.setting`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L44)

The registered setting, taken over while scaled.

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.read`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L46)

The setting's own read and write, as registered.

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.write`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.playerValue`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L50)

The player's value, the value written while scaled, the factor (render over display height), whether
it is scaled now, and whether the save's hook is in or could not be.

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.applied`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.factor`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.scaled`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.hooked`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxTessellation.hookFailed`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L55)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Describe`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L58)

The edge length as the diagnostics show it: the player's value and the one written, or untouched.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Scale(bool,float)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L67)

`ratio`: display height over render height, as for the LOD bias.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Restore`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L103)

The setting's own read and write back, and the player's value into Parallax where it still holds the
scaled one.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Apply`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L116)

The player's value times the factor into Parallax, where it does not hold that already.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.ReadPlayer`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L126)

The setting's read while scaled: the player's value where Parallax holds the one written here.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.WritePlayer(string)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L135)

The setting's write while scaled: the player's value, scaled into Parallax.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Hook`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L149)

The hook on Parallax's save, once, where the build is the one checked; false where it is not in.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.BeforeSave`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L185)

Runs inside Parallax: nothing may escape.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.AfterSave(Exception)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L202)

Runs inside Parallax after its save, its exception passed on: the scaled value back in.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.SafeRead(Func<string>)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L222)

The reader's value; null where it throws.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.SafeWrite(string)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L236)

Called from the upscaler's setup and teardown: another build of Parallax costs the
scaling, never the rest of them.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Parse(string,float)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L250)

A float read invariantly.

### method `ReDefinition.Settings.Behaviours.ParallaxTessellation.Format(float)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxTessellation.cs#L256)

A float written invariantly, round-trip exact.

