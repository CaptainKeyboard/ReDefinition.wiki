# tools/DocLock/WikiSite.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs)

## class `DocLock.WikiSite`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L15)

The wiki as a site and not a dump. It has a Home that says where to start, a sidebar and a footer.
Each hand-written developer page of docs/development is a page, and each area and file has a page made
from the comments. The indexes are the answers that the code gives by itself: entry points, hooks,
assumptions about other mods, switches, ini keys, exports, types and dependencies.

### field `DocLock.WikiSite.root`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L18)

The repository's root, its files as git knows them, the elements, the lock, and the address of a file on GitHub.

### field `DocLock.WikiSite.scan`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L19)

(with the comment of the run above)

### field `DocLock.WikiSite.lockFile`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L20)

(with the comment of the run above)

### field `DocLock.WikiSite.blob`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L21)

(with the comment of the run above)

### field `DocLock.WikiSite.tree`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L22)

(with the comment of the run above)

### field `DocLock.WikiSite.folder`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L23)

(with the comment of the run above)

### field `DocLock.WikiSite.hand`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L26)

The hand-written pages under docs/development that go into the wiki, by file stem.

### field `DocLock.WikiSite.titles`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L29)

The headings of the hand-written pages, by page name, for the sidebar.

### field `DocLock.WikiSite.written`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L32)

The pages written, by name, with the lines the sidebar and the footer need.

### constructor `DocLock.WikiSite.WikiSite(string,string,Scan,Lock,string)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L35)

Prepares the site for the folder; nothing is written before Write.

### method `DocLock.WikiSite.Write`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L46)

Writes every page into the folder.

### method `DocLock.WikiSite.ReadHandPages`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L62)

The hand-written developer pages of docs/development that go into the wiki. The page for writing pages and the
older explanations stay out. Home comes from start-here.md.

### method `DocLock.WikiSite.WriteHandPages`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L82)

Each hand-written page as a wiki page, its links turned into wiki links and its file paths into links
to the repository.

### method `DocLock.WikiSite.Title(string)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L92)

The page name of a file stem: words with capitals, as the wiki lists them (flow-frame becomes Flow-frame).

### method `DocLock.WikiSite.Convert(string,string)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L99)

Page text turned for the wiki: a relative link to another page becomes the page's name, a link to
another file of the repository a link to GitHub, and a path in code font a link to the file.

### method `DocLock.WikiSite.Repo(string)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L125)

The address of a repository path on GitHub: a folder under tree, a file under blob.

### method `DocLock.WikiSite.Page(string)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L132)

A page name for a path: slashes and spaces as dashes, which wiki links take.

### method `DocLock.WikiSite.Save(string,string)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L135)

Writes a page and remembers its name.

### method `DocLock.WikiSite.Escape(string)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L144)

A comment's text for Markdown: its underscores, stars and angle brackets as written, not as markup.

### method `DocLock.WikiSite.First(string)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L150)

The first sentence of a comment.

### method `DocLock.WikiSite.IsType(Element)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L158)

Whether the element is a type (or the like) that a file page lists first.

### method `DocLock.WikiSite.WriteAreaAndFilePages`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L165)

One page per area (its files and the areas it uses) and per file (its elements with the comments).

### method `DocLock.WikiSite.Stem(string)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L199)

A file's name without its folders and extensions: HostStack.Tufx.cs is HostStack.

### method `DocLock.WikiSite.AreaLink(string)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L207)

A link to an area's page, by the area's name.

### method `DocLock.WikiSite.SaveFilePage(string,List<Element>)`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L213)

One file's page: its types with their members under them, the comments in full.

### method `DocLock.WikiSite.AppendElement(StringBuilder,Element,string)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L237)

An element's heading, link to its line, and comment.

### method `DocLock.WikiSite.AreaEdges`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L247)

The areas each area uses and is used by, from the usings and the qualified names of the C# sources.

### method `DocLock.WikiSite.WriteIndexes`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L276)

The indexes the code answers by itself.

### method `DocLock.WikiSite.Lines(string)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L292)

The source text of a file, with its lines.

### method `DocLock.WikiSite.EntryPoints`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L295)

Every KSPAddon class, by the scene it starts in.

### method `DocLock.WikiSite.Link(string,int)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L325)

A link to a source file, to a line of it when given.

### method `DocLock.WikiSite.HarmonyHooks`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L332)

Every place that installs a Harmony patch through HarmonyHooks.Install.

### method `DocLock.WikiSite.ForeignAssumptions`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L349)

The assumptions about other mods' code that the catalogue ForeignAssumptions holds.

### method `DocLock.WikiSite.Switches`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L366)

Every -redefinition switch the code reads, with where it is read.

### method `DocLock.WikiSite.IniKeys`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L392)

The keys of ReDefinitionProxy.ini with their defaults and comments.

### method `DocLock.WikiSite.Registrations`

[line 404](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L404)

The mod registrations under GameData/ReDefinition/Mods: one row per mod, with its settings counted.

### method `DocLock.WikiSite.Exports`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L418)

The functions the managed side calls in the proxy.

### method `DocLock.WikiSite.Types`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L429)

Every class, struct, interface and enum, alphabetically, with its area and first sentence.

### method `DocLock.WikiSite.Simple(string)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L440)

The last part of a qualified name.

### method `DocLock.WikiSite.Dependencies`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L447)

The areas and what each uses.

### method `DocLock.WikiSite.WriteHome`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L457)

Home: the start-here page, or a list when there is none.

### method `DocLock.WikiSite.WriteSidebar`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L467)

The sidebar every page shows: where to start, the flows, the how-tos, the indexes and the areas.

### field `DocLock.WikiSite.ReadingOrder`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L489)

The order of the pages the sidebar lists first: the flows in the order to read them.

### method `DocLock.WikiSite.Rank(string)`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L497)

A page's place in the reading order; the pages that are not in it come after, by name.

### method `DocLock.WikiSite.Section(StringBuilder,string,Func<string,bool>)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L504)

A sidebar section: a heading and a link to each page that fits.

### method `DocLock.WikiSite.WriteFooter`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L514)

The footer: where the pages come from and how much they cover.

### method `DocLock.WikiSite.Git(string)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/DocLock/WikiSite.cs#L524)

The output of a git command in the repository, or "" where git fails.

