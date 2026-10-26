# tests/ReDefinition.Tests/AmperePackageTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs)

### class `ReDefinition.Tests.AmperePackageTests`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L12)

dlssg\_for\_sm86's release zip as the install finds and takes it apart
(AmperePackage): a zip made here the way the project's release is laid out.

### field `ReDefinition.Tests.AmperePackageTests.folder`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L16)

The folder the test's zips and game folders stand in.

### method `ReDefinition.Tests.AmperePackageTests.MakeFolder`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L19)

A fresh folder of the test's own in the temporary folder.

### method `ReDefinition.Tests.AmperePackageTests.RemoveFolder`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L27)

Deletes the test's folder and everything in it.

### method `ReDefinition.Tests.AmperePackageTests.MakeZip(string,string[])`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L34)

A zip of that name with the entries given, compressed as usual.

### method `ReDefinition.Tests.AmperePackageTests.MakeZip(string,CompressionLevel,string[])`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L41)

A zip of that name in the test's folder holding each entry as the text "content of &lt;entry&gt;", compressed
as given.

### field `ReDefinition.Tests.AmperePackageTests.Release`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L56)

The files of the project's release zip, as it lays them out.

### method `ReDefinition.Tests.AmperePackageTests.TheProxyItsIniAndFolderAreTakenWithoutSuperResolution`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L65)

From the release the package takes the proxy version.dll, its ini, the files of its folder and the
licences moved into it; not the readme, the docs, the alternative dxgi.dll nor super resolution.

### method `ReDefinition.Tests.AmperePackageTests.TheSuperResolutionFilesAreTakenOnTheirOwn`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L82)

The super resolution part takes only its two files, installed on their own and not as the package.

### method `ReDefinition.Tests.AmperePackageTests.AZipWithoutTheSuperResolutionKernelsIsRefusedForThem`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L107)

A zip without the super resolution kernels is refused for that part, naming the file, and nothing is
placed.

### method `ReDefinition.Tests.AmperePackageTests.TheInstallPlacesEveryFileAsTheZipHoldsIt`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L122)

The install places the package's eight files as the zip holds them, the licences in the package's
folder, and leaves neither the super resolution files, the readme nor a file of its own behind.

### method `ReDefinition.Tests.AmperePackageTests.AFileAlreadyThereIsKeptAsOld`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L140)

A file the install replaces is kept next to it as .old.

### method `ReDefinition.Tests.AmperePackageTests.AZipWithoutTheRuntimeIsRefusedAndNothingIsPlaced`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L155)

A zip without the frame generation runtime is refused naming it, and nothing is placed.

### method `ReDefinition.Tests.AmperePackageTests.ADamagedFileIsRefusedAndNothingIsPlaced`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L169)

A file whose checksum no longer matches its content is refused, and no file is placed.

### method `ReDefinition.Tests.AmperePackageTests.TheNewestReleaseZipIsFound`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L189)

Of the release zips in a folder the newest is found, and a zip of another name is not taken.

### method `ReDefinition.Tests.AmperePackageTests.IndexOf(byte[],byte[])`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L201)

Where the needle first stands in the haystack, or -1.

