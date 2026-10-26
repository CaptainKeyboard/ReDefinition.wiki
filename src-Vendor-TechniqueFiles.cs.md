# src/Vendor/TechniqueFiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs)

## class `ReDefinition.Vendor.TechniqueFiles`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs#L14)

What choosing a technique whose files are missing does. It opens, one after the other, the steps for the
RTX 30 package, the download of NVIDIA's files, the download of Intel's, and the steps for AMD's DLL.
It chooses the technique only once they are in place. A dialog the player cancels leaves the choice
as it was.

### constant `ReDefinition.Vendor.TechniqueFiles.AmdReleasesUrl`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs#L17)

The release page of AMD's FidelityFX SDK, where its signed DLL is.

### method `ReDefinition.Vendor.TechniqueFiles.For(TechniqueAvailability.Needs)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs#L20)

Null where nothing is missing.

### method `ReDefinition.Vendor.TechniqueFiles.Next(TechniqueAvailability.Needs,Action)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs#L45)

Opens the next step that is still missing -- the package, NVIDIA's files, Intel's files, AMD's DLL -- each one's
answer leading to the next; the continuation once nothing is left.

### method `ReDefinition.Vendor.TechniqueFiles.ShowAmdDll`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/TechniqueFiles.cs#L83)

Says where AMD's DLL comes from and where it goes, with a link to the release page.

