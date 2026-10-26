# tools/DocLock/ConfigScanner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs)

## class `DocLock.ConfigScanner`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L12)

The configuration files' elements, read line by line: an ini file, its sections and its keys
(ReDefinitionProxy.ini), and a KSP ConfigNode file and its nodes (the registrations, profiles and
Module Manager patches under GameData/ReDefinition). Their documentation: the comment block directly
above, or a run of keys or nodes of one name standing together under the comment of the first.

### field `DocLock.ConfigScanner.IniSection`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L15)

An ini section header and an ini key.

### field `DocLock.ConfigScanner.IniKey`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L16)

(with the comment of the run above)

### method `DocLock.ConfigScanner.Ini(string,string,List<Element>)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L20)

An ini file, its sections and its keys; a key's code is its line, so a changed default marks its comment
dirty.

### method `DocLock.ConfigScanner.Cfg(string,string,List<Element>)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L58)

A ConfigNode file and its nodes. A node is named by its path of headers, each with its name or key
value where it has one: MOD\_SETTINGS[eve]/SETTING[quality]. Its code is its own values, not its child
nodes', so a changed setting marks only that setting's comment dirty.

### method `DocLock.ConfigScanner.NodeName(string[],int)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L145)

A node's name in brackets: its first name or key value, read from its own lines; empty where it has none.

### method `DocLock.ConfigScanner.IsPatch(string)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L162)

Whether a header is a Module Manager operation on nodes of others (@, +, $, %, !, -, #), not a node of its
own.

### method `DocLock.ConfigScanner.Described(string)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L166)

A node's own description in its values: its title and its tooltip (the registrations' SETTING and KEY), or
its description; empty where it has none.

### method `DocLock.ConfigScanner.StripComment(string)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L180)

A line with its comment taken off: ";" in an ini, "//" in a ConfigNode file.

### method `DocLock.ConfigScanner.IsComment(string,char)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L187)

Whether a line is a comment of the file's kind: ";" or "//".

### method `DocLock.ConfigScanner.CommentText(string,char)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L194)

A comment line's text, its marker taken off.

### method `DocLock.ConfigScanner.Above(string[],int,char)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L201)

The comment block directly above a line, or the comment behind it on its line.

### method `DocLock.ConfigScanner.Leading(string[],char)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ConfigScanner.cs#L212)

The file's own comment: the comment block it starts with.

