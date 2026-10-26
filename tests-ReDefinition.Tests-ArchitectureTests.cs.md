# tests/ReDefinition.Tests/ArchitectureTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs)

## class `ReDefinition.Tests.ArchitectureTests`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L19)

The layering of src/: which area may use which other, as the usings between areas say. An area is a
folder of src (the files directly in src are "(root)"); its namespace is ReDefinition.&lt;Area&gt;. The table
below is the current truth, read from the code. A using that is not in it fails the test, and so does
a table entry the code no longer needs. So the table only ever shrinks or grows by a decision made here.

Core uses nothing; Proxy and Scaling use only Core. Settings, Vendor and Ui sit just above, and Window,
Modules, Upscaler and Raytracing form the large middle, which use each other in places. Hud, Engineer,
Menu, Scenery, Dashboard, Diagnostics and Probe are the features on top. The edges that run against that
order (Modules naming Hud, Dashboard, Scenery and Probe; Raytracing, Upscaler and Menu naming Probe for
its markers and switches; Ui and Settings naming Upscaler and Raytracing) are the ones to remove first.

### field `ReDefinition.Tests.ArchitectureTests.Allowed`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L23)

Each area and the areas it uses, space-separated.

### method `ReDefinition.Tests.ArchitectureTests.EveryDependencyBetweenAreasIsInTheTable`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L48)

Every using of another area's namespace in a file of an area is an edge the table allows.

### method `ReDefinition.Tests.ArchitectureTests.NoEdgeInTheTableIsGone`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L62)

The table lists only edges that exist, so that removing a dependency is kept.

### method `ReDefinition.Tests.ArchitectureTests.Edges`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L74)

The edges found: (area, used area) and one file that makes it.

### method `ReDefinition.Tests.ArchitectureTests.AddEdge(Dictionary<System.Tuple<string,string>,string>,string,string,string)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L103)

Records that the area uses another, with the first file that shows it; an area's own name is no edge.

### method `ReDefinition.Tests.ArchitectureTests.Root`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs#L110)

The first folder above the working folder that holds src/ReDefinition.csproj.

