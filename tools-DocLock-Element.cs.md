# tools/DocLock/Element.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs)

## class `DocLock.Element`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L11)

One element of the code that must be documented: a type, a member, a function, a shader pass, a
script. Its id is stable across edits that keep its file, kind, name and signature; its code and its
documentation each have a fingerprint, which the lock holds (Lock.cs).

### field `DocLock.Element.Path`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L13)

relative to the repository, with forward slashes

### field `DocLock.Element.Language`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L14)

cs, cpp, hlsl, shader, js, py, ps1

### field `DocLock.Element.Kind`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L15)

type, method, field, enum member, function, macro, pass, script, ...

### field `DocLock.Element.Name`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L16)

qualified where the language has scopes

### field `DocLock.Element.Signature`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L17)

parameter types where overloads can share a name

### field `DocLock.Element.Line`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L18)

1-based, of the declaration

### field `DocLock.Element.Doc`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L19)

the documentation as written, comment markers taken off

### field `DocLock.Element.Code`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L20)

the code that the documentation describes, comments and spacing left out

### field `DocLock.Element.SharesDoc`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L22)

Documented by the comment of the run of fields or members it stands in (the scanners' Group).

### field `DocLock.Element.DocumentedElsewhere`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L24)

Documented elsewhere: a partial type's other part, a C++ function's declaration or definition, the one top-level node of a config file that its file comment describes.

### property `DocLock.Element.Id`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L27)

The element's key in the lock: its file, kind, qualified name and signature.

### property `DocLock.Element.Area`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L31)

The part of the repository it belongs to, for the coverage per area: src/&lt;folder&gt;, the proxy's
subfolders, tests/&lt;project&gt;, unity/&lt;folder&gt;, GameData/&lt;mod&gt;, or the top folder.

### property `DocLock.Element.CodeHash`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L43)

The code's fingerprint, which the lock compares to tell code changed under its documentation.

### property `DocLock.Element.DocHash`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L45)

The documentation's fingerprint, its spacing evened out, so that rewrapping a comment does not change it.

### method `DocLock.Element.Words(string)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L48)

A comment's words, which say whether it says more than the name.

### method `DocLock.Element.Normalise(string)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L62)

The text with every run of whitespace made one space and its ends trimmed.

### method `DocLock.Element.Hash(string)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L82)

The first eight bytes of the text's SHA-256, as hex: short enough for the lock, long enough to tell changes
apart.

## class `DocLock.Rules`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L94)

Whether an element's documentation is enough: a comment of its own (or of the run it stands in, or
of its other declaration) that says more than its name.

### constant `DocLock.Rules.LeastWords`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L97)

The fewest words a comment needs to count as documentation.

### method `DocLock.Rules.Documented(Element)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L100)

Whether the element counts as documented: by a comment of its own, of its run, or of its other declaration.

### method `DocLock.Rules.Enough(string,string)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Element.cs#L107)

Whether a comment is enough for an element of that name: at least LeastWords words, and not the name alone.

