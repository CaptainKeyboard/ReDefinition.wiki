# src/Modules/AutoSettings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs)

## class `ReDefinition.Modules.AutoSettings`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L20)

What "Auto" means for the settings that have it: the value for the player's graphics
card and screen, not a default of the profile. The profile says what it wants -- the
render size it aims for -- and Auto turns that into the technique, the mode and the
Ray Reconstruction that fit this card.

The settings keep the value Auto resolved to beside the Auto flag (OwnSettings.BackendAuto
and the others), so everything that reads Backend, Quality or RayReconstruction reads the
value that runs. Resolve is called wherever settings are applied (ReDefinitionAddon.Apply)
and again when the screen changes.

### constant `ReDefinition.Modules.AutoSettings.Auto`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L23)

The value a setting's row stores and offers for Auto.

### field `ReDefinition.Modules.AutoSettings.ResolvedBackend`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L26)

The values last resolved, for the rows to name what Auto is now.

### field `ReDefinition.Modules.AutoSettings.ResolvedQuality`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Modules.AutoSettings.ResolvedRayReconstruction`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Modules.AutoSettings.ResolvedRayReconstructionFrom`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Modules.AutoSettings.Modes`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L32)

The modes by how far they render below the screen, AA only first.

### method `ReDefinition.Modules.AutoSettings.Technique(GpuClass,bool,bool,bool)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L42)

The technique for a card. It is DLSS on an RTX where the proxy offers it and NVIDIA's DLL is there.
It is FSR 4 through AMD's DLL on a Radeon RX 7000 or 9000 where the DLL is there, and XeSS on an Intel
adapter where its DLL is. Otherwise it is FSR 3, so that Auto never names a technique that would
fall back to FSR 3 with the mode of another.

### method `ReDefinition.Modules.AutoSettings.Mode(int,int,bool)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L64)

The mode whose render height, at this screen, is nearest the height the profile aims for
(by the ratio of the two, so 960 of 1440 and 1920 of 2880 are equally near). DLSS has no
1.2x: it runs that mode as its Quality, so it is not a choice there.

### method `ReDefinition.Modules.AutoSettings.RayReconstruction(GpuClass,UpscalerBackend,RaytracingMode)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L87)

Ray Reconstruction on an RTX: from Full on an RTX 20 or 30, whose tensor cores take it
about 9 ms of the A4500's frame, from the least raytracing on an RTX 40 or 50. Off
where DLSS does not run, since it needs it.

### method `ReDefinition.Modules.AutoSettings.Resolve(OwnSettings,GpuClass,int,bool,bool,bool)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L95)

Fills in what the Auto flags of `settings` stand for, for the card and the screen given.

### method `ReDefinition.Modules.AutoSettings.FrameGenerationTechnique(string,TechniqueAvailability.Facts)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L117)

The frame generation technique a choice stands for: itself, or for Auto the card's own where it
runs here (DLSS on an RTX, XeSS on an Intel GPU), else FSR 3, else whichever other runs. FSR 3
where none does (the row greys Auto out then). Written into the proxy's ini, which makes its
swapchain for it when KSP starts.

### method `ReDefinition.Modules.AutoSettings.Inputs`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L133)

What Resolve depends on besides the settings, for the add-on to settle Auto again when
one changes. These are the card, the screen's height, and whether DLSS, AMD's DLL and Intel's can run
(the proxy attaches them after the settings load, a download places them).

### method `ReDefinition.Modules.AutoSettings.AmdUsable(TechniqueAvailability.Facts)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L140)

AMD's DLL and Intel's offered by the proxy and in their folders.

### method `ReDefinition.Modules.AutoSettings.XessUsable(TechniqueAvailability.Facts)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L146)

Whether XeSS can run: the proxy offers it and Intel's DLL is in its folder.

### field `ReDefinition.Modules.AutoSettings.dlssAskedAt`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L153)

Whether DLSS can run: the proxy has it, the GPU is NVIDIA's, and NVIDIA's DLSS file is in its
folder. The folder is looked at every two seconds, not in every frame.

### field `ReDefinition.Modules.AutoSettings.dlssUsable`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L154)

(with the comment of the run above)

### method `ReDefinition.Modules.AutoSettings.DlssUsable`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L157)

The answer above, asked anew at most every two seconds.

### method `ReDefinition.Modules.AutoSettings.DlssFileMissing`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L168)

Whether a DLL NVIDIA's DLSS needs is missing from the folders (licence texts do not count); false
on a GPU that is not NVIDIA's.

### method `ReDefinition.Modules.AutoSettings.Resolve(OwnSettings)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/AutoSettings.cs#L176)

For the card and screen KSP runs on.

