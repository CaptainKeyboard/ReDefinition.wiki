# src/Settings/RegisteredMod.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs)

## class `ReDefinition.Settings.RegisteredMod`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L19)

A mod bundled from its registration (docs/modders/registering-a-mod.md): its
settings reached through their member paths, or through a behaviour where a
path cannot say it.

A mod whose detect type is not loaded is not installed, without a word. A
setting whose member is not there is left out -- reported, unless it is
`optional`, whose reason is kept instead -- and the rest of the mod stays. A
mod without one of its `needs`, or without the member of a `required`
setting, is a settings object of another shape, and is not bundled at all.

### constant `ReDefinition.Settings.RegisteredMod.Any`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L22)

Every member of a type, of any visibility, static or not.

### field `ReDefinition.Settings.RegisteredMod.registration`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L26)

The registration it is built from, the mod's folder (null while not detected), and the behaviours
made so far by name -- null for a name that could not be made.

### field `ReDefinition.Settings.RegisteredMod.folder`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.behaviours`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.behaviourProblem`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L30)

Why the last behaviour asked for is not there, for the line that drops it.

### field `ReDefinition.Settings.RegisteredMod.modBehaviour`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.save`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.ready`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.build`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.settings`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.dialogs`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.dropped`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Settings.RegisteredMod.WholeMod`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L39)

A dropped line names what went, then why: the whole mod by this name.

### constant `ReDefinition.Settings.RegisteredMod.DropSeparator`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.wholeModDropped`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.title`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.lostRequired`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L44)

The member of a `required` setting is not there.

### property `ReDefinition.Settings.RegisteredMod.Registration`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L47)

The registration it was built from.

### property `ReDefinition.Settings.RegisteredMod.MainBehaviour`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L53)

The behaviour the registration names for the whole mod, if any.

### property `ReDefinition.Settings.RegisteredMod.Detected`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L59)

Whether its detect type is loaded -- bundled or not.

### property `ReDefinition.Settings.RegisteredMod.AssemblyLoaded`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L63)

Whether the mod's code is loaded: its detect type, or an assembly of it
without that type (LoadedAssemblyOf). Its own code runs either way.

### property `ReDefinition.Settings.RegisteredMod.Folder`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L66)

The assemblies of the mod's folder, its member paths resolve in; null while it is not detected.

### property `ReDefinition.Settings.RegisteredMod.Id`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L72)

The registration's name, the stem of every setting's key.

### property `ReDefinition.Settings.RegisteredMod.ModName`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L78)

The registration's title, localized.

### property `ReDefinition.Settings.RegisteredMod.ButtonAssembly`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L84)

The registration's `button`: its toolbar button's assembly.

### property `ReDefinition.Settings.RegisteredMod.ToolbarControlNamespace`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L90)

The registration's `toolbarControl` namespace.

### property `ReDefinition.Settings.RegisteredMod.Saving`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L96)

How a value set here lasts, as the registration's `saving` says.

### property `ReDefinition.Settings.RegisteredMod.IsInstalled`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L102)

Bundled here: detected, and with a setting or a dialog left.

### property `ReDefinition.Settings.RegisteredMod.Settings`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L105)

The settings bundled, in the registration's order and then those a behaviour found.

### property `ReDefinition.Settings.RegisteredMod.DroppedMembers`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L111)

What was left out and why, "name -- why" each, for the log and the diagnostics.

### property `ReDefinition.Settings.RegisteredMod.RowsNotShown`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L121)

What the settings window cannot show of this build, though the mod has it.
That is rows its registration places that this build lacks or holds
otherwise, not the `optional` ones, which a build is known to lack,
and settings the mod saves that no registration names.
Both stay in the mod's own window. Empty where nothing is missing, whatever the version.

### property `ReDefinition.Settings.RegisteredMod.SettingsNotKnown`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L127)

The [Persistent] fields of the mod's settings objects that no registration names.

### field `ReDefinition.Settings.RegisteredMod.rowsNotShown`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L133)

RowsNotShown's and SettingsNotKnown's lists.

### field `ReDefinition.Settings.RegisteredMod.settingsNotKnown`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Settings.RegisteredMod.settingsTypes`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L139)

