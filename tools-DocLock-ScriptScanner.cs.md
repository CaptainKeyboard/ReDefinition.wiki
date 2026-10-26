# tools/DocLock/ScriptScanner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs)

## class `DocLock.ScriptScanner`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L13)

The script languages' elements are read line by line. They are Python's module, classes and functions (at
the top level and in classes), PowerShell's script and functions, and the dashboard's JavaScript -- its file,
named functions at any depth, functions held in variables, classes and their methods. Their
documentation is the comment block directly above (decorators may stand between), Python's docstring, or a
PowerShell script's opening comment.

### field `DocLock.ScriptScanner.PyDef`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L17)

The lines that declare: Python's def and class, PowerShell's function, JavaScript's function, a function
held in a value, a class, a method, a top-level value.

### field `DocLock.ScriptScanner.PsFunction`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L18)

(with the comment of the run above)

### field `DocLock.ScriptScanner.JsFunction`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L19)

(with the comment of the run above)

### field `DocLock.ScriptScanner.JsHeld`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L20)

(with the comment of the run above)

### field `DocLock.ScriptScanner.JsClass`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L21)

(with the comment of the run above)

### field `DocLock.ScriptScanner.JsMethod`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L22)

(with the comment of the run above)

### field `DocLock.ScriptScanner.JsTopValue`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L23)

(with the comment of the run above)

### method `DocLock.ScriptScanner.Python(string,string,List<Element>)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L26)

A Python file's module, its top-level classes and functions, and the methods of its classes.

### method `DocLock.ScriptScanner.ClassName(string[],int,int)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L54)

The name of the class a method stands in: the nearest class line above at its indentation.

### method `DocLock.ScriptScanner.PyModuleDoc(string[])`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L65)

A Python module's documentation: its docstring, or the comment block at its top.

### method `DocLock.ScriptScanner.PyDocstring(string[],int)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L77)

The docstring: the first statement of the body, a string.

### method `DocLock.ScriptScanner.TripleQuoted(string[],int)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L91)

A triple-quoted string from its first line, without its quotes.

### method `DocLock.ScriptScanner.PyBody(string[],int,int)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L108)

A def's or class's code: its lines as far as its indentation reaches, comments left out.

### method `DocLock.ScriptScanner.StripHash(string)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L124)

A Python line without its comment.

### method `DocLock.ScriptScanner.HashAbove(string[],int,bool)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L139)

The block of '#' comments directly above, decorators allowed between.

### method `DocLock.ScriptScanner.PowerShell(string,string,List<Element>)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L154)

A PowerShell file's script and its functions.

### method `DocLock.ScriptScanner.PsScriptDoc(string[])`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L171)

A PowerShell script's documentation: its opening &lt;# #&gt; block or # lines.

### method `DocLock.ScriptScanner.JavaScript(string,string,List<Element>)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L191)

A JavaScript file's script, its functions, classes, methods and top-level values.

### method `DocLock.ScriptScanner.FirstCodeLine(string[])`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L241)

The first line that is neither blank nor a comment.

### method `DocLock.ScriptScanner.StripStrings(string)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L252)

A line without its strings, so that braces in them are not counted.

### method `DocLock.ScriptScanner.SlashesAbove(string[],int,bool)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L266)

The block of '//' comments (or a '/\* \*/' block) directly above; for the file, any above its first code.

### method `DocLock.ScriptScanner.Braced(string[],int)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/ScriptScanner.cs#L291)

From a line to its braces' end (or the line alone), comments left out.

