# tools/Refactor/Usings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs)

## class `Refactor.MovedType`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L15)

A top-level type that a move put into another namespace: its name, the namespace it came from and the one
it is in now, and the file that declares it.

### field `Refactor.MovedType.Name`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L18)

The type's simple name, without any namespace.

### field `Refactor.MovedType.OldNs`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L20)

The namespace the type came from and the one it is in now.

### field `Refactor.MovedType.NewNs`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L21)

(with the comment of the run above)

### field `Refactor.MovedType.File`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L23)

The repository path of the file that declares it.

### method `Refactor.MovedType.Renamed(List<Operation>)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L27)

The same type with the manifest's namespace renames applied to the namespace it is in now: it still
counts as moved, and the using it needs names the renamed namespace.

## class `Refactor.Namespaces`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L40)

Puts the types of moved files into their new namespaces.

### method `Refactor.Namespaces.Set(string,string,string,HashSet<string>)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L44)

Sets the namespace of the file's top-level types to the given one (unchanged where null) and returns
those types with the namespace they came from; the file is written only where the namespace changes.

## class `Refactor.Renames`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L77)

Renames an identifier without touching strings: the identifier tokens and the comments of a C# file.

### method `Refactor.Renames.InCSharp(string,string,string)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L80)

The source with every identifier token and every comment word equal to the old name renamed.

## class `Refactor.Usings`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L106)

Adds the usings a move makes necessary: for a moved type, to every file that names it from outside its
new namespace; for a moved file, the old namespace, whose types it used without saying so.

### field `Refactor.Usings.FileInfo.Path`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L112)

The file's path, its text and whether it began with a byte order mark.

### field `Refactor.Usings.FileInfo.Text`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L113)

(with the comment of the run above)

### field `Refactor.Usings.FileInfo.Bom`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L114)

(with the comment of the run above)

### field `Refactor.Usings.FileInfo.Declared`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L116)

The namespaces the file declares, those it imports, every identifier in it and its top-level type names.

### field `Refactor.Usings.FileInfo.Imported`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L117)

(with the comment of the run above)

### field `Refactor.Usings.FileInfo.Identifiers`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L118)

(with the comment of the run above)

### field `Refactor.Usings.FileInfo.TypeNames`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L119)

(with the comment of the run above)

### method `Refactor.Usings.Add(string,List<string>,List<MovedType>,HashSet<string>)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L123)

Adds the usings to the files and returns how many were added; the files changed are added to `changed`.

### method `Refactor.Usings.Visible(FileInfo,string)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L164)

Whether a namespace's types can be named in the file: it declares the namespace or a child of it, or imports it.

### method `Refactor.Usings.Read(string,string)`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L170)

The namespaces, usings, top-level types and identifiers of a file.

### method `Refactor.Usings.Insert(string,string)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L197)

The text with `using ns;` added among the file's usings: in order among the ones of the same
project, otherwise after the last one, otherwise at the top.

## class `Refactor.Usings.FileInfo`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Usings.cs#L109)

What the pass needs to know of one C# file.

