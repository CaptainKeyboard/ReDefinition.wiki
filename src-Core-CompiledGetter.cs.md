# src/Core/CompiledGetter.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompiledGetter.cs)

### class `ReDefinition.Core.CompiledGetter`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompiledGetter.cs#L10)

Another mod's field or property, read through a compiled getter where it is read
every frame: FieldInfo.GetValue and PropertyInfo.GetValue box a value type each
call, and cost a reflection call besides.

### method `ReDefinition.Core.CompiledGetter.Of(FieldInfo)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompiledGetter.cs#L14)

A getter of the field on an object of its declaring type (any object for a
static field), or null where there is no such field or it is not a T.

### method `ReDefinition.Core.CompiledGetter.Of(PropertyInfo)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompiledGetter.cs#L25)

The same for a property with a getter.

