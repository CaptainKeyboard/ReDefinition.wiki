# src/Core/ForeignCode.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs)

## class `ReDefinition.Core.ForeignCode`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L20)

Another mod's compiled code read as instructions: a fingerprint of a method,
and the string literals a method loads. The fingerprint changes where the
method's instructions or what they refer to change. Tokens are resolved to
names, written without assemblies, so that it is the same in the game's Mono
and in .NET outside it. A rebuild of unchanged code keeps it, unless the
compiler names its own helpers anew (closures, lambdas), which then reads as
changed. Free of Unity, like TypeLookup: the checks run outside the game too
(tools/checks/check\_foreign\_code.ps1). Nothing here throws: what cannot be read
counts as not there.

### field `ReDefinition.Core.ForeignCode.OneByte`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L23)

The opcodes by their byte: one-byte ones by value, two-byte ones (0xfe prefix) by their second byte.

### field `ReDefinition.Core.ForeignCode.TwoByte`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L24)

(with the comment of the run above)

### constructor `ReDefinition.Core.ForeignCode.ForeignCode`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L27)

Fills the two opcode tables from OpCodes' fields.

### method `ReDefinition.Core.ForeignCode.Fingerprint(IList<MethodBase>)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L41)

Twelve hex digits of a SHA-1 over the methods' instructions together, in
their order, each with what it refers to by name. Null where one of them
has no body to read.

### method `ReDefinition.Core.ForeignCode.TypeLoads(Type,string)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L55)

Whether any method of the type -- constructors and static initializer
included -- loads the string.

### method `ReDefinition.Core.ForeignCode.AssemblyLoads(Assembly,string)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L64)

Whether any method of the assembly loads the string. Each assembly is read
once, its strings kept.

### field `ReDefinition.Core.ForeignCode.AssemblyStrings`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L86)

Each assembly's string literals, read once by AssemblyLoads.

### method `ReDefinition.Core.ForeignCode.Loads(MethodBase,string)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L90)

Whether the method's own instructions load the string; false where it has no body.

### method `ReDefinition.Core.ForeignCode.Version(Assembly)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L98)

The version the assembly says it is: its file version where it has one,
otherwise its assembly version.

### method `ReDefinition.Core.ForeignCode.TypeName(Type)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L119)

A type's name with its namespace and declaring types, and its type
arguments by the same rule -- not FullName, which names the arguments'
assemblies with their versions: mscorlib in Mono, System.Private.CoreLib in
.NET.

### constant `ReDefinition.Core.ForeignCode.Declared`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L143)

Every member the type declares itself, public or not, static or not.

### method `ReDefinition.Core.ForeignCode.Methods(Type)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L149)

Its methods, constructors and static initializer; none where the type
cannot be read -- a member naming a type from an assembly that is not
installed.

### method `ReDefinition.Core.ForeignCode.Describe(MethodBase,StringBuilder,HashSet<string>)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L168)

Walks the method's instructions: appends each to text, and the strings it
loads to strings, where those are given. False where there is no body.

### method `ReDefinition.Core.ForeignCode.Walk(byte[],Module,Type[],Type[],StringBuilder,HashSet<string>)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L201)

Reads the IL instruction by instruction: each opcode and its operand, tokens resolved to names, go to text and
loaded strings to strings, where those are given.

### method `ReDefinition.Core.ForeignCode.Resolve(Func<string>)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L277)

The name the call returns, or "?" where resolving the token throws.

### method `ReDefinition.Core.ForeignCode.Name(MemberInfo)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L285)

A type by TypeName, any other member as its declaring type, "::" and its name; a method with its type
arguments and its parameter types.

### method `ReDefinition.Core.ForeignCode.Hash(string)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignCode.cs#L315)

The first six bytes of the text's SHA-1 (UTF-8), as twelve lower-case hex digits.

