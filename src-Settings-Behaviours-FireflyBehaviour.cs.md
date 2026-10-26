# src/Settings/Behaviours/FireflyBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs)

### class `ReDefinition.Settings.Behaviours.FireflyBehaviour`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L17)

Its registration reaches its settings through ModSettings.I's indexer; what a
path cannot say is here.

Its window keeps each field's text beside the value (ConfigField.uiText) and
parses its float fields back from that text in every frame
(GuiUtils.DrawSettingsFieldFloat), so the text is brought up to date with
each write, as its own loader does (ConfigField.UpdateUiText). Where its
settings are already there, every key its registration shows must be: a build
that renamed them would leave the rows dead and its button hidden.
hdr\_override is looked for alone: a build without it keeps the rest bundled.

### field `ReDefinition.Settings.Behaviours.FireflyBehaviour.Keys`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L20)

The keys every build bundled here must have, where its settings are there to ask.

### field `ReDefinition.Settings.Behaviours.FireflyBehaviour.instance`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L23)

Firefly's ModSettings.I, its GetField, and ConfigField.UpdateUiText.

### field `ReDefinition.Settings.Behaviours.FireflyBehaviour.getField`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.FireflyBehaviour.updateUiText`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L25)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.FireflyBehaviour.Attach(RegisteredMod)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L28)

The members this is written against, and every key of Keys where the settings are loaded already.

### method `ReDefinition.Settings.Behaviours.FireflyBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L56)

hdr\_override left out where the loaded settings lack it; everything else through its path.

### method `ReDefinition.Settings.Behaviours.FireflyBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L70)

After every write through the indexer, the field's window text brought up to date.

### method `ReDefinition.Settings.Behaviours.FireflyBehaviour.Key(string)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/FireflyBehaviour.cs#L85)

The key of a path's indexer: strength\_base in Firefly.ModSettings.I[strength\_base].

