# tests/ReDefinition.Tests/AmpereOptionsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs)

### class `ReDefinition.Tests.AmpereOptionsTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L11)

The choices of dlssg\_for\_sm86's dlssg\_sm86.ini as the settings window reads and writes
them (AmpereOptions): a file laid out like the package's, with its comments.

### field `ReDefinition.Tests.AmpereOptionsTests.folder`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L15)

The test's folder and the ini in it.

### field `ReDefinition.Tests.AmpereOptionsTests.ini`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L16)

(with the comment of the run above)

### constant `ReDefinition.Tests.AmpereOptionsTests.Package`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L19)

dlssg\_sm86.ini as the package ships it, with comments and a value written in one.

### method `ReDefinition.Tests.AmpereOptionsTests.MakeFolder`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L41)

A fresh folder with the package's ini in it, for each test.

### method `ReDefinition.Tests.AmpereOptionsTests.RemoveFolder`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L51)

Deletes the test's folder and everything in it.

### method `ReDefinition.Tests.AmpereOptionsTests.AValueIsReadFromItsSection`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L58)

A value is read from its own section, the comments' look-alikes not counted.

### method `ReDefinition.Tests.AmpereOptionsTests.AKeyTheFileLacksReadsAsItsDefault`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L67)

A key the file does not have reads as its default; a missing file reads as nothing.

### method `ReDefinition.Tests.AmpereOptionsTests.AValueIsReplacedWhereItStandsAndTheRestOfTheFileIsKept`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L76)

A value is replaced where it stands, every other byte of the file kept.

### method `ReDefinition.Tests.AmpereOptionsTests.AKeyIsAddedAtTheEndOfItsSection`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L87)

A key the file does not have is added at the end of its section.

### method `ReDefinition.Tests.AmpereOptionsTests.ASectionTheFileLacksIsAddedAtTheEnd`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L98)

A section the file does not have is added at its end with the key.

### method `ReDefinition.Tests.AmpereOptionsTests.TheEncodingAndTheBomAreKept`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L110)

A write keeps the file's UTF-8 with its byte order mark, written once, and the text beside the value.

### method `ReDefinition.Tests.AmpereOptionsTests.AWriteThatChangesNothingLeavesTheFileAlone`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L125)

A write of the value already there leaves the file as it is, its time included.

### method `ReDefinition.Tests.AmpereOptionsTests.AFileThatCannotBeReadIsNotWritten`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L134)

A file that does not exist is not written, and is not made.

### method `ReDefinition.Tests.AmpereOptionsTests.Reinstall(string,System.Collections.Generic.Dictionary<AmpereOptions.Option,string>)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L143)

A game folder with the release zip's files as the package ships them (Package as its
ini), installed over whatever the folder holds.

### method `ReDefinition.Tests.AmpereOptionsTests.AFirstInstallRaisesTheFactoryCeilingAndPreset`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L168)

A first install, with no ini before, raises the factory's multiplier ceiling and preset to ReDefinition's.

### method `ReDefinition.Tests.AmpereOptionsTests.AReinstallKeepsThePlayersChoices`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L182)

A reinstall keeps every choice the player made, and the old ini is kept next to it.

### method `ReDefinition.Tests.AmpereOptionsTests.AReinstallKeepsAChoiceThatEqualsTheFactoryValue`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L205)

A choice the player made that equals the factory value is kept too, not raised over.

### method `ReDefinition.Tests.AmpereOptionsTests.AKeyTheOldIniLackedStaysTheFactorys`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L223)

A key the old ini did not have takes the factory value of the new one, not the raised one.

### method `ReDefinition.Tests.AmpereOptionsTests.TheLabelsAndValuesPairUpAndTheDefaultIsAmongThem`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmpereOptionsTests.cs#L239)

Each option's labels and values pair up, its default is one of its values, and its tooltip's lines
fit KSP's tooltip once wrapped.