The objects the registration's settings live in, where they are saved
through KSP's [Persistent]: their other [Persistent] fields are settings
the mod saves too.

### field `ReDefinition.Settings.RegisteredMod.namedFields`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L140)

(with the comment of the run above)

### property `ReDefinition.Settings.RegisteredMod.OwnWindow`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L143)

The registration's `window` as "Type.Method", where this build has it; null otherwise.

### property `ReDefinition.Settings.RegisteredMod.OwnWindowType`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L146)

The type of OwnWindow, from the mod's folder.

### property `ReDefinition.Settings.RegisteredMod.Version`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L149)

The installed version: the behaviour's word where it has one, else the detect type's assembly's.

### property `ReDefinition.Settings.RegisteredMod.Build`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L152)

The behaviour's word on the build where it has one, else the first BUILD whose member this build has.

### constructor `ReDefinition.Settings.RegisteredMod.RegisteredMod(ModRegistration,List<string>)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L162)

`leftOutWith` is applied once every mod is built (LeaveOutHeld).

### method `ReDefinition.Settings.RegisteredMod.AttachBehaviour`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L231)

The registration's behaviour hooked in; false, the whole mod dropped,
where it cannot be.

### method `ReDefinition.Settings.RegisteredMod.ResolveSave(MemberPath)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L254)

The method the registration's `save` names; false, the whole mod dropped,
where this build has none.

### method `ReDefinition.Settings.RegisteredMod.ResolveReady(string,List<string>,MemberPath)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L269)

The value the registration's `ready` names; false, the whole mod dropped,
where this build has none or it names a method.

### method `ReDefinition.Settings.RegisteredMod.Save`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L291)

The behaviour's save, then the registration's `save`; throws while `ready` holds nothing.

### method `ReDefinition.Settings.RegisteredMod.InstallHooks`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L303)

The behaviour's hooks on the mod's own window and save, where it has a behaviour.

### method `ReDefinition.Settings.RegisteredMod.InGame`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L310)

Whether a game is loaded: KSP has none in the main menu, which sets
HighLogic.CurrentGame to null (MainMenu, decompiled).

### method `ReDefinition.Settings.RegisteredMod.LoadedSave`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L317)

The save a per-save mod keeps its values for now, by the folder KSP
names it with; empty outside a save.

### method `ReDefinition.Settings.RegisteredMod.LeaveOutHeld(Func<string,bool>)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L328)

Settings another mod holds for itself (`leftOutWith`): left out while that
mod is loaded, bundled or not -- its own code holds them either way. Once
every mod is built, whatever their order.
Firefly sets KSP's aerodynamic FX to its lowest as it loads and warns whenever it is
raised (AssetLoader, EventManager.OnGameSettingsApplied; its source), whether
ReDefinition bundles it or not.

### method `ReDefinition.Settings.RegisteredMod.Drop(string,string)`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L348)

A setting this build of the mod does not offer, or one that cannot be
set without its file being written.
It gets no row, the rest of the mod stays bundled as before, and the reason is kept.
BundledSettings logs it once and the check outside the game reports it.
No logging here: mods are
built outside the game too, where Unity's logging is not there to call.

### method `ReDefinition.Settings.RegisteredMod.MemberMissing(SettingRegistration,string)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L358)

For behaviours and member paths alike: the member a setting names is not
in this build. Left out with the `optional` reason, without a word for
`True`; a `required` one takes the mod with it.

### method `ReDefinition.Settings.RegisteredMod.Has(string)`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L366)

Whether a setting of that name is bundled.

### method `ReDefinition.Settings.RegisteredMod.RowLost(SettingRegistration)`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L376)

A row the registration places that this build cannot give: not an
`optional` one, which a build is known to lack.

### method `ReDefinition.Settings.RegisteredMod.Named(FieldInfo)`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L385)

A field the registration names, directly or through a behaviour that
reaches its mod's settings by name.

### method `ReDefinition.Settings.RegisteredMod.FindUnknown`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L394)

Once every setting is built: the [Persistent] fields of the settings
objects that no registration names -- a setting a newer build saves.

### method `ReDefinition.Settings.RegisteredMod.AddFound(string,ApplyWindow,Func<string>,Action<string>,Type)`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L412)

