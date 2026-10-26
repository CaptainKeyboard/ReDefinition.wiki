# src/Settings/MemberPath.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs)

## class `ReDefinition.Settings.MemberPath`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L24)

A member path of a registration (docs/modders/registering-a-mod.md): a type's full
name and the members from it.
The members are fields, properties, an indexer with a string
key, and a method without parameters last.
The path is resolved once, then read, written or
called through reflection whenever asked.

The type is the longest leading part that names a type from the mod's folder
(ModFolder).
A static first member is where the path starts.
An instance first member of a Unity object is the one in the scene, found again once it is
destroyed.
A struct on the way holds a copy, so a write puts it back whole
into what holds it, as with Parallax's settings groups, and whatever holds a
struct must take it back.

### constant `ReDefinition.Settings.MemberPath.Statics`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L27)

What the first member may be: static, of any visibility, inherited ones included.

### constant `ReDefinition.Settings.MemberPath.Instances`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L30)

What every member after the first is: an instance member, of any visibility.

### field `ReDefinition.Settings.MemberPath.Segment.Name`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L36)

How problems name it; for an indexer "name[key]".

### field `ReDefinition.Settings.MemberPath.Segment.Field`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L38)

Exactly one of these is set, and Key with Indexer.

### field `ReDefinition.Settings.MemberPath.Segment.Property`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.Indexer`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.Key`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.Method`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.ValueType`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Text`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L47)

The path as the registration wrote it, and the type it starts from.

### field `ReDefinition.Settings.MemberPath.Root`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.segments`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L51)

The members after the type; whether the path starts at the scene's object of the type, and that
object, found once and again where it was destroyed.

### field `ReDefinition.Settings.MemberPath.fromScene`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.found`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L53)

(with the comment of the run above)

### constructor `ReDefinition.Settings.MemberPath.MemberPath(string,Type)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L56)

Made by Resolve only, which fills the segments.

### property `ReDefinition.Settings.MemberPath.ValueType`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L63)

The type of the value at the end; null for a method.

### property `ReDefinition.Settings.MemberPath.IsMethod`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L69)

Whether the path ends in a method, to be called rather than read.

### property `ReDefinition.Settings.MemberPath.EndField`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L76)

The field at the end, where the path ends in one; null for a property,
an indexer or a method.

### method `ReDefinition.Settings.MemberPath.Resolve(string,ModFolder,string)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L82)

Null where the path does not resolve, with the reason in `problem`.

### method `ReDefinition.Settings.MemberPath.ResolveReadable(string,ModFolder,string)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L89)

A path that is only read -- `ready` -- may end in a member without a
setter.

### method `ReDefinition.Settings.MemberPath.Resolve(string,ModFolder,bool,string)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L95)

The longest leading part that names a type of the mod's folder, and the rest as its members.

### method `ReDefinition.Settings.MemberPath.Exists(string,ModFolder)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L116)

Whether a type of that name comes from the mod's folder, and has the
members that follow it -- static or not: a build is told by what it has,
not by what can be reached from outside (BUILD, needs).

### method `ReDefinition.Settings.MemberPath.FindType(string,ModFolder)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L144)

A type of that name from the mod's folder -- not merely the first loaded:
another copy of a mod's DLL elsewhere must not stand in for its own.
Without a folder, the first loaded.

### method `ReDefinition.Settings.MemberPath.Split(string)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L150)

At the dots outside brackets: an indexer's key may hold a dot.

### method `ReDefinition.Settings.MemberPath.Resolve(string[],int,bool)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L172)

The members after the type's parts, into the segments; null where every one resolves and the end can
be written (or `readOnly`), else the reason.

### method `ReDefinition.Settings.MemberPath.Unwritable(Segment)`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L227)

Why the member cannot be written -- read-only, no setter --, or null where it can.

### method `ReDefinition.Settings.MemberPath.Member(Type,string,bool,bool)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L237)

