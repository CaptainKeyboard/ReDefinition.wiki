# src/Settings/MemberPath.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs)

### class `ReDefinition.Settings.MemberPath`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L20)

A member path of a registration (docs/modders/registering-a-mod.md): a type's full
name and the members from it -- fields, properties, an indexer with a string
key, a method without parameters last -- resolved once, then read, written or
called through reflection whenever asked.

The type is the longest leading part that names a type from the mod's folder
(ModFolder). The first member static: the path starts there; an instance
member of a Unity object: the one in the scene, found again once it is
destroyed. A struct on the way holds a copy, so a write puts it back whole
into what holds it -- Parallax's settings groups -- and whatever holds a
struct must take it back.

### constant `ReDefinition.Settings.MemberPath.Statics`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L23)

What the first member may be: static, of any visibility, inherited ones included.

### constant `ReDefinition.Settings.MemberPath.Instances`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L26)

What every member after the first is: an instance member, of any visibility.

### class `ReDefinition.Settings.MemberPath.Segment`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L29)

One member of the path, resolved: a field, a property, an indexer with its key, or a method.

### field `ReDefinition.Settings.MemberPath.Segment.Name`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L32)

How problems name it; for an indexer "name[key]".

### field `ReDefinition.Settings.MemberPath.Segment.Field`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L34)

Exactly one of these is set, and Key with Indexer.

### field `ReDefinition.Settings.MemberPath.Segment.Property`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.Indexer`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.Key`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.Method`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Segment.ValueType`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.Text`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L43)

The path as the registration wrote it, and the type it starts from.

### field `ReDefinition.Settings.MemberPath.Root`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.segments`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L47)

The members after the type; whether the path starts at the scene's object of the type, and that
object, found once and again where it was destroyed.

### field `ReDefinition.Settings.MemberPath.fromScene`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Settings.MemberPath.found`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L49)

(with the comment of the run above)

### constructor `ReDefinition.Settings.MemberPath.MemberPath(string,Type)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L52)

Made by Resolve only, which fills the segments.

### property `ReDefinition.Settings.MemberPath.ValueType`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L59)

The type of the value at the end; null for a method.

### property `ReDefinition.Settings.MemberPath.IsMethod`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L65)

Whether the path ends in a method, to be called rather than read.

### property `ReDefinition.Settings.MemberPath.EndField`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L72)

The field at the end, where the path ends in one; null for a property,
an indexer or a method.

### method `ReDefinition.Settings.MemberPath.Resolve(string,ModFolder,string)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L78)

Null where the path does not resolve, with the reason in `problem`.

### method `ReDefinition.Settings.MemberPath.ResolveReadable(string,ModFolder,string)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L85)

A path that is only read -- `ready` -- may end in a member without a
setter.

### method `ReDefinition.Settings.MemberPath.Resolve(string,ModFolder,bool,string)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L91)

The longest leading part that names a type of the mod's folder, and the rest as its members.

### method `ReDefinition.Settings.MemberPath.Exists(string,ModFolder)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L112)

Whether a type of that name comes from the mod's folder, and has the
members that follow it -- static or not: a build is told by what it has,
not by what can be reached from outside (BUILD, needs).

### method `ReDefinition.Settings.MemberPath.FindType(string,ModFolder)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L140)

A type of that name from the mod's folder -- not merely the first loaded:
another copy of a mod's DLL elsewhere must not stand in for its own.
Without a folder, the first loaded.

### method `ReDefinition.Settings.MemberPath.Split(string)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L146)

At the dots outside brackets: an indexer's key may hold a dot.

### method `ReDefinition.Settings.MemberPath.Resolve(string[],int,bool)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L168)

The members after the type's parts, into the segments; null where every one resolves and the end can
be written (or `readOnly`), else the reason.

### method `ReDefinition.Settings.MemberPath.Unwritable(Segment)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L223)

Why the member cannot be written -- read-only, no setter --, or null where it can.