A setting a behaviour finds on its own -- a field Scatterer saves that no
registration names yet: kept, reset and set by profiles, without a row.

### method `ReDefinition.Settings.RegisteredMod.AddFrom(SettingRegistration,string,List<string>)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L421)

One SETTING or KEY block made a setting, through its behaviour or its member path; left out, with
the reason, where this build cannot give it.

### method `ReDefinition.Settings.RegisteredMod.Through(SettingRegistration,string,List<string>,Func<string>,Action<string>,Type)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L504)

Through the member path, as the registration names it.

### method `ReDefinition.Settings.RegisteredMod.WindowFrom(string,List<string>)`

[line 577](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L577)

Its own settings window, only from a type of its folder -- ModWindowClose
hooks that type -- and checked against the build installed: a method that
is not there is dropped, and the mod gets no Advanced button and no close
button.

### method `ReDefinition.Settings.RegisteredMod.LoadedAssemblyOf(ModRegistration)`

[line 612](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L612)

The assembly of a mod whose detect type is not loaded, where one is: from
GameData, and named as its button's assembly or as the detect type's first
namespace -- Scatterer.dll for Scatterer.Scatterer. Null otherwise; KSP's
and Unity's own assemblies never count.

### method `ReDefinition.Settings.RegisteredMod.InGameData(string)`

[line 637](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L637)

Whether a file lies under a GameData folder.

### method `ReDefinition.Settings.RegisteredMod.WaitForReady`

[line 648](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L648)

`ready`: while its member holds nothing, or False, the mod's settings are
not there to read or set -- Trajectories' before the first flight of a
run, whose members read 0 and whose save does nothing. Nothing is read
from the mod then, so nothing counts as its value from before ReDefinition,
and what is set waits in the store until the mod can take it.

### method `ReDefinition.Settings.RegisteredMod.IsReady`

[line 661](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L661)

Whether `ready` holds something now, and not False.

### method `ReDefinition.Settings.RegisteredMod.MakeBehaviour(string,string,List<string>)`

[line 671](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L671)

One of ReDefinition's own behaviours by its name, or -- where the name
holds a dot -- a type of the mod itself (ProvidedSettings).

### method `ReDefinition.Settings.RegisteredMod.Add(string,string,ApplyWindow,string,Func<string>,Action<string>)`

[line 691](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L691)

A new setting of the mod, a toggle until its control is set, among its settings.

### method `ReDefinition.Settings.RegisteredMod.Slider(BundledSetting,float,float,bool)`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L710)

The setting as a slider over min to max.

### method `ReDefinition.Settings.RegisteredMod.Choice(BundledSetting,string[],string[])`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L719)

The setting as a choice among the values, shown with the labels where given.

### method `ReDefinition.Settings.RegisteredMod.ControlFor(BundledSetting,Type)`

[line 728](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L728)

For a setting the window does not show: a switch for a bool, the names
of an enum, else a value checked by its type.

### method `ReDefinition.Settings.RegisteredMod.VersionFrom(Type)`

[line 747](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L747)

From the assembly the mod's type lives in: its file version, as Windows
shows it, where it names one; else its informational or its assembly
version.

### method `ReDefinition.Settings.RegisteredMod.Parses(SettingRegistration,Type)`

[line 763](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L763)

Whether the setting's own default is a value of its member's type -- known
only for a type Parse takes.

### method `ReDefinition.Settings.RegisteredMod.SafeGet(MemberPath)`

[line 778](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L778)

The path's value; null where reading it throws.

### method `ReDefinition.Settings.RegisteredMod.IsBool(string)`

[line 791](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L791)

Whether the text is True or False.

### method `ReDefinition.Settings.RegisteredMod.IsNumber(string)`

[line 798](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L798)

Whether the text is a number, read invariantly.

### method `ReDefinition.Settings.RegisteredMod.Localized(string)`

[line 807](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L807)

A title, tooltip or label may be a localization tag -- KSP's own
#autoLOC\_... or a mod's #LOC\_...: shown in the player's language. Where KSP's
Localizer is not there, outside the game, the tag stands.

### method `ReDefinition.Settings.RegisteredMod.IsTrue(string)`

[line 821](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.cs#L821)

`optional = True`: left out without a word.

