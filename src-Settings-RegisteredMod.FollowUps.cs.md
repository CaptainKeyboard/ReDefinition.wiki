# src/Settings/RegisteredMod.FollowUps.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.FollowUps.cs)

### class `ReDefinition.Settings.RegisteredMod`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.FollowUps.cs#L11)

What follows a setting's write where the registration names it: a shader
global set from the value, a method of the mod called after it.

### method `ReDefinition.Settings.RegisteredMod.FollowedUp(SettingRegistration,Type,string,List<string>,Action<string>,ApplyWindow)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.FollowUps.cs#L15)

A shader global set with the value, and a call once at the end of the
frame, however many settings ask for the same.

