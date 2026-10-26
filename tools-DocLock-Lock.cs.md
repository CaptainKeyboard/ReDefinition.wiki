# tools/DocLock/Lock.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs)

### class `DocLock.Lock`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L13)

The lock: per element the fingerprints of its code and of its documentation when they were last
recorded, one line each (id, code, documentation), sorted. An element is dirty when its code's
fingerprint differs from the lock's and its documentation's does not: the code changed under
documentation that nobody looked at since.

### field `DocLock.Lock.entries`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L16)

Per element id, the fingerprints of its code and documentation as last recorded.

### property `DocLock.Lock.Ids`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L19)

The ids the lock holds, for the elements gone from the code.

### method `DocLock.Lock.PathOf(string)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L22)

Where the lock lies in the repository: .doclock/lock.tsv.

### method `DocLock.Lock.Load(string)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L25)

The lock as written, or an empty one where there is none yet.

### method `DocLock.Lock.Holds(Element)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L40)

Whether the lock holds the element as it is now, code and documentation.

### method `DocLock.Lock.IsDirty(Element)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L43)

Whether the element is dirty: its code changed since it was recorded, its documentation not.

### method `DocLock.Lock.Update(string,Scan,Lock)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L47)

Every documented element that is not dirty as it is now: new ones, and those whose documentation was
edited with their code. Gone ones leave the lock.

### method `DocLock.Lock.Confirm(string,Scan,Lock,string)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L73)

The dirty elements whose id contains the part (or all, for "\*") recorded as they are now: their
documentation was looked at and still holds.

### method `DocLock.Lock.Save(string)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L88)

The lock written back, sorted by id, with a header line.

### class `DocLock.Report`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L102)

The coverage: per area, language and kind, how many elements there are, how many are documented, how
many of those are dirty; and the broken references.

### method `DocLock.Report.Write(string,Scan,Lock)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L105)

The coverage tables to the console and to .doclock/coverage.md.

### method `DocLock.Report.Totals(StringBuilder,string,IEnumerable<IGrouping<string,Element>>,Lock)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L123)

One table: per group its elements, how many are documented, the share, and how many of those are dirty.

### class `DocLock.Wiki`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L141)

The documentation as Markdown pages for a wiki: Home with the areas, a page per area with its files,
a page per file with each element, its kind, line and documentation.

### method `DocLock.Wiki.Write(string,Scan,Lock,string)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L144)

The pages into the folder: Home, one page per area, one per file.

### method `DocLock.Wiki.Escape(string)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L182)

A comment's text for Markdown: its underscores, stars and angle brackets as written, not as markup.

### method `DocLock.Wiki.Page(string)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L188)

A page name for a path: slashes and spaces as dashes, which wiki links take.

### method `DocLock.Wiki.FirstSentence(string)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/Lock.cs#L191)

The first sentence of a documentation, for the area pages' file list.

