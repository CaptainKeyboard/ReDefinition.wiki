# src/Settings/Behaviours/TufxBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs)

## class `ReDefinition.Settings.Behaviours.TufxBehaviour`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L27)

TUFX applies a post-processing profile per scene, at every scene load and
change of camera mode. In the main menu it applies the one in its configuration
(TUFX\_CONFIGURATION), elsewhere the one in the loaded save's game parameters
(TUFXGameSettings), and with no save loaded the configuration's
(GetProfileNameForScene). Its window's choice goes through
ChangeProfileForScene. For the main menu it goes into its configuration, whose file
it saves. For any other scene it goes into the save, which KSP writes when it saves
the game.

A choice here goes the same way: the main menu's into the configuration,
every other scene's into the loaded save -- so only with a save loaded. That
choice is for the game, not for one save: BundledSettings keeps it and sets
it into every save as that save loads. The configuration's other scenes,
which only a new save starts from, stay TUFX's. Where its scene is shown the
profile is applied at once, through TUFX's private ApplyProfile. A choice
made in TUFX's own window becomes the choice here (a Harmony postfix on
ChangeProfileForScene). Its profiles are known only from the running mod, so
a choice waits until TUFX has loaded them.

### constant `ReDefinition.Settings.Behaviours.TufxBehaviour.HarmonyId`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L30)

The Harmony id of the hook on TUFX's window.

### constant `ReDefinition.Settings.Behaviours.TufxBehaviour.Any`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L32)

Every member, of any visibility, static or not.

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.ProfileApplied`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L36)

After a TUFX profile is applied: the upscaler's camera stack is put
back in order over it (HostStack.ReassertNow).

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.hooked`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L39)

The mod the hook reports to; one per run.

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.instance`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L46)

TUFX's members as Attach finds them.
The loader's instance, its profiles, the profile applied, a profile by name, the name for a scene,
the window's change, and Utils' current scene.
The configuration, its file, its main-menu profile and its node's name.
Also the save's settings type and its setter, and the scene enum and its MainMenu.

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.profiles`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.applyProfile`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.profileByName`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.nameForScene`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.changeProfile`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.currentScene`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.configuration`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.configurationUrl`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.mainMenuProfile`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.configurationNode`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.gameSettings`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.setProfileName`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.sceneType`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.mainMenuScene`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.emptyProfile`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L63)

The profile TUFX applies for a name it does not have
(Configuration.EMPTY\_PROFILE\_NAME, GetProfileByName).

### field `ReDefinition.Settings.Behaviours.TufxBehaviour.configurationChanged`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L64)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Attach(RegisteredMod)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L67)

The members this is written against; false where this build of TUFX lacks one.

### constant `ReDefinition.Settings.Behaviours.TufxBehaviour.AmbientOcclusionCheck`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L109)

The check Volumetric Clouds' requirement names: whether the flight profile has ambient occlusion.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Build(RegisteredMod)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L116)

TUFX is the same build either way; its defaults are Volumetric Clouds'
author's where that is installed -- the author's profile in every scene.
Volumetric Clouds: EVE's build with its cloud quality manager, told by
that type, not by a folder a pack can rename -- a type of another mod's
folder, which no path of TUFX's reaches.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Check(RegisteredMod,string,string)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L123)

Volumetric Clouds' requirement on the profile in flight (EVE's
registration): whether TUFX renders that profile with ambient occlusion.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Provides(string)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L129)

The ambient occlusion check above.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L135)

The scene profiles, profile&lt;Scene&gt;, by TUFX's scene of that name, and its toolbar switch.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L160)

The profiles as a choice among the names TUFX has loaded, which waits until it has them -- a save's
scene also for a save loaded.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Save(RegisteredMod)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L176)

The configuration's file, as TUFX's own window saves it for the main menu
(ChangeProfileForScene). A save's choices KSP writes as it saves the game.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.InstallHooks(RegisteredMod)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L190)

A postfix on ChangeProfileForScene, so a choice in TUFX's own window becomes the choice here.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.HasEffect(string,string)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L205)

Whether TUFX renders the profile of that name with the effect of that type switched on.
It reads the profile TUFX has loaded (TUFXProfile.Settings, each effect
with its `enabled`), so a change made in its window counts.
For a name TUFX does not have it reads its empty profile, as TUFX applies that (GetProfileByName).
The result is null while its profiles are not loaded, or where they are not the shape this
was written against.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.ToolbarSwitch(RegisteredMod,Func<string>,Action<string>,Type)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L234)

Whether TUFX shows its button, from its configuration -- for the reset, not
shown in the window, whose bundling hides the button either way. Read as
TUFX starts.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.ChangeProfilePostfix(object[])`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L265)

A profile chosen in TUFX's own window, which has set, saved and applied it:
the choice here follows.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Loader`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L274)

TUFX's loader object; null before it has started.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.TufxScene`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L280)

Whether KSP shows one of the five scenes TUFX has profiles for.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.SceneValue(string)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L288)

TUFX's scene of that name; null where this build has none.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.CurrentScene(object)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L305)

Whether this is the scene TUFX is showing -- then a profile for it is
applied at once.
Utils.GetCurrentScene calls everything it does not know Flight -- the loading
screen, KSP's settings screen -- so a profile is applied at once only in the
five scenes TUFX has profiles for.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Read(object)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L313)

TUFX's own choice for the scene, as it applies it: the loaded save's, or
its configuration's. An empty one is a choice too.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Write(object,string)`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L323)

Where TUFX's own window puts a choice: the main menu's into the
configuration, every other scene's into the loaded save; then applied as
TUFX applies it, which falls back to its empty profile.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.All`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L348)

The profiles TUFX has loaded, by name; null without its loader.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.HasProfiles`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L355)

Whether TUFX has loaded any profile.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.Apply(object,string)`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L363)

As TUFX's own ChangeProfileForScene applies a profile. A build without its
private GetProfileByName gets the profile from its list.

### method `ReDefinition.Settings.Behaviours.TufxBehaviour.ProfileNames`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/TufxBehaviour.cs#L384)

The names of the profiles TUFX has loaded, sorted, for the row's choices.

