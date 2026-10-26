# src/Window/AmpereFrameGeneration.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs)

### class `ReDefinition.Window.AmpereFrameGeneration`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L19)

DLSS frame generation on GeForce RTX 30 and RTX 20 through sdli1995's
dlssg\_for\_sm86 (AmperePackage), which ReDefinition neither ships nor downloads:
offered in the settings window on those GPUs, as NvidiaDownloader offers NVIDIA's
files. Its dialog says where to get the release zip and where to put it; the
install takes the files out of the zip on a thread of its own. The package runs
from KSP's next start on.

### property `ReDefinition.Window.AmpereFrameGeneration.Running`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L22)

Whether an install from the zip is under way: a second one is not started meanwhile.

### property `ReDefinition.Window.AmpereFrameGeneration.InstalledNow`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L26)

Installed this session: until KSP is restarted, frame generation does not run
from it.

### field `ReDefinition.Window.AmpereFrameGeneration.status`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L29)

The install's progress or outcome; null before one.

### property `ReDefinition.Window.AmpereFrameGeneration.Status`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L32)

What the settings row says: the install's progress or outcome, null before one.

### method `ReDefinition.Window.AmpereFrameGeneration.Offered`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L39)

Whether the row stands: on an RTX GPU without DLSS frame generation of its own,
or with the package in place -- which then answers NVAPI with a newer GPU.

### field `ReDefinition.Window.AmpereFrameGeneration.installed`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L49)

Looked at at most once a second, as the zip: the row asks every frame.

### field `ReDefinition.Window.AmpereFrameGeneration.installedLookedAt`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L50)

(with the comment of the run above)

### method `ReDefinition.Window.AmpereFrameGeneration.Installed`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L53)

Whether the package's files are next to KSP\_x64.exe.

### field `ReDefinition.Window.AmpereFrameGeneration.superResolutionInstalled`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L70)

The super-resolution files of the package (AmperePackage.Part.SuperResolution),
looked at as often as the package.

### field `ReDefinition.Window.AmpereFrameGeneration.superResolutionLookedAt`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L71)

(with the comment of the run above)

### method `ReDefinition.Window.AmpereFrameGeneration.SuperResolutionInstalled`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L74)

Whether the package's super-resolution files are in place.

### field `ReDefinition.Window.AmpereFrameGeneration.optionValues`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L92)

The package's ini choices (AmpereOptions) as the file holds them, read at most once
a second and again after the window writes one. The package reads its ini when KSP
starts: a change made here applies after a restart.

### field `ReDefinition.Window.AmpereFrameGeneration.optionsLookedAt`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L94)

(with the comment of the run above)

### property `ReDefinition.Window.AmpereFrameGeneration.OptionsChanged`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L98)

Whether the window wrote one of the package's ini choices this session.

### method `ReDefinition.Window.AmpereFrameGeneration.OptionIndex(AmpereOptions.Option)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L102)

The index of the option's value in its choices; its default's where the file holds none
of them or cannot be read.

### method `ReDefinition.Window.AmpereFrameGeneration.OptionLabel(AmpereOptions.Option)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L122)

The label of the option's value as the file holds it.

### method `ReDefinition.Window.AmpereFrameGeneration.SetOption(AmpereOptions.Option,int)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L128)

Writes the choice into the package's ini, the rest of the file as it is.

### method `ReDefinition.Window.AmpereFrameGeneration.SettleIni(Dictionary<AmpereOptions.Option,string>)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L149)

What the install leaves in the package's ini (AmpereOptions.AfterInstall): on a first
install the factory's ceiling raised to the most the runtime supports (the Frame
generation row chooses within it, live) and the factory's preset Auto set to C; on a
reinstall the player's values from before.

### field `ReDefinition.Window.AmpereFrameGeneration.zip`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L163)

The release zip in KSP's folder, looked for at most once a second: the row and
the dialog ask every frame.

### field `ReDefinition.Window.AmpereFrameGeneration.zipLookedFor`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L164)

(with the comment of the run above)

### method `ReDefinition.Window.AmpereFrameGeneration.Zip`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L167)

The release zip's path in KSP's folder; null where there is none.

### field `ReDefinition.Window.AmpereFrameGeneration.zipShownFor`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L183)

The zip as the row and the dialog name it, grey, made anew only when it changes.

### field `ReDefinition.Window.AmpereFrameGeneration.zipText`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L184)

(with the comment of the run above)

### method `ReDefinition.Window.AmpereFrameGeneration.ZipText`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L187)

The zip's line for the row and the dialog: its name where it is found, else what to put there.

### field `ReDefinition.Window.AmpereFrameGeneration.onInstalled`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L201)

What waits for the package: called once it is installed, dropped where the player closes the dialog.

### method `ReDefinition.Window.AmpereFrameGeneration.Show(Action)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L205)

The steps, as the player follows them: the release page, the zip into KSP's
folder, the install, a restart.

### field `ReDefinition.Window.AmpereFrameGeneration.shownStatus`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L253)

The install's progress or outcome, grey, made anew only when it changes.

### field `ReDefinition.Window.AmpereFrameGeneration.shownStatusText`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L254)

(with the comment of the run above)

### method `ReDefinition.Window.AmpereFrameGeneration.StatusText`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L257)

The install's status, grey; empty before one.

### method `ReDefinition.Window.AmpereFrameGeneration.Start`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L268)

Installs the package from the zip.

### method `ReDefinition.Window.AmpereFrameGeneration.StartSuperResolution`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L274)

The super-resolution files alone, about 180 MB, for the ini's [SuperResolution] Mode.

### method `ReDefinition.Window.AmpereFrameGeneration.Start(AmperePackage.Part)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L280)

Starts the install of a part as a coroutine on the add-on, where the zip is there and none runs.

### method `ReDefinition.Window.AmpereFrameGeneration.Run(string,AmperePackage.Part)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/AmpereFrameGeneration.cs#L290)

Out of the zip on a thread: about 30 MB of DLLs would otherwise hold the game
for a moment.

