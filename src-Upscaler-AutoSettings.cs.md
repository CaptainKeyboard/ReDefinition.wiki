# src/Upscaler/AutoSettings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs)

### class `ReDefinition.Upscaler.AutoSettings`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L19)

What "Auto" means for the settings that have it: the value for the player's graphics
card and screen, not a default of the profile. The profile says what it wants -- the
render size it aims for -- and Auto turns that into the technique, the mode and the
Ray Reconstruction that fit this card.

The settings keep the value Auto resolved to beside the Auto flag (OwnSettings.BackendAuto
and the others), so everything that reads Backend, Quality or RayReconstruction reads the
value that runs. Resolve is called wherever settings are applied (ReDefinitionAddon.Apply)
and again when the screen changes.

### constant `ReDefinition.Upscaler.AutoSettings.Auto`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L22)

The value a setting's row stores and offers for Auto.

### field `ReDefinition.Upscaler.AutoSettings.ResolvedBackend`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L25)

The values last resolved, for the rows to name what Auto is now.

### field `ReDefinition.Upscaler.AutoSettings.ResolvedQuality`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Upscaler.AutoSettings.ResolvedRayReconstruction`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Upscaler.AutoSettings.ResolvedRayReconstructionFrom`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Upscaler.AutoSettings.Modes`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L31)

The modes by how far they render below the screen, AA only first.

### method `ReDefinition.Upscaler.AutoSettings.Technique(GpuClass,bool,bool,bool)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L41)

The technique for a card: DLSS on an RTX where the proxy offers it and NVIDIA's DLL is there,
FSR 4 through AMD's DLL on a Radeon RX 7000 or 9000 where the DLL is there, XeSS on an Intel
adapter where its DLL is, FSR 3 otherwise -- so that Auto never names a technique that would
fall back to FSR 3 with the mode of another.

### method `ReDefinition.Upscaler.AutoSettings.Mode(int,int,bool)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L63)

The mode whose render height, at this screen, is nearest the height the profile aims for
(by the ratio of the two, so 960 of 1440 and 1920 of 2880 are equally near). DLSS has no
1.2x: it runs that mode as its Quality, so it is not a choice there.

### method `ReDefinition.Upscaler.AutoSettings.RayReconstruction(GpuClass,UpscalerBackend,RaytracingMode)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L86)

Ray Reconstruction on an RTX: from Full on an RTX 20 or 30, whose tensor cores take it
about 9 ms of the A4500's frame, from the least raytracing on an RTX 40 or 50. Off
where DLSS does not run, since it needs it.

### method `ReDefinition.Upscaler.AutoSettings.Resolve(OwnSettings,GpuClass,int,bool,bool,bool)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L94)

Fills in what the Auto flags of `settings` stand for, for the card and the screen given.

### method `ReDefinition.Upscaler.AutoSettings.FrameGenerationTechnique(string,TechniqueAvailability.Facts)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L116)

The frame generation technique a choice stands for: itself, or for Auto the card's own where it
runs here -- DLSS on an RTX, XeSS on an Intel GPU -- else FSR 3, else whichever other runs; FSR 3
where none does (the row greys Auto out then). Written into the proxy's ini, which makes its
swapchain for it when KSP starts.

### method `ReDefinition.Upscaler.AutoSettings.Inputs`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L132)

What Resolve depends on besides the settings, for the add-on to settle Auto again when
one changes: the card, the screen's height, and whether DLSS, AMD's DLL and Intel's can run
(the proxy attaches them after the settings load, a download places them).

### method `ReDefinition.Upscaler.AutoSettings.AmdUsable(TechniqueAvailability.Facts)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L139)

AMD's DLL and Intel's offered by the proxy and in their folders.

### method `ReDefinition.Upscaler.AutoSettings.XessUsable(TechniqueAvailability.Facts)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L145)

Whether XeSS can run: the proxy offers it and Intel's DLL is in its folder.

### field `ReDefinition.Upscaler.AutoSettings.dlssAskedAt`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L152)

Whether DLSS can run: the proxy has it, the GPU is NVIDIA's, and NVIDIA's DLSS file is in its
folder. The folder is looked at every two seconds, not in every frame.

### field `ReDefinition.Upscaler.AutoSettings.dlssUsable`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L153)

(with the comment of the run above)

### method `ReDefinition.Upscaler.AutoSettings.DlssUsable`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L156)

The answer above, asked anew at most every two seconds.

### method `ReDefinition.Upscaler.AutoSettings.DlssFileMissing`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L167)

Whether a DLL NVIDIA's DLSS needs is missing from the folders (licence texts do not count); false
on a GPU that is not NVIDIA's.

### method `ReDefinition.Upscaler.AutoSettings.Resolve(OwnSettings)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/AutoSettings.cs#L175)

For the card and screen KSP runs on.