The type's field, property without index or, at the end, method without parameters of that name; null
where it has none.

### method `ReDefinition.Settings.MemberPath.Indexer(Type)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L259)

The type's indexer with one string key; null where it has none.

### method `ReDefinition.Settings.MemberPath.IsStatic(Segment)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L270)

Whether the member is static, as the first one of a path that does not start in the scene must be.

### method `ReDefinition.Settings.MemberPath.Gone(object)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L280)

A Unity object destroyed is gone wherever on the path it is held -- a
plain reference to it still answers.

### method `ReDefinition.Settings.MemberPath.Get`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L289)

The value, or null where something on the way is not there -- the mod's
object not made yet, a settings object not loaded.

### method `ReDefinition.Settings.MemberPath.Set(object)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L303)

The value written at the end, and every struct on the way written back into what holds it. Throws where
something on the way is not there.

### method `ReDefinition.Settings.MemberPath.Invoke`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L316)

The method's result; null for a void one.

### property `ReDefinition.Settings.MemberPath.ReturnType`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L324)

What the method at the end returns; null where the path ends in a value.

### method `ReDefinition.Settings.MemberPath.Reachable`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L336)

Whether everything holding the end is there now -- the mod's object made,
its instance set -- without an exception for what is not: asked in every
frame a row shows.

### method `ReDefinition.Settings.MemberPath.Holders`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L343)

What holds each member of the path, the root's first.

### method `ReDefinition.Settings.MemberPath.Holders(object[])`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L352)

Null, or what is not there.

### method `ReDefinition.Settings.MemberPath.RootObject`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L366)

The scene's object the path starts from, found where none is held; null for a static path.

### method `ReDefinition.Settings.MemberPath.Read(Segment,object)`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L374)

The member's value in the holder; throws for a method.

### method `ReDefinition.Settings.MemberPath.Write(Segment,object,object)`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L383)

The member set in the holder; throws for a method.

## class `ReDefinition.Settings.MemberPath.Segment`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L33)

One member of the path, resolved: a field, a property, an indexer with its key, or a method.

## class `ReDefinition.Settings.ModFolder`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L399)

Which assemblies a registration may reach: those loaded from the same folder
under GameData as the type it detects. A type in the game's Managed folder or
in GameData itself reaches its own assembly only -- mscorlib, UnityEngine or
every mod are no mod's folder. KSP loads a plugin with Assembly.LoadFrom
(AssemblyLoader, decompiled), so each has its location. Taken once, as the
mod is built -- every plugin is loaded by then -- and a type looked up among
them once per name, not across every assembly for every path.

### field `ReDefinition.Settings.ModFolder.assemblies`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L402)

The folder's assemblies in the order they were loaded, and the types looked up by name.

### field `ReDefinition.Settings.ModFolder.types`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L403)

(with the comment of the run above)

### constructor `ReDefinition.Settings.ModFolder.ModFolder(List<Assembly>)`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L406)

Made by Of only.

### method `ReDefinition.Settings.ModFolder.Of(Assembly)`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L413)

The assemblies loaded from the assembly's folder under GameData, in the order they were loaded; the
assembly alone where it lies in no mod's folder.

### method `ReDefinition.Settings.ModFolder.Contains(Assembly)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L433)

Whether the assembly is one of the folder's.

### method `ReDefinition.Settings.ModFolder.Loads(string)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L440)

Whether code of the folder's assemblies loads the string -- a shader
property or global the mod sets by name (ForeignCode).

### method `ReDefinition.Settings.ModFolder.FindType(string)`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L448)

In the order the assemblies were loaded; null where none has it.

### method `ReDefinition.Settings.ModFolder.Root(Assembly)`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L469)

The mod's folder, GameData\\&lt;folder&gt;\\; null for anything not in one.

### method `ReDefinition.Settings.ModFolder.Location(Assembly)`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L482)

The assembly's location; null for one loaded from memory, or one that cannot say.