### method `ReDefinition.Settings.MemberPath.Member(Type,string,bool,bool)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L233)

The type's field, property without index or, at the end, method without parameters of that name; null
where it has none.

### method `ReDefinition.Settings.MemberPath.Indexer(Type)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L255)

The type's indexer with one string key; null where it has none.

### method `ReDefinition.Settings.MemberPath.IsStatic(Segment)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L266)

Whether the member is static, as the first one of a path that does not start in the scene must be.

### method `ReDefinition.Settings.MemberPath.Gone(object)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L276)

A Unity object destroyed is gone wherever on the path it is held -- a
plain reference to it still answers.

### method `ReDefinition.Settings.MemberPath.Get`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L285)

The value, or null where something on the way is not there -- the mod's
object not made yet, a settings object not loaded.

### method `ReDefinition.Settings.MemberPath.Set(object)`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L299)

The value written at the end, and every struct on the way written back into what holds it. Throws where
something on the way is not there.

### method `ReDefinition.Settings.MemberPath.Invoke`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L312)

The method's result; null for a void one.

### property `ReDefinition.Settings.MemberPath.ReturnType`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L320)

What the method at the end returns; null where the path ends in a value.

### method `ReDefinition.Settings.MemberPath.Reachable`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L332)

Whether everything holding the end is there now -- the mod's object made,
its instance set -- without an exception for what is not: asked in every
frame a row shows.

### method `ReDefinition.Settings.MemberPath.Holders`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L339)

What holds each member of the path, the root's first.

### method `ReDefinition.Settings.MemberPath.Holders(object[])`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L348)

Null, or what is not there.

### method `ReDefinition.Settings.MemberPath.RootObject`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L362)

The scene's object the path starts from, found where none is held; null for a static path.

### method `ReDefinition.Settings.MemberPath.Read(Segment,object)`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L370)

The member's value in the holder; throws for a method.

### method `ReDefinition.Settings.MemberPath.Write(Segment,object,object)`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L379)

The member set in the holder; throws for a method.

### class `ReDefinition.Settings.ModFolder`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L395)

Which assemblies a registration may reach: those loaded from the same folder
under GameData as the type it detects. A type in the game's Managed folder or
in GameData itself reaches its own assembly only -- mscorlib, UnityEngine or
every mod are no mod's folder. KSP loads a plugin with Assembly.LoadFrom
(AssemblyLoader, decompiled), so each has its location. Taken once, as the
mod is built -- every plugin is loaded by then -- and a type looked up among
them once per name, not across every assembly for every path.

### field `ReDefinition.Settings.ModFolder.assemblies`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L398)

The folder's assemblies in the order they were loaded, and the types looked up by name.

### field `ReDefinition.Settings.ModFolder.types`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L399)

(with the comment of the run above)

### constructor `ReDefinition.Settings.ModFolder.ModFolder(List<Assembly>)`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L402)

Made by Of only.

### method `ReDefinition.Settings.ModFolder.Of(Assembly)`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L409)

The assemblies loaded from the assembly's folder under GameData, in the order they were loaded; the
assembly alone where it lies in no mod's folder.

### method `ReDefinition.Settings.ModFolder.Contains(Assembly)`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L429)

Whether the assembly is one of the folder's.

### method `ReDefinition.Settings.ModFolder.Loads(string)`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L436)

Whether code of the folder's assemblies loads the string -- a shader
property or global the mod sets by name (ForeignCode).

### method `ReDefinition.Settings.ModFolder.FindType(string)`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L444)

In the order the assemblies were loaded; null where none has it.

### method `ReDefinition.Settings.ModFolder.Root(Assembly)`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L465)

The mod's folder, GameData\\&lt;folder&gt;\\; null for anything not in one.

### method `ReDefinition.Settings.ModFolder.Location(Assembly)`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/MemberPath.cs#L478)

The assembly's location; null for one loaded from memory, or one that cannot say.

