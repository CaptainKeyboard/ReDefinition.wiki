# src/Upscaler/TechniqueAvailability.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs)

### class `ReDefinition.Upscaler.TechniqueAvailability`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L14)

Which techniques of the upscaler row and the frame generation row the card and the proxy can run, and
which of those still wait for files. A button the card or the proxy rules out is greyed out, its
tooltip saying why. A button for a technique the card can run is lit even where its files are
missing: choosing it opens the download or the steps for them (TechniqueFiles), and only once they
are in place is the technique chosen.

### enum `ReDefinition.Upscaler.TechniqueAvailability.Needs`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L17)

What a technique waits for.

### enum member `ReDefinition.Upscaler.TechniqueAvailability.Needs.None`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L21)

Nothing: the technique can be chosen at once.

### enum member `ReDefinition.Upscaler.TechniqueAvailability.Needs.NvidiaFiles`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L23)

NVIDIA's DLLs (DLSS, Streamline), from NVIDIA's download.

### enum member `ReDefinition.Upscaler.TechniqueAvailability.Needs.IntelFiles`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L25)

Intel's XeSS DLLs, from Intel's download.

### enum member `ReDefinition.Upscaler.TechniqueAvailability.Needs.AmdDll`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L27)

AMD's upscaler DLL, which the player places in its folder.

### enum member `ReDefinition.Upscaler.TechniqueAvailability.Needs.AmperePackage`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L29)

The dlssg\_for\_sm86 package that runs DLSS frame generation on an RTX 30 or 20.

### struct `ReDefinition.Upscaler.TechniqueAvailability.Facts`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L33)

What the reasons rest on.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.Gpu`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L36)

The class of the graphics card KSP renders on.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.ProxyPresent`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L38)

The proxy is there; its DLSS; a frame generation swapchain of it presents now.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.DlssOffered`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.CanGenerate`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.AmdOffered`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.XessOffered`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.AmdDllMissing`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L44)

AMD's upscaler DLL and Intel's libxess.dll are not where the proxy loads them from.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.XessDllMissing`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.DlssFileMissing`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L47)

NVIDIA's nvngx\_dlss.dll, and Streamline's files with the DLSS-G library, are missing.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.StreamlineMissing`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.AmperePackage`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L50)

The package for an RTX 30 or 20 is in place.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.XessFgMissing`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L52)

Intel's libxess\_fg.dll and libxell.dll are missing.

### field `ReDefinition.Upscaler.TechniqueAvailability.Facts.AmdFgDllMissing`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L54)

AMD's frame generation runtime, which comes with ReDefinition, is not next to KSP\_x64.exe.

### constant `ReDefinition.Upscaler.TechniqueAvailability.NotThisCard`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L58)

Why a technique the card cannot run is greyed out: the button's own tooltip says which cards run it.

### field `ReDefinition.Upscaler.TechniqueAvailability.facts`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L61)

The facts last gathered and when (realtimeSinceStartup), for Current to answer from within a second.

### field `ReDefinition.Upscaler.TechniqueAvailability.askedAt`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L62)

(with the comment of the run above)

### method `ReDefinition.Upscaler.TechniqueAvailability.Current`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L65)

Asked once a second: the rows ask in every frame, and the files are on disk.

### method `ReDefinition.Upscaler.TechniqueAvailability.Upscaler(string,Facts)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L105)

Null where the card and the proxy can run the upscaler row's choice; why not otherwise.

### method `ReDefinition.Upscaler.TechniqueAvailability.UpscalerNeeds(string,Facts)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L124)

What a choice the card can run still waits for; choosing it opens the way to it.

### method `ReDefinition.Upscaler.TechniqueAvailability.FrameGeneration(string,Facts)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L136)

Null where the card and the proxy can run the frame generation row's choice; why not otherwise.

### method `ReDefinition.Upscaler.TechniqueAvailability.Ready(string,Facts)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L166)

A frame generation technique that runs here with nothing to fetch: not greyed out, nothing missing.

### method `ReDefinition.Upscaler.TechniqueAvailability.FrameGenerationNeeds(string,Facts)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L173)

What a frame generation choice the card can run still waits for: the RTX 30/20 package and NVIDIA's
files for DLSS, Intel's files for XeSS; FSR 3's runtime comes with ReDefinition.

### method `ReDefinition.Upscaler.TechniqueAvailability.Step(string,string,FrameGenerationChoice.Limits)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TechniqueAvailability.cs#L193)

Null where the multiplier can run with the technique chosen; why not otherwise. The technique
that runs is known to the proxy (limits); one chosen but not running yet is judged by what it
does everywhere.

