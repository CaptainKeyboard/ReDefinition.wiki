# src/Settings/Behaviours/ScattererBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs)

## class `ReDefinition.Settings.Behaviours.ScattererBehaviour`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L21)

Its main settings are a MainSettingsReadWrite on Scatterer.Instance
(mainSettings), loaded in every scene's Awake from the Scatterer\_config node
in the GameDatabase (loadMainSettings). Its window changes the running object;
saveMainSettingsIfChanged, at every scene end, replaces the node with it and
saves the node's file where one of a fixed list of fields differs.

A value set here goes into the running object, where Scatterer runs in this
scene, and into the node, whose file is then saved -- so its window and the
next scene see it. Not through that routine: its list leaves out the ocean's
screen-space reflections and the cloud light shafts with their steps, and it
would save whatever else differs in the running object as well. Only fields
Scatterer saves are offered: its own save writes the node anew from its
[Persistent] fields and would drop any other value put there. A field it
saves that no registration names yet is bundled all the same, without a row.

### constant `ReDefinition.Settings.Behaviours.ScattererBehaviour.NodeName`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L24)

The node Scatterer loads its main settings from, in its config file.

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.instance`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L28)

Scatterer.Instance, its mainSettings and isActive, the settings type, and whether the node was written
since the last save.

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.mainSettings`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.isActive`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.settingsType`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.nodeChanged`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.parsedNode`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L35)

The node read as Scatterer reads it, once per node rather than once per
field; Scatterer's own save puts a new node in.

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.parsed`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.pluginData`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L42)

Its window's keys are not among the main settings: they stand on
Scatterer.Instance.pluginData, each as a KeyCode field it reads and a
string field it saves (PluginDataReadWrite). Its window opens on either
modifier with either key.

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.savePluginData`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ScattererBehaviour.pluginDataChanged`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L44)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Attach(RegisteredMod)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L47)

The members this is written against; false where this build cannot be asked whether it runs.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L67)

A main setting through its field, where Scatterer saves it; a binding through its plugin data.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L96)

Each of its keys has one modifier beside it, so a row for one holds one;
either modifier opens the window with either key (GUIhandler
.UpdateGUIvisible), so each row is crossed with the other.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Complete(RegisteredMod)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L106)

Every field Scatterer saves that no registration names, bundled without a row.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.ReachBinding(RegisteredMod,SettingRegistration,Func<string>,Action<string>)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L123)

Its window's keys: the KeyCode fields it reads, and the string fields it
saves, both written. The binding's name is the key field's, guiKey1 or
guiKey2, and the modifier beside it carries the same number.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.PluginField(string,Type)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L169)

The plugin data's field of that name and type; null where this build has none.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.PluginData`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L177)

Scatterer's plugin data, where its instance is there.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Save(RegisteredMod)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L184)

The node's file, as Scatterer's own save writes it.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Reach(FieldInfo,Func<string>,Action<string>)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L200)

A field's read and write, through the running object and the node.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Config`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L207)

Scatterer itself takes the first, and says so when there are more.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Running`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L218)

Its running settings where it runs in this scene. Its static instance is
never cleared: a destroyed one still answers, and in a scene it does not
run in -- the editors -- the instance there never loaded its settings
(Scatterer.Awake sets isActive only where it runs).

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Read(FieldInfo)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L229)

The running object where Scatterer runs, which is what its window shows.
Otherwise what the next scene loads from the node, read as Scatterer reads
it (loadMainSettings) into a fresh settings object: a key its shipped file
leaves out is its class default, not nothing.

### method `ReDefinition.Settings.Behaviours.ScattererBehaviour.Write(FieldInfo,string)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ScattererBehaviour.cs#L247)

The value into the running object where Scatterer runs, and into the node for the next scene.

