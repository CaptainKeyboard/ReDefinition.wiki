# src/Settings/RegisteredMod.Bindings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs)

### class `ReDefinition.Settings.RegisteredMod`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L10)

A registration's KEY blocks: the binding as the text of a KeyCombination,
through the mod's members, a behaviour, or kept by ReDefinition itself.

### method `ReDefinition.Settings.RegisteredMod.AddBinding(SettingRegistration,ModBehaviour,string,List<string>)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L15)

A KEY block: the binding travels as the text of a KeyCombination, whatever
the mod keeps it in -- a KeyCode, the name of one as text, or a key and its
modifiers in members of their own, as Scatterer keeps them.

### method `ReDefinition.Settings.RegisteredMod.CalledAfter(SettingRegistration,string,List<string>,Action<string>,ApplyWindow)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L64)

The method the registration's `after` names, called once the binding is
written: a mod that takes its key only when it is told to.

### method `ReDefinition.Settings.RegisteredMod.BindingThrough(SettingRegistration,string,List<string>,Func<string>,Action<string>,int)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L114)

The binding's members: the key, and the modifiers where the mod keeps them
apart. A member holds a KeyCode or its name as text; where the mod keeps
the whole combination in one member, its text is read and written as it
stands.

### method `ReDefinition.Settings.RegisteredMod.BindingMember(SettingRegistration,string,string,string,List<string>)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L176)

A member path a KEY block names for its key or a modifier, which must hold a KeyCode or its name; null,
the binding left out as a missing member, where this build cannot give it.

### method `ReDefinition.Settings.RegisteredMod.BindingText(MemberPath)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L205)

The member's key as text; None for a modifier member the binding does not have.

### method `ReDefinition.Settings.RegisteredMod.SetBinding(MemberPath,string)`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Bindings.cs#L213)

The key into the member, as a KeyCode or as its name, whichever the member holds.

