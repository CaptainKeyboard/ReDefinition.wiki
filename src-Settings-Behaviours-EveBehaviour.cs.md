# src/Settings/Behaviours/EveBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs)

## class `ReDefinition.Settings.Behaviours.EveBehaviour`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L24)

RaymarchedCloudsQualityManager is fed from the EVE\_RAYMARCHED\_CLOUDS\_QUALITY
node: Apply builds one object per child node of its configs, and
PostApplyConfigNodes copies the first object's values into private statics
and rebuilds the clouds. Its own window edits those nodes, \*Apply\* rebuilds
from them and \*Save\* (EVEManagerBase.SaveConfig) saves their files.

A value set here goes the same way: into the first object node, which is what EVE
applies next time and what its window shows, and into the static the
clouds read now. The registration rebuilds the clouds after it.
The light volume is a node of its own inside the first object's, and one object the
manager and that object share: set in both.
A value is set only once EVE has loaded its quality config.
That happens in the main menu, five physics frames after its global
manager starts there (GlobalEVEManager.waitToRunLateSetup).
Before that the static holds its class default, and EVE's apply would put the pack's value
back over the one set here.

### constant `ReDefinition.Settings.Behaviours.EveBehaviour.Any`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L27)

Every member, of any visibility, the generic base's statics included.

### field `ReDefinition.Settings.Behaviours.EveBehaviour.managerInstance`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L31)

EVE's members as Attach finds them: the quality manager's instance and configs, its SaveConfig and
its Apply, which an older build may lack.

### field `ReDefinition.Settings.Behaviours.EveBehaviour.configs`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.EveBehaviour.saveConfig`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.EveBehaviour.apply`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L34)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Attach(RegisteredMod)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L38)

The quality manager and renderer this is written against; false where this build cannot be asked to
save.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L58)

Named in its node as the setting is -- `lightVolumeSettings.x` in the node
of that name -- held where its member path says.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L112)

Each setting waits for EVE's quality config; the noise switch applies the node anew after a write.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.ApplyQuality`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L136)

The quality manager's Apply, as its window's: the statics, the renderers and every cloud layer anew.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Default(RegisteredMod,string)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L159)

The registration's defaults are Volumetric Clouds' own: its Stock pack's
file (StockVolumetricClouds/raymarchedClouds.cfg sets horizontalResolution
224 and directLightTimeSlicing 12) over the classes' initialisers (256
and 8, LightVolumeSettings).
Where another pack's file is the one EVE builds its quality from, Stock's numbers are not that pack's.
Its default is then what the installed pack held before ReDefinition first changed it:
the backup ReDefinition keeps, else the value EVE holds now, which is the
class's where the pack's file sets none.

### constant `ReDefinition.Settings.Behaviours.EveBehaviour.StockPack`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L171)

The folder of Volumetric Clouds' Stock pack, whose file the registration's defaults are.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.Save(RegisteredMod)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L174)

As its own window's Save: the files of its configs.

### method `ReDefinition.Settings.Behaviours.EveBehaviour.FirstObjectNode`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/EveBehaviour.cs#L185)

The node EVE builds its first quality object from -- the one whose values
it copies into the statics: the first child node of its first config
(EVEManagerBase.Apply, GenericEVEManager.ApplyConfigNode).

