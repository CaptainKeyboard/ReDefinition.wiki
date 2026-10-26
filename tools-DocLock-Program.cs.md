# tools/DocLock/Program.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs)

## class `DocLock.Program`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L26)

The developer documentation's check. The documentation of this project's code is in the code: a comment
directly above every element (or after it on its line, or above the run of fields it stands in). This
tool finds every element and says which are undocumented. It holds in a lock (.doclock/lock.tsv) a
fingerprint of each element's code and of its documentation. A change to the code that leaves
its documentation as it was marks the documentation dirty, until it is fixed or confirmed.

The command report, the default, writes the coverage per area, language and kind to the console and
.doclock/coverage.md. The command lint-baseline accepts the findings of the comments as they stand
(.doclock/lint-baseline.tsv). The command wiki &lt;folder&gt; writes the documentation as Markdown pages, one
per file, with an index per area. Main describes update, confirm and refs, and the methods Check, List and
LintReport describe check, list and lint. What is left out, and why, is in Sources.Excluded.

Build and run it as:

dotnet build tools/DocLock -c Release, then: dotnet &lt;its DocLock.dll&gt; &lt;command&gt; [options]

### method `DocLock.Program.Main(string[])`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L33)

Runs one command on the repository the working folder lies in; 0 for success, 1 for a failed check, 2 for a
wrong call. The command update records every documented element that is not dirty, and dirty ones stay
dirty. The command confirm &lt;part of id&gt; confirms the dirty elements whose id contains it ("\*" for all),
because the documentation still holds for the changed code. The command refs prints the comments'
references that name nothing that exists.

### method `DocLock.Program.Check(string,Scan,Lock)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L87)

The command check: counts, the first offenders of each kind, and exit code 1 where anything is undocumented,
dirty, unlocked, stale, broken or a new lint finding.

### method `DocLock.Program.Sample(string,Scan,string[])`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L112)

A random sample of documented elements for a review, one per line: file:line, kind, name. The arguments are the
count, the seed, and the first commit to compare with: half the sample comes from the files changed since that
commit, where the comments were rewritten, and half from the other files.

### method `DocLock.Program.LintReport(Scan,Lock,string)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L136)

The command lint [rule]: the comments the contract finds fault with, the count per rule and, given a rule, each
of its findings with the file and line.

### method `DocLock.Program.List(Scan,Lock,string)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L152)

The command list [area|path]: the undocumented, dirty and unlocked elements, under a path prefix or in an
area, one per line: file:line, state, kind, name.

## class `DocLock.Sources`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L165)

Which files are this project's code.

### field `DocLock.Sources.Excluded`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L171)

Left out is code of others that is vendored or adapted with its own documentation (the proxy's
headers of AMD, NVIDIA, Intel and Microsoft; AMD's FidelityFX shaders and FSR3Unity's port of
them). Also left out are copies (the test player's linked sources, which the build copies from src),
what Unity or the build generates, and the documentation itself.

### field `DocLock.Sources.Extensions`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L189)

The source files scanned, by extension.

### method `DocLock.Sources.Browse(string)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L193)

Where a file of the repository is shown on GitHub: the origin's address with blob/main/, or null where
the origin is not GitHub's.

### method `DocLock.Sources.Root`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L207)

The repository's root: the working folder or the first folder above it with a .git.

### method `DocLock.Sources.Files(string)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L215)

The repository's files as git knows them, tracked or new and not ignored.

## class `DocLock.Scan`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L244)

Every element of the code, and the references in their documentation that name nothing.

### field `DocLock.Scan.Elements`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L247)

Every element found, in file order; by id; the broken references; the files scanned.

### field `DocLock.Scan.ById`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L248)

(with the comment of the run above)

### field `DocLock.Scan.BrokenReferences`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L249)

(with the comment of the run above)

### field `DocLock.Scan.Files`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L250)

(with the comment of the run above)

### method `DocLock.Scan.Run(string)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L254)

Scans every source file, shares documentation across partial types and C++ declarations, numbers ids that
come twice, and checks the references.

### method `DocLock.Scan.ShareDeclarations(List<Element>)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L304)

A C++ function documented at its declaration or at its definition is documented at both.

### method `DocLock.Scan.Last(string,int)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L315)

The last parts of a qualified name: a definition outside its namespace block names fewer of them.

## class `DocLock.References`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L324)

The references a comment makes that can be checked: a path of this repository, a command line switch
of the probes and tools, a member of one of our C# types (Type.Member).

### field `DocLock.References.RepoPath`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L327)

A path of this repository, a probe or tool switch, and Type.Member in a comment.

### field `DocLock.References.Switch`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L328)

(with the comment of the run above)

### field `DocLock.References.Member`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L329)

(with the comment of the run above)

### field `DocLock.References.QuotedSwitch`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L332)

The switches as the code reads them: in quotes.

### method `DocLock.References.Check(Scan,CSharpIndex,HashSet<string>,string)`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Program.cs#L335)

Every element's documentation searched for paths, switches and members that do not exist.

