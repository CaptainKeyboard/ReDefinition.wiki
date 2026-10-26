# src/Settings/ProfileLibrary.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileLibrary.cs)

### class `ReDefinition.Settings.ProfileLibrary`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileLibrary.cs#L10)

Every profile in the GameDatabase, in the order it was loaded. To be
read from the main menu on, when loading -- ModuleManager's patches
included -- is finished, so that what a visual pack's patch made of a
profile is what arrives here. GameDatabase.IsReady alone does not include
ModuleManager's pass, so the guard is ModRegistry.Ready's.

### method `ReDefinition.Settings.ProfileLibrary.LoadAll(List<string>)`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileLibrary.cs#L13)

Every GRAPHICS\_PROFILE node read, once loading is done; empty, with the problem said, before.

