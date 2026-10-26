# src/Window/TechniqueFiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TechniqueFiles.cs)

### class `ReDefinition.Window.TechniqueFiles`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TechniqueFiles.cs#L13)

What choosing a technique whose files are missing does: it opens, one after the other, the steps for the
RTX 30 package, the download of NVIDIA's files, the download of Intel's, the steps for AMD's DLL -- and
chooses the technique only once they are in place. A dialog the player cancels leaves the choice
as it was.

### constant `ReDefinition.Window.TechniqueFiles.AmdReleasesUrl`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TechniqueFiles.cs#L16)

The release page of AMD's FidelityFX SDK, where its signed DLL is.

### method `ReDefinition.Window.TechniqueFiles.For(TechniqueAvailability.Needs)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TechniqueFiles.cs#L19)

Null where nothing is missing.

### method `ReDefinition.Window.TechniqueFiles.Next(TechniqueAvailability.Needs,Action)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TechniqueFiles.cs#L44)

Opens the next step that is still missing -- the package, NVIDIA's files, Intel's files, AMD's DLL -- each one's
answer leading to the next; the continuation once nothing is left.

### method `ReDefinition.Window.TechniqueFiles.ShowAmdDll`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TechniqueFiles.cs#L82)

Says where AMD's DLL comes from and where it goes, with a link to the release page.

