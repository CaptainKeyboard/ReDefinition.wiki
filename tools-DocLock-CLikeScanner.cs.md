# tools/DocLock/CLikeScanner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs)

## class `DocLock.CLikeScanner`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L13)

The brace languages are C, C++, HLSL, the CG code in Unity's shaders, and compute shaders. Their elements
are read token by token at the scopes where declarations stand (the file, namespaces, structs, classes,
cbuffers), not inside function bodies. The elements are functions and their declarations, structs, classes,
unions, enums and their members, cbuffers, typedefs and using aliases, variables and fields, and macros (not
include guards). A function declared in one place and defined in another is documented where either is.

### enum member `DocLock.CLikeScanner.T.Word`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L18)

a name or a keyword

### enum member `DocLock.CLikeScanner.T.Number`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L19)

a number, with its suffix

### enum member `DocLock.CLikeScanner.T.Text`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L20)

a string or a character, quotes included

### enum member `DocLock.CLikeScanner.T.Punct`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L21)

one character of punctuation, or '::'

### enum member `DocLock.CLikeScanner.T.Pre`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L22)

a whole preprocessor line

### field `DocLock.CLikeScanner.Token.Kind`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L29)

What it is, as written, and the line it stands on.

### field `DocLock.CLikeScanner.Token.Text`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L30)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Token.Line`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L31)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Comment.First, Last`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L37)

the lines it begins and ends on

### field `DocLock.CLikeScanner.Comment.Text`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L38)

its text, the markers taken off

### field `DocLock.CLikeScanner.Comment.OwnLine`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L39)

nothing but the comment on its first line

### method `DocLock.CLikeScanner.Scan(string,string,string,List<Element>)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L43)

Every element of a file in a brace language into the list.

### field `DocLock.CLikeScanner.Parser.Path, Language`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L60)

The file and its language, its tokens and comments (and those by their last line), the elements found,
the file's lines.

### field `DocLock.CLikeScanner.Parser.Tokens`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L61)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Parser.Comments`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L62)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Parser.ByLast`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L63)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Parser.Into`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L64)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Parser.Lines`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L65)

(with the comment of the run above)

### field `DocLock.CLikeScanner.Parser.lastIfndef`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L68)

The last #ifndef's name, which tells an include guard's #define; the last element that may share its
comment with the next.

### field `DocLock.CLikeScanner.Parser.previousGroupable`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L69)

(with the comment of the run above)

### method `DocLock.CLikeScanner.Parser.ParseScope(int,int,string,string)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L73)

The declarations between two tokens of a scope (the file, a namespace, a struct), each statement or
braced block in turn.

### method `DocLock.CLikeScanner.Parser.Preprocessor(Token)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L121)

A preprocessor line: #ifndef remembered, #define an element unless it is an include guard.

### method `DocLock.CLikeScanner.Parser.Statement(int,int,string,string)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L143)

A declaration ending in a semicolon: a type alias, a function's declaration, or a variable or field.

### method `DocLock.CLikeScanner.Parser.Block(int,int,int,string,string,int)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L190)

A declaration with a braced body: a namespace or extern block (scanned into), a struct, class, union,
enum or cbuffer (an element, scanned into), a function's definition, or a variable with a braced
initialiser.

### method `DocLock.CLikeScanner.Parser.EnumMembers(int,int,string)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L247)

The members of an enum's braces, separated by commas.

### method `DocLock.CLikeScanner.Parser.Group(Element,string)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L270)

A run of fields, variables, macros or enum members on consecutive lines shares the comment above
its first.

### field `DocLock.CLikeScanner.Parser.previousLastLine`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L279)

The last line of the element made before, which tells whether the next one follows it directly.

### method `DocLock.CLikeScanner.Parser.Make(string,string,string,int,int,string)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L282)

An element with its documentation, above its first line or after its last, into the list.

### method `DocLock.CLikeScanner.Parser.Above(int)`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L302)

The comment block directly above a line: comments ending on the line before, or before an
attribute line ([numthreads(...)], template&lt;...&gt;) there, with no blank line between.

### method `DocLock.CLikeScanner.Parser.IsAttributeLine(int)`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L317)

Whether a line may stand between a comment and its element: an attribute, a template head, a pragma.

### method `DocLock.CLikeScanner.Parser.Behind(int,int)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L325)

A comment after the code on the element's last line.

### method `DocLock.CLikeScanner.Parser.Match(int,int)`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L332)

The closing brace of an opening one.

### method `DocLock.CLikeScanner.Parser.FindTopParen(int,int)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L345)

The first parenthesis outside brackets and template heads, which a function's name stands before; -1
for none.

### method `DocLock.CLikeScanner.Parser.SkipAngles(int,int)`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L360)

The closing angle bracket of a template head.

### method `DocLock.CLikeScanner.Parser.FindTop(int,int,string)`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L372)

The first token with the text outside any brackets; -1 for none.

### method `DocLock.CLikeScanner.Parser.IndexOfWord(int,int,string)`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L390)

The first token with the text between two tokens; -1 for none.

### method `DocLock.CLikeScanner.Parser.IsTypeOnly(int,int)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L398)

A cast or a macro call standing alone (RT\_AT(...), DECLARE(...)) is no function: a function's
name follows a type.

### method `DocLock.CLikeScanner.Parser.Qualified(int,int)`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L401)

A name with its qualifiers (Class::Method) and a destructor's tilde.

### method `DocLock.CLikeScanner.Parser.Signature(int,int)`

[line 415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L415)

The words and separators of a function's parameter list: the signature that tells overloads apart.

### method `DocLock.CLikeScanner.Parser.LastWordBefore(int,int)`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L430)

The last word before a token: a variable's or a typedef's name.

### method `DocLock.CLikeScanner.Parser.Join(int,int)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L438)

The tokens between two indices, spaced: the code that the fingerprint is made of.

### method `DocLock.CLikeScanner.Lex(string,List<Token>,List<Comment>)`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L447)

Tokens and comments; strings and characters as one token each, preprocessor lines as one token.

### method `DocLock.CLikeScanner.ScanShaderLab(string,string,List<Element>)`

[line 556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L556)

A Unity shader: its CG and HLSL blocks as C (the rest blanked, its lines kept), and in ShaderLab the
shader itself and each pass.

### method `DocLock.CLikeScanner.PassCode(string[],int)`

[line 591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L591)

A pass's ShaderLab and the pragmas in it, as far as its closing brace.

### method `DocLock.CLikeScanner.CommentAbove(string[],int)`

[line 612](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L612)

The // lines directly above a ShaderLab line.

## enum `DocLock.CLikeScanner.T`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L16)

A token's kind.

## struct `DocLock.CLikeScanner.Token`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L26)

One token: its kind, its text, its line.

## class `DocLock.CLikeScanner.Comment`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L35)

A comment block: its first and last line, its text without markers, whether it stands on lines of its own.

## class `DocLock.CLikeScanner.Parser`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/CLikeScanner.cs#L56)

The parse of one file's tokens: its scopes, the elements in them, their comments.

