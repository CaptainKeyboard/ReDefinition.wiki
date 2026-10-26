# tools/DocLock/CSharpScanner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs)

## class `DocLock.CSharpScanner`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L14)

C#'s elements, read with Roslyn: types, delegates, methods, constructors, finalisers, operators,
properties, indexers, events, fields, constants, enum members. Their documentation: the comments
directly above the declaration (its attributes may stand between), or after it on its line. A type's
code is its declaration's head, not its members, which are elements of their own.

### method `DocLock.CSharpScanner.Scan(string,string,List<Element>,CSharpIndex)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L17)

Every member declaration of a C# file, with its documentation, into the list and the index.

### method `DocLock.CSharpScanner.Make(string,MemberDeclarationSyntax,SyntaxTree)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L34)

The element of one declaration: its kind, qualified name, signature, code and documentation, or null for
what is no element.

### method `DocLock.CSharpScanner.Groupable(MemberDeclarationSyntax)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L110)

Whether the declaration may share the comment of a run: fields, enum members, event fields.

### method `DocLock.CSharpScanner.Previous(MemberDeclarationSyntax)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L116)

The declaration before this one in its type or enum, or null for the first.

### method `DocLock.CSharpScanner.BlankLineBefore(MemberDeclarationSyntax,MemberDeclarationSyntax)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L137)

A blank line between two members: the previous one's line end is in its own trailing trivia, so a
line end in the trivia before this one's first token is an empty line.

### method `DocLock.CSharpScanner.Leading(SyntaxNode)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L144)

The comment block directly above: comment lines in the leading trivia with no blank line between
them and the declaration.

### method `DocLock.CSharpScanner.Trailing(SyntaxNode)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L179)

A comment after the declaration on its own last line.

### method `DocLock.CSharpScanner.Strip(string)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L195)

A comment's text without its markers (//, ///, /\* \*/ and leading stars), line by line.

### method `DocLock.CSharpScanner.Tokens(SyntaxNode)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L212)

The tokens of a node, comments and spacing left out.

### method `DocLock.CSharpScanner.Head(SyntaxNode,SyntaxToken)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L221)

The tokens of a declaration up to a token, its opening brace: a type's head without its members.

### method `DocLock.CSharpScanner.Arity(TypeParameterListSyntax)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L233)

A generic type's arity as `n, which tells overloads by type parameters apart.

### method `DocLock.CSharpScanner.Parameters(BaseParameterListSyntax)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L236)

The parameters' types, comma-separated: the signature that tells overloads apart.

### method `DocLock.CSharpScanner.Scope(SyntaxNode)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L242)

The containing namespaces and types, as a prefix.

## class `DocLock.CSharpIndex`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L256)

Our C# types and their members by simple name, for the references in comments (References, in Program.cs), and
the partial types' parts, of which one documented part documents all.

### field `DocLock.CSharpIndex.Members`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L260)

Per referable type, the names of its members and nested types; every namespace part; per qualified type
name, its partial parts.

### field `DocLock.CSharpIndex.Namespaces`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L261)

(with the comment of the run above)

### field `DocLock.CSharpIndex.Types`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L262)

(with the comment of the run above)

### method `DocLock.CSharpIndex.Add(Element,MemberDeclarationSyntax)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L265)

Records a declaration: its namespaces, a type and its parts, a member under its type.

### method `DocLock.CSharpIndex.Referable(Element)`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L293)

The types a comment may name by Type.Member are the mod's and the tools', not the tests' stand-ins for
KSP's and Unity's types (Part, Input), which comments mean as the game's. Only top-level types count, as a
nested one's name (AmperePackage.Part) may be one of KSP's too.

### method `DocLock.CSharpIndex.SharePartials`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CSharpScanner.cs#L296)

A partial type documented in one of its parts is documented in all.

