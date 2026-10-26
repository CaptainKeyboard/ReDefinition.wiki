# src/Settings/Behaviours/ProvidedSettings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs)

## class `ReDefinition.Settings.Behaviours.ProvidedSettings`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L28)

A behaviour a mod brings itself. Where `behaviour` holds a type name rather
than one of ReDefinition's own names (`behaviour = MyMod.SettingsBridge`),
that type comes from the mod's own folder and answers for the settings a
member path cannot reach.
That is what ReDefinition's behaviours do for the mods it
ships registrations for (docs/modders/registering-a-mod.md).

Its members are found by name and signature, so the mod needs no reference to
ReDefinition and runs without it.
The needed members are `string Read(string name)` and `void Write(string name, string value)`.
The optional ones are `void Save()`, `string[] Choices(string name)`, `string Default(string name)`,
`bool Ready` and `string Version`. Ready and Version may be a property, a field or a method.
Value, Set, Save, Choices, Default, IsReady and Version say what each one does.
Target says on what object the members are called.

Every setting of the registration without a `member` goes through it; one with
a `member` keeps its path. Key bindings are not taken over: a binding without a
member is ReDefinition's to keep (KeptBindings), and the mod reads it through
ReDefinition.Api.Keys.

### constant `ReDefinition.Settings.Behaviours.ProvidedSettings.Any`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L31)

Every member of any visibility, static or not; and the static ones only, for Instance.

### constant `ReDefinition.Settings.Behaviours.ProvidedSettings.StaticAny`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.typeName`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L36)

The type as the registration names it and as found; its Read and Write, and the optional members the
class comment names as found (null where the type has none of that shape); and its static Instance.

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.type`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.read`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.write`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.save`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.choices`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.defaultOf`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.ready`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.version`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.instance`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.listed`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L47)

The settings whose list has been asked for, once each.

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.made`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ProvidedSettings.cannotMake`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L49)

(with the comment of the run above)

### constructor `ReDefinition.Settings.Behaviours.ProvidedSettings.ProvidedSettings(string,Type,MethodInfo,MethodInfo)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L52)

The optional members looked up; Read and Write were found by For.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.For(string,ModFolder,string)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L72)

Null where the type is not there or has no Read and Write, with the reason.

### property `ReDefinition.Settings.Behaviours.ProvidedSettings.Saves`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L94)

Whether values reach the mod's own files through this behaviour: a
registration that says they do is checked against it.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Version(RegisteredMod)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L101)

The type's Version, where it has one and it answers.
Version is a property, a field or a method.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L118)

Every setting without a member and not a key binding, through Read and Write; its type from the
registration (TypeOf).

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L136)

Ready gating every setting of the mod, and the setting's list asked for where the type has Choices.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Save(RegisteredMod)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L161)

Before the `save` a registration names. Not while the mod cannot take
values: what waits for it would count as saved; the store tries again at
the next scene change.
The type's Save does what the mod's own window does to save.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Value(string)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L175)

The type's Read for the setting; null where its object is not there.
Read answers the value as text, null where it cannot be read now.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Set(string,string)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L185)

The type's Write may return a bool.
A Write that answers False has refused the value: the store says so and
keeps the value, as for a member path that throws.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.AskedForTheList(BundledSetting,string,bool)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L198)

The setting's list, asked once the mod can answer it: with a list, its row
chooses from it; without one, the setting keeps the control its value's
type gives. Always true: this stands in the row's Applicable.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Default(RegisteredMod,string)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L214)

The type's Default for the setting, where it has one; null keeps the registration's.
Default is for a default only the running game can tell.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Choices(string)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L223)

The type's Choices for the setting; null where its object is not there or it has no answer yet.
Choices is for a list only the running mod knows.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.IsReady`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L233)

Whether the mod can take values now. A Ready that throws counts as not
ready: this is asked while the window draws.
Ready is a property, a field or a method.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Target(bool,object)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L259)

The object a member that is not static is called on: the type's own
Instance where it has one -- null while the mod has not made it yet -- or
one made here.
Static members are called on the type. For members that are not, a static
Instance, a property or field of the type itself, is used where the type
has one, and where it has none the type is made once through its parameterless
constructor. A component of the scene without such an Instance is not reached:
Unity makes those, and the log says so.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Method(Type,string,Type[])`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L310)

A method of that shape; none where the type has several of that name and
the call is ambiguous.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Member(string,Type,BindingFlags)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L324)

A property, a field or a method without parameters, of that type where one
is given.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.TypeOfMember(MemberInfo)`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L343)

The type of the member's value: a property's, a field's, or a method's return type.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.Get(MemberInfo,object)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L352)

The member's value on the target: a property read, a field read, or a method called.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.IsStatic(MemberInfo)`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L362)

Whether the member is static; for a property, its getter.

### method `ReDefinition.Settings.Behaviours.ProvidedSettings.TypeOf(SettingRegistration)`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ProvidedSettings.cs#L374)

The type its control follows, from the registration: a list or a slider
says it, otherwise the default does -- True or False a switch, a number a
number, anything else text.

