# tools/Refactor/Program.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs)

## class `Refactor.Program`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L25)

Restructures the repository from a manifest, so that a move of many files is one reviewed step and not
a hand edit of every reference. One line per operation, fields separated by tabs, "#" starts a comment.
The operation move &lt;from&gt; &lt;to&gt; [namespace] moves one file, and its types go into the namespace where one is given.
The operation movedir &lt;from&gt; &lt;to&gt; [namespace] moves every file under a folder, keeping the paths below it.
The operation namespace &lt;old&gt; &lt;new&gt; renames a namespace in every text file.
The operation rename &lt;old&gt; &lt;new&gt; renames an identifier: its tokens in C#, its words elsewhere.
The operation text &lt;old&gt; &lt;new&gt; replaces a string in every text file (paths, names).
The operation regex &lt;pattern&gt; &lt;replacement&gt; [path prefix] replaces a regular expression in C# files, with $1 for groups.
The operation usings &lt;namespace&gt; - adds the using of that namespace to every file naming one of its types.

Run it as: dotnet &lt;Refactor.dll&gt; apply &lt;manifest&gt; [--dry-run]. Moves run with git mv. Then the namespaces of moved types are set, the namespace and identifier
renames and the path rewrites run over the text files, and the usings that a moved type needs
(Usings.cs) are added. The compiler then says what is left; unused usings go with
"dotnet format style --diagnostics IDE0005".

### method `Refactor.Program.Main(string[])`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L28)

Runs the manifest; 0 for success, 2 for a wrong call, a manifest line it cannot read, or a start outside the repository.

## class `Refactor.Operation`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L59)

One manifest line: the operation and its fields.

### field `Refactor.Operation.Verb`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L62)

The operation's name, and up to three fields behind it.

### field `Refactor.Operation.A`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L63)

(with the comment of the run above)

### field `Refactor.Operation.B`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L64)

(with the comment of the run above)

### field `Refactor.Operation.C`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L65)

(with the comment of the run above)

### method `Refactor.Operation.Read(string)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L68)

The manifest's operations in file order; a line it cannot read throws a FormatException.

## class `Refactor.Repo`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L87)

The repository as git knows it, and the places a rewrite leaves alone.

### field `Refactor.Repo.Excluded`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L90)

The folders and files no rewrite touches: vendored code, build output, the lock, this tool's manifests.

### field `Refactor.Repo.TextExtensions`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L97)

The extensions of text files a rewrite reads; CMakeLists.txt is covered by .txt.

### method `Refactor.Repo.Root`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L104)

The repository's root: the working folder or the first folder above it with a .git.

### method `Refactor.Repo.Git(string,string[])`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L112)

Runs git in the root and returns its output lines; throws when git fails.

### method `Refactor.Repo.Files(string)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L127)

The files of the repository, tracked or new and not ignored, with forward slashes.

### method `Refactor.Repo.IsRewritable(string)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L137)

Whether a rewrite reads this file: a text file outside the excluded places.

### method `Refactor.Repo.NewLine(string)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L144)

The text of a file, and the line break it uses most, so that a rewrite keeps it.

## class `Refactor.Plan`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L153)

A manifest run: the moves, the namespace edits, the rewrites and the usings.

### field `Refactor.Plan.root`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L156)

The repository's root, the operations, and whether nothing is to be written.

### field `Refactor.Plan.operations`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L157)

(with the comment of the run above)

### field `Refactor.Plan.dry`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L158)

(with the comment of the run above)

### field `Refactor.Plan.moves`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L161)

Every file moved: old path, new path and the namespace its types go into (null: unchanged).

### field `Refactor.Plan.changed`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L164)

The paths of files changed after the moves, for the report and for the unused-using pass.

### constructor `Refactor.Plan.Plan(string,List<Operation>,bool)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L167)

Creates a plan for the repository and the manifest's operations.

### method `Refactor.Plan.Run`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L175)

Runs the operations in the order that keeps references valid: moves, namespaces, renames, paths, usings.

### method `Refactor.Plan.Move(string,string,string)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L250)

Moves one file with git (or with the file system where git does not know it) and records it.

### method `Refactor.Plan.MoveDir(string,string,string)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L266)

Moves every file under a folder, keeping the paths below it.

## class `Refactor.TextFile`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L279)

Reads and writes text files so that a rewrite changes only what it means to: the byte order mark and the
line breaks stay as the file had them.

### method `Refactor.TextFile.Read(string,bool)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L282)

The text of a file and whether it starts with a byte order mark.

### method `Refactor.TextFile.Write(string,string,bool)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/Refactor/Program.cs#L290)

Writes the text, with a byte order mark where the file had one.

