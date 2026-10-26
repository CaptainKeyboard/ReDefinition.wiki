# src/Settings/Behaviours/DistantObjectBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs)

## class `ReDefinition.Settings.Behaviours.DistantObjectBehaviour`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L33)

Distant Object Enhancement /L (SKL 1.0 or GPL-2.0; Rubber Ducky, MOARdV,
TheDarkBadger, LisiasT)

Its settings are the singleton DistantObject.Settings.Instance, whose groups
are plain objects with public fields, kept per save. Load reads the loaded
save's file, with none loaded the one in its PluginData, and Save writes that
same file. Its registration reaches the fields. This class does what a path cannot say.

The three switches and the debug mode go through Commit, which enables or
disables its drawing components at once, as its window does.

Its window works on a copy of the settings (SettingsGui.buffer), taken as
it opens and written back at its Apply. A value set here goes into that
copy too, and only that value (IntoWindows).

The font of its names is among the dynamic fonts loaded (FontChoice).

Two Harmony postfixes keep both windows alike. On Load, whatever file it
has just read, the choices kept here go back over it and into that file.
On its window's ApplySettings, a value changed there becomes the choice here.

A postfix on DarkenSky.Update dims the sky where a body hides the sun (DarkenSkyPostfix).

### constant `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.HarmonyId`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L36)

The Harmony id the hooks are installed under, and where the registration's member paths start.

### constant `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Root`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Commits`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L40)

The settings whose change goes through Commit, as its window's does.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.hooked`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L43)

The mod the hooks report to; one per run.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.solarSystem`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L47)

DarkenSky.Update's postfix: its solar system's planets' term, and the
settings it takes.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.planetsBrightness`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.settingsInstance`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.skybox`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.minimumSignificantBodySize, minimumTargetRelativeAngle, referenceBodySize, maxBrightness`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.skyBrightness`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L55)

The sky's brightness from the solar system and the settings' group, compiled
once: by reflection each frame the four doubles read and the one returned
would each be boxed.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.readSettings, readSkybox, readSolarSystem`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L59)

The settings, their sky group and the solar system, read every frame through
compiled getters; by reflection where the runtime refuses the compiled read of
the solar system's internal Instance.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.settingsType`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L63)

Distant Object's members as Attach finds them: the settings type, its Instance, Commit and Load; the
window's ApplySettings and its buffer, and the fields that hold a window.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.instance`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.commit`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.load`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.windowApply`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.windowBuffer`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.windowHolders`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.buffers`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L71)

The open windows' copies of the settings, looked for once in the frame buffersFrame names.

### field `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.buffersFrame`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L72)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Attach(RegisteredMod)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L76)

The members this is written against; false where this build lacks the settings, Commit or Load. A
window that keeps its values elsewhere only loses its following.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Version(RegisteredMod)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L112)

Its assembly names no version; its Globals do ("2.2.1.7 /L") -- whose
other fields ask KSPe for paths, which only the game can answer.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L128)

The font as a choice, and every write followed by Commit for a switch, and into the open windows.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.InstallHooks(RegisteredMod)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L148)

Each group on its own: one that cannot be installed leaves the others.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Fields(string,FieldInfo,FieldInfo)`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L171)

The group and field a member path under Settings.Instance names: a group's
field, or a field of the settings themselves.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.FontChoice(RegisteredMod,BundledSetting,FieldInfo)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L192)

Its font by name, among the dynamic fonts loaded
(SettingsBuffer.FlyOverClass.fonts, decompiled), which is how its window
offers them.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.IntoWindows(FieldInfo,FieldInfo,object)`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L227)

Into an open window's copy of the settings. The copy has the same groups, since
Settings is a SettingsBuffer. The copies are looked for once a frame: a save as it loads
writes most of the settings at once.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.InstallSkyHook`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L253)

The postfix on DarkenSky.Update, where this build's code is the one it was written against.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.DarkenSkyPostfix`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L310)

Where the sun is behind a body, the sky as Distant Object dims it without the
sun's term: by the bright planets in view alone.
Its sky dimming takes the sun's term by the angle between the view and the sun alone
(CommonUtils.CalculateSunBrightness, decompiled), so on the night side, looking towards the sun
behind the planet, the stars go out. Where a body stands between the camera and the sun,
the sky is dimmed by the planets' term alone, as KSP's own glare fade does
(GalaxyCubeControl's line of sight to the sun, decompiled).
Runs inside Distant Object every frame: nothing may escape.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.SkyBrightness(Type,Type)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L329)

maxBrightness \* min(1, system.CalculatePlanetsBrightness(minimumSignificantBodySize,
minimumTargetRelativeAngle, referenceBodySize, camera)), as DarkenSky.Update
takes the planets' term (decompiled).

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Number(Expression,FieldInfo)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L345)

A field of the settings' group read as a double.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.DarkenSky(Camera)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L352)

Without a lambda, as HarmonyHooks.Safely would take one: capturing the camera,
it would be allocated in every frame.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Reflected(FieldInfo)`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L384)

A field read by reflection, where the compiled getter is refused.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.Reflected(PropertyInfo)`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L390)

A property read by reflection, where the compiled getter is refused.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.SunHidden(Vector3)`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L399)

Whether a body stands between the camera and the sun.
The sun is the star that lights the scene: Kopernicus's current one where it is installed,
as Distant Object's Kopernicus solar system takes it (KopernicusStar.Current; decompiled),
KSP's sun otherwise (RtKspMods.StarBodyOnly).

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.LoadPostfix`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L422)

Whatever file Load has just read -- a save's, as it loads, or its window
reading for itself: the choices kept here go back over it, and into that
file.

### method `ReDefinition.Settings.Behaviours.DistantObjectBehaviour.WindowApplyPostfix`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/DistantObjectBehaviour.cs#L432)

Its window's Apply has set, committed and saved the window's values.

