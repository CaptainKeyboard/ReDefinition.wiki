# src/Vendor/AmpereFrameGeneration.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs)

## class `ReDefinition.Vendor.AmpereFrameGeneration`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L21)

DLSS frame generation on GeForce RTX 30 and RTX 20 through sdli1995's
dlssg\_for\_sm86 (AmperePackage), which ReDefinition neither ships nor downloads:
offered in the settings window on those GPUs, as NvidiaDownloader offers NVIDIA's
files. Its dialog says where to get the release zip and where to put it; the
install takes the files out of the zip on a thread of its own. The package runs
from KSP's next start on.

### property `ReDefinition.Vendor.AmpereFrameGeneration.Running`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L24)

Whether an install from the zip is under way: a second one is not started meanwhile.

### property `ReDefinition.Vendor.AmpereFrameGeneration.InstalledNow`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L28)

Installed this session: until KSP is restarted, frame generation does not run
from it.

### field `ReDefinition.Vendor.AmpereFrameGeneration.status`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L31)

The install's progress or outcome; null before one.

### property `ReDefinition.Vendor.AmpereFrameGeneration.Status`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L34)

What the settings row says: the install's progress or outcome, null before one.

### method `ReDefinition.Vendor.AmpereFrameGeneration.Offered`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L41)

Whether the row stands: on an RTX GPU without DLSS frame generation of its own,
or with the package in place -- which then answers NVAPI with a newer GPU.

### field `ReDefinition.Vendor.AmpereFrameGeneration.installed`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L51)

Looked at at most once a second, as the zip: the row asks every frame.

### field `ReDefinition.Vendor.AmpereFrameGeneration.installedLookedAt`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L52)

(with the comment of the run above)

### method `ReDefinition.Vendor.AmpereFrameGeneration.Installed`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L55)

Whether the package's files are next to KSP\_x64.exe.

### field `ReDefinition.Vendor.AmpereFrameGeneration.superResolutionInstalled`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L72)

The super-resolution files of the package (AmperePackage.Part.SuperResolution),
looked at as often as the package.

### field `ReDefinition.Vendor.AmpereFrameGeneration.superResolutionLookedAt`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L73)

(with the comment of the run above)

### method `ReDefinition.Vendor.AmpereFrameGeneration.SuperResolutionInstalled`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L76)

Whether the package's super-resolution files are in place.

### field `ReDefinition.Vendor.AmpereFrameGeneration.optionValues`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L94)

The package's ini choices (AmpereOptions) as the file holds them, read at most once
a second and again after the window writes one. The package reads its ini when KSP
starts: a change made here applies after a restart.

### field `ReDefinition.Vendor.AmpereFrameGeneration.optionsLookedAt`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L96)

(with the comment of the run above)

### property `ReDefinition.Vendor.AmpereFrameGeneration.OptionsChanged`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L100)

Whether the window wrote one of the package's ini choices this session.

### method `ReDefinition.Vendor.AmpereFrameGeneration.OptionIndex(AmpereOptions.Option)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L104)

The index of the option's value in its choices; its default's where the file holds none
of them or cannot be read.

### method `ReDefinition.Vendor.AmpereFrameGeneration.OptionLabel(AmpereOptions.Option)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L124)

The label of the option's value as the file holds it.

### method `ReDefinition.Vendor.AmpereFrameGeneration.SetOption(AmpereOptions.Option,int)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L130)

Writes the choice into the package's ini, the rest of the file as it is.

### method `ReDefinition.Vendor.AmpereFrameGeneration.SettleIni(Dictionary<AmpereOptions.Option,string>)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L151)

What the install leaves in the package's ini (AmpereOptions.AfterInstall). On a first
install that is the factory's ceiling raised to the most the runtime supports (the Frame
generation row chooses within it, live) and the factory's preset Auto set to C. On a
reinstall it is the player's values from before.

### field `ReDefinition.Vendor.AmpereFrameGeneration.zip`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L165)

The release zip in KSP's folder, looked for at most once a second: the row and
the dialog ask every frame.

### field `ReDefinition.Vendor.AmpereFrameGeneration.zipLookedFor`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L166)

(with the comment of the run above)

### method `ReDefinition.Vendor.AmpereFrameGeneration.Zip`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L169)

The release zip's path in KSP's folder; null where there is none.

### field `ReDefinition.Vendor.AmpereFrameGeneration.zipShownFor`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L185)

The zip as the row and the dialog name it, grey, made anew only when it changes.

### field `ReDefinition.Vendor.AmpereFrameGeneration.zipText`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L186)

(with the comment of the run above)

### method `ReDefinition.Vendor.AmpereFrameGeneration.ZipText`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L189)

The zip's line for the row and the dialog: its name where it is found, else what to put there.

### field `ReDefinition.Vendor.AmpereFrameGeneration.onInstalled`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L203)

What waits for the package: called once it is installed, dropped where the player closes the dialog.

### method `ReDefinition.Vendor.AmpereFrameGeneration.Show(Action)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L207)

The steps, as the player follows them: the release page, the zip into KSP's
folder, the install, a restart.

### field `ReDefinition.Vendor.AmpereFrameGeneration.shownStatus`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L255)

The install's progress or outcome, grey, made anew only when it changes.

### field `ReDefinition.Vendor.AmpereFrameGeneration.shownStatusText`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L256)

(with the comment of the run above)

### method `ReDefinition.Vendor.AmpereFrameGeneration.StatusText`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L259)

The install's status, grey; empty before one.

### method `ReDefinition.Vendor.AmpereFrameGeneration.Start`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L270)

Installs the package from the zip.

### method `ReDefinition.Vendor.AmpereFrameGeneration.StartSuperResolution`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L276)

The super-resolution files alone, about 180 MB, for the ini's [SuperResolution] Mode.

### method `ReDefinition.Vendor.AmpereFrameGeneration.Start(AmperePackage.Part)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L282)

Starts the install of a part as a coroutine on the add-on, where the zip is there and none runs.

### method `ReDefinition.Vendor.AmpereFrameGeneration.Run(string,AmperePackage.Part)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/AmpereFrameGeneration.cs#L292)

Out of the zip on a thread: about 30 MB of DLLs would otherwise hold the game
for a moment.

