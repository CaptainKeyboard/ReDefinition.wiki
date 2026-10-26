# src/Bridges/AmpereOptions.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs)

### class `ReDefinition.Bridges.AmpereOptions`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L14)

The choices of dlssg\_for\_sm86's dlssg\_sm86.ini (AmperePackage) the settings window
offers, and the editing of that file in place: its comments, which are the
project's own instructions, stay as they are. The file is read by the package's
version.dll when KSP starts, so a change takes effect after a restart.

Everything here is free of Unity, for the tests (AmpereOptionsTests).

### class `ReDefinition.Bridges.AmpereOptions.Option`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L17)

One key of the ini the window offers as a row.

### field `ReDefinition.Bridges.AmpereOptions.Option.Section`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L20)

The [section] it stands in and its key, both matched without regard to case.

### field `ReDefinition.Bridges.AmpereOptions.Option.Key`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmpereOptions.Option.Values`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L24)

The values the file takes, in the order the window steps through them, with the
labels it shows for them.

### field `ReDefinition.Bridges.AmpereOptions.Option.Labels`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmpereOptions.Option.Default`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L27)

What the package does without the key (its factory ini).

### field `ReDefinition.Bridges.AmpereOptions.Option.Title`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmpereOptions.Option.Tooltip`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmpereOptions.Preset`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L35)

[DLSSG] Preset, [FrameGeneration] MaxGeneratedFrames, [SuperResolution] Mode and
[Logging] FrameTiming of dlssg\_for\_sm86 0.4.0 (its INSTALL.en.md and the comments
in its dlssg\_sm86.ini).

### field `ReDefinition.Bridges.AmpereOptions.MaxGeneratedFrames`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L47)

The most frames the package generates per rendered frame: 1 to 5, shown as 2X to 6X.

### constant `ReDefinition.Bridges.AmpereOptions.InstalledCeiling`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L63)

What an install sets the ceiling to: the most the package's runtime supports (6X, five
generated frames), so that the row's choice has room; the cost is in the frames shown.

### constant `ReDefinition.Bridges.AmpereOptions.FactoryCeiling`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L65)

The ceiling the package's own ini has.

### constant `ReDefinition.Bridges.AmpereOptions.FactoryPreset`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L69)

The preset an install sets where the package's ini has its own, Auto: C, which measured
+4 to 8 percent frame rate and less latency with the HUD and the scene unchanged
(docs/development/benchmarks.md, tools/hud\_probe.py).

### constant `ReDefinition.Bridges.AmpereOptions.InstalledPreset`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmpereOptions.SuperResolution`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L73)

Whether the package's INT8 kernels run DLSS's presets L and M.

### field `ReDefinition.Bridges.AmpereOptions.FrameTiming`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L89)

Whether the package logs the GPU time of each frame generation evaluate.

### field `ReDefinition.Bridges.AmpereOptions.All`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L103)

Every option, in the order the window shows them and Snapshot takes them.

### method `ReDefinition.Bridges.AmpereOptions.Read(string,Option)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L107)

The file's value for the option, or the option's default where the file, the
section or the key is not there. Null for a file that cannot be read.

### method `ReDefinition.Bridges.AmpereOptions.Snapshot(string)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L116)

The values the file at path sets explicitly for the options the window manages, taken
before an install replaces the file. Null where there is no file: a first install.

### method `ReDefinition.Bridges.AmpereOptions.AfterInstall(string,Dictionary<Option,string>)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L135)

The ini after an install placed the package's factory file. A first install (no
snapshot) raises the factory's ceiling and preset to the install defaults; a value the
player set stays. A reinstall puts the player's values from before back, so that
neither a chosen preset nor a lowered ceiling is lost to the factory file, nor
mistaken for it.

### method `ReDefinition.Bridges.AmpereOptions.IndexOf(Option,string)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L149)

The index of the option's value in Values, or of its default where the file holds
none of them.

### method `ReDefinition.Bridges.AmpereOptions.Write(string,Option,string)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L160)

The option set to the value in the file, the rest of the file as it was: the
key's line where there is one in its section, else a line at the section's end,
else the section at the end of the file. Returns false for a file that cannot be
read or written.

### method `ReDefinition.Bridges.AmpereOptions.ReadText(string,bool)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L180)

The file's text without its UTF-8 byte order mark, and whether it had one; null for a file that cannot
be read.

### struct `ReDefinition.Bridges.AmpereOptions.Span`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L196)

A line of the text: where it starts and where the next one does.

### field `ReDefinition.Bridges.AmpereOptions.Span.Start`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L199)

The index of the line's first character, and of the first after its line end.

### field `ReDefinition.Bridges.AmpereOptions.Span.End`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L200)

(with the comment of the run above)

### method `ReDefinition.Bridges.AmpereOptions.Lines(string)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L205)

The lines of the text with their ends: each line's start and the start of the
next, so that a replaced line keeps its own ending.

### method `ReDefinition.Bridges.AmpereOptions.Content(string,Span)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L220)

The line's text without its ending.

### method `ReDefinition.Bridges.AmpereOptions.IsSection(string,string)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L226)

Whether the line is a [section], and its name trimmed.

### method `ReDefinition.Bridges.AmpereOptions.IsKey(string,string,string)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L236)

key=value of an uncommented line; the value trimmed.

### method `ReDefinition.Bridges.AmpereOptions.Find(string,string,string)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L249)

The key's value in the section, the last where the section has it twice; null where it has none.

### method `ReDefinition.Bridges.AmpereOptions.Set(string,string,string,string)`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmpereOptions.cs#L272)

The text with the key set to the value: its last line in the section where there is one, else a new
line after the section's last content, else the section at the end of the text. Line endings as the
text has them.

