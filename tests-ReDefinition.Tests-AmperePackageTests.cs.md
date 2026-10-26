# tests/ReDefinition.Tests/AmperePackageTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs)

## class `ReDefinition.Tests.AmperePackageTests`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L13)

dlssg\_for\_sm86's release zip as the install finds and takes it apart
(AmperePackage): a zip made here the way the project's release is laid out.

### field `ReDefinition.Tests.AmperePackageTests.folder`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L17)

The folder the test's zips and game folders stand in.

### method `ReDefinition.Tests.AmperePackageTests.MakeFolder`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L20)

A fresh folder of the test's own in the temporary folder.

### method `ReDefinition.Tests.AmperePackageTests.RemoveFolder`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L28)

Deletes the test's folder and everything in it.

### method `ReDefinition.Tests.AmperePackageTests.MakeZip(string,string[])`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L35)

A zip of that name with the entries given, compressed as usual.

### method `ReDefinition.Tests.AmperePackageTests.MakeZip(string,CompressionLevel,string[])`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L42)

A zip of that name in the test's folder holding each entry as the text "content of &lt;entry&gt;", compressed
as given.

### field `ReDefinition.Tests.AmperePackageTests.Release`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L57)

The files of the project's release zip, as it lays them out.

### method `ReDefinition.Tests.AmperePackageTests.TheProxyItsIniAndFolderAreTakenWithoutSuperResolution`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L66)

From the release the package takes the proxy version.dll, its ini, the files of its folder and the
licences moved into it; not the readme, the docs, the alternative dxgi.dll nor super resolution.

### method `ReDefinition.Tests.AmperePackageTests.TheSuperResolutionFilesAreTakenOnTheirOwn`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L83)

The super resolution part takes only its two files, installed on their own and not as the package.

### method `ReDefinition.Tests.AmperePackageTests.AZipWithoutTheSuperResolutionKernelsIsRefusedForThem`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L108)

A zip without the super resolution kernels is refused for that part, naming the file, and nothing is
placed.

### method `ReDefinition.Tests.AmperePackageTests.TheInstallPlacesEveryFileAsTheZipHoldsIt`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L123)

The install places the package's eight files as the zip holds them, the licences in the package's
folder, and leaves neither the super resolution files, the readme nor a file of its own behind.

### method `ReDefinition.Tests.AmperePackageTests.AFileAlreadyThereIsKeptAsOld`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L141)

A file the install replaces is kept next to it as .old.

### method `ReDefinition.Tests.AmperePackageTests.AZipWithoutTheRuntimeIsRefusedAndNothingIsPlaced`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L156)

A zip without the frame generation runtime is refused naming it, and nothing is placed.

### method `ReDefinition.Tests.AmperePackageTests.ADamagedFileIsRefusedAndNothingIsPlaced`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L170)

A file whose checksum no longer matches its content is refused, and no file is placed.

### method `ReDefinition.Tests.AmperePackageTests.TheNewestReleaseZipIsFound`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L190)

Of the release zips in a folder the newest is found, and a zip of another name is not taken.

### method `ReDefinition.Tests.AmperePackageTests.IndexOf(byte[],byte[])`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AmperePackageTests.cs#L202)

Where the needle first stands in the haystack, or -1.

