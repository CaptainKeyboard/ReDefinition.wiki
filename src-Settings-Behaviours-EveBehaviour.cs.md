# src/Settings/Behaviours/EveBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs)

### class `ReDefinition.Settings.Behaviours.EveBehaviour`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L23)

RaymarchedCloudsQualityManager is fed from the EVE\_RAYMARCHED\_CLOUDS\_QUALITY
node: Apply builds one object per child node of its configs, and
PostApplyConfigNodes copies the first object's values into private statics
and rebuilds the clouds. Its own window edits those nodes, \*Apply\* rebuilds
from them and \*Save\* (EVEManagerBase.SaveConfig) saves their files.

A value set here goes the same way: into the first object node -- what EVE
applies next time and what its window shows -- and into the static the
clouds read now; the registration rebuilds the clouds after it. The light
volume is a node of its own inside the first object's, and one object the
manager and that object share: set in both. Only once EVE has loaded its
quality config -- in the main menu, five physics frames after its global
manager starts there (GlobalEVEManager.waitToRunLateSetup): before that the
static holds its class default, and EVE's apply would put the pack's value
back over the one set here.

### constant `ReDefinition.Settings.Behaviours.EveBehaviour.Any`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L26)

Every member, of any visibility, the generic base's statics included.

### field `ReDefinition.Settings.Behaviours.EveBehaviour.managerInstance`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L30)

EVE's members as Attach finds them: the quality manager's instance and configs, its SaveConfig and
its Apply, which an older build may lack.

### field `ReDefinition.Settings.Behaviours.EveBehaviour.configs`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.EveBehaviour.saveConfig`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.EveBehaviour.apply`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L33)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Attach(RegisteredMod)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L37)

The quality manager and renderer this is written against; false where this build cannot be asked to
save.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L57)

Named in its node as the setting is -- `lightVolumeSettings.x` in the node
of that name -- held where its member path says.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L111)

Each setting waits for EVE's quality config; the noise switch applies the node anew after a write.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.ApplyQuality`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L135)

The quality manager's Apply, as its window's: the statics, the renderers and every cloud layer anew.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Default(RegisteredMod,string)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L158)

The registration's defaults are Volumetric Clouds' own: its Stock pack's
file (StockVolumetricClouds/raymarchedClouds.cfg sets horizontalResolution
224 and directLightTimeSlicing 12) over the classes' initialisers (256
and 8, LightVolumeSettings). Where another pack's file is the one EVE
builds its quality from, Stock's numbers are not that pack's: its default
is what the installed pack held before ReDefinition first changed it --
the backup ReDefinition keeps, else the value EVE holds now, which is the
class's where the pack's file sets none.

### constant `ReDefinition.Settings.Behaviours.EveBehaviour.StockPack`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L170)

The folder of Volumetric Clouds' Stock pack, whose file the registration's defaults are.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Save(RegisteredMod)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L173)

As its own window's Save: the files of its configs.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.FirstObjectNode`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L184)

The node EVE builds its first quality object from -- the one whose values
it copies into the statics: the first child node of its first config
(EVEManagerBase.Apply, GenericEVEManager.ApplyConfigNode).

