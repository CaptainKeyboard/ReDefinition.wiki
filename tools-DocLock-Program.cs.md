# tools/DocLock/Program.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs)

### class `DocLock.Program`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L29)

The developer documentation's check. The documentation of this project's code is in the code: a comment
directly above every element (or after it on its line, or above the run of fields it stands in). This
tool finds every element, says which are undocumented, and holds in a lock (.doclock/lock.tsv) a
fingerprint of each element's code and of its documentation, so that a change to the code that leaves
its documentation as it was marks the documentation dirty, until it is fixed or confirmed.

dotnet build tools/DocLock -c Release, then: dotnet &lt;its DocLock.dll&gt; &lt;command&gt; [options]

report               coverage per area, language and kind, to the console and .doclock/coverage.md
check                fails (exit 1) on undocumented, dirty or unlocked elements and broken references
update               records every documented element that is not dirty; dirty ones stay dirty
confirm &lt;part of id&gt; confirms the dirty elements whose id contains it ("\*" for all): the documentation
still holds for the changed code
list [area|path]     the undocumented, dirty and unlocked elements, file:line
refs                 the comments' references that name nothing that exists
wiki &lt;folder&gt;        the documentation as Markdown pages, one per file, with an index per area

What is left out, and why, is in Sources.Excluded.

### method `DocLock.Program.Main(string[])`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L33)

Runs one command on the repository the working folder lies in; 0 for success, 1 for a failed check, 2 for a
wrong call.

### method `DocLock.Program.Check(Scan,Lock)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L77)

The check: counts, the first offenders of each kind, and 1 where anything is undocumented, dirty, unlocked,
stale or broken.

### method `DocLock.Program.List(Scan,Lock,string)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L98)

The elements that need attention, under a path prefix or in an area, one per line: file:line, state, kind,
name.

### class `DocLock.Sources`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L111)

Which files are this project's code.

### field `DocLock.Sources.Excluded`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L117)

Left out: code of others that is vendored or adapted with its own documentation (the proxy's
headers of AMD, NVIDIA, Intel and Microsoft; AMD's FidelityFX shaders and FSR3Unity's port of
them), copies (the test player's linked sources, which the build copies from src), what Unity or
the build generates, and the documentation itself.

### field `DocLock.Sources.Extensions`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L135)

The source files scanned, by extension.

### method `DocLock.Sources.Browse(string)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L139)

Where a file of the repository is shown on GitHub: the origin's address with blob/main/, or null where
the origin is not GitHub's.

### method `DocLock.Sources.Root`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L153)

The repository's root: the working folder or the first folder above it with a .git.

### method `DocLock.Sources.Files(string)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L161)

The repository's files as git knows them, tracked or new and not ignored.

### class `DocLock.Scan`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L190)

Every element of the code, and the references in their documentation that name nothing.

### field `DocLock.Scan.Elements`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L193)

Every element found, in file order; by id; the broken references; the files scanned.

### field `DocLock.Scan.ById`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L194)

(with the comment of the run above)

### field `DocLock.Scan.BrokenReferences`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L195)

(with the comment of the run above)

### field `DocLock.Scan.Files`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L196)

(with the comment of the run above)

### method `DocLock.Scan.Run(string)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L200)

Scans every source file, shares documentation across partial types and C++ declarations, numbers ids that
come twice, and checks the references.

### method `DocLock.Scan.ShareDeclarations(List<Element>)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L248)

A C++ function documented at its declaration or at its definition is documented at both.

### method `DocLock.Scan.Last(string,int)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L259)

The last parts of a qualified name: a definition outside its namespace block names fewer of them.

### class `DocLock.References`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L268)

The references a comment makes that can be checked: a path of this repository, a command line switch
of the probes and tools, a member of one of our C# types (Type.Member).

### field `DocLock.References.RepoPath`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L271)

A path of this repository, a probe or tool switch, and Type.Member in a comment.

### field `DocLock.References.Switch`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L272)

(with the comment of the run above)

### field `DocLock.References.Member`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L273)

(with the comment of the run above)

### field `DocLock.References.QuotedSwitch`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L276)

The switches as the code reads them: in quotes.

### method `DocLock.References.Check(Scan,CSharpIndex,HashSet<string>,string)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L279)

Every element's documentation searched for paths, switches and members that do not exist.

