# src/Modules/ReDefinitionAddon.Setters.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L13)

The add-on's setters: how each change to its own settings takes effect, on
the rig or by building it anew. The settings views and the diagnostics
window change them through these.

### method `ReDefinition.ReDefinitionAddon.SetEnabled(bool)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L16)

Switched on only with a graphics profile chosen.

### method `ReDefinition.ReDefinitionAddon.NeedsProfile`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L33)

Said on screen when something asks for the upscaler or frame generation
without a graphics profile chosen.

### method `ReDefinition.ReDefinitionAddon.SetSharpness(float)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L41)

Sharpness takes effect immediately: SetupDispatch reads it every frame,
the context does not need rebuilding for it.

### method `ReDefinition.ReDefinitionAddon.SetDebugMode(bool)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L53)

Live: each instrument asks for it as it runs.

### method `ReDefinition.ReDefinitionAddon.SetMipmapBias(bool)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L60)

Built into the rig's mipmap bias: a new rig.

### method `ReDefinition.ReDefinitionAddon.SetCompensateLodBias(bool)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L67)

Live: the rig sets the LOD bias in QualitySettings anew at once.

### method `ReDefinition.ReDefinitionAddon.SetDisableMsaa(bool)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L75)

Live: the rig sets the MSAA override in QualitySettings anew at once.

### method `ReDefinition.ReDefinitionAddon.SetForceAnisotropic(bool)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L83)

Live: the rig sets the anisotropic filtering override in QualitySettings anew at once.

### method `ReDefinition.ReDefinitionAddon.SetAutoExposure(bool)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L91)

Built into the FSR context: a new rig.

### method `ReDefinition.ReDefinitionAddon.SetTufxAfterUpscaling(bool)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L100)

Live: the rig reads it every frame, and TUFX's next blend of its settings
puts every effect back on its own layer once it is off.

### method `ReDefinition.ReDefinitionAddon.SetTransparencyMask(bool)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L108)

Live: the rig records the masks and hands them to FSR in every frame.

### method `ReDefinition.ReDefinitionAddon.SetReactiveMask(UpscalerMasks.ReactiveSource)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L116)

Live: the rig takes the reactive mask's source in the next frame.

### method `ReDefinition.ReDefinitionAddon.ReactiveLabel(UpscalerMasks.ReactiveSource)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L124)

The reactive mask's source in the log's words.

### method `ReDefinition.ReDefinitionAddon.SetBackend(UpscalerBackend)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L135)

A new rig: the technique decides what it builds.

### method `ReDefinition.ReDefinitionAddon.SetDlssModel(DlssModel)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L145)

Live: the proxy creates DLSS's feature anew when the preset differs.

### method `ReDefinition.ReDefinitionAddon.NvidiaFilesPlaced`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L156)

NVIDIA's download placed nvngx\_dlss.dll. A DLSS failure that stood for its
lack stands no more once NGX's search has changed (Dlss::Status). DLSS
is tried at once where it is chosen, not only after the next scene change.

### method `ReDefinition.ReDefinitionAddon.IntelFilesPlaced`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L165)

Intel's download placed libxess.dll: as with nvngx\_dlss.dll, XeSS is tried at
once where it is chosen (XessUpscaler loads it from the folder once it
is there).

### method `ReDefinition.ReDefinitionAddon.RetryIfFallenBack(UpscalerBackend)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L173)

The upscaler chosen is this one, FSR 3 running in its place, and no failure
left against it: the rig is built again for it.

### method `ReDefinition.ReDefinitionAddon.SetJitter(bool)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L181)

Live: the rig reads it every frame.

### method `ReDefinition.ReDefinitionAddon.SetSkinnedMotionVectors(bool)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L190)

Live: the rig sweeps the skinned renderers once a second while this is
on, and puts back what they had once it is off (SkinnedMotionVectors).

### method `ReDefinition.ReDefinitionAddon.SetFrameGeneration(bool)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L203)

Live: the rig reads it every frame. Needs the dxgi.dll proxy next to
KSP\_x64.exe with frameGeneration=1 in its ini. The rig supplies depth,
motion vectors and the HUD-less image; with the upscaler off it runs for
that alone (UpscalerRig.PassThrough), attached by Update.
Without the proxy the switch is inert and the diagnostics say so.

### method `ReDefinition.ReDefinitionAddon.SetFrameGenerationMultiplier(string)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L238)

Live: the proxy takes the multiplier -- 2x to 6x, or Dynamic where DLSS-G chooses -- at the
next Present, within what the technique that runs allows (FrameGenerationBridge.Limits);
a step above it is the most it allows.

### method `ReDefinition.ReDefinitionAddon.SetQuality(Fsr3Upscaler.QualityMode)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/ReDefinitionAddon.Setters.cs#L247)

A new rig at the new mode; a technique that failed at the old one is tried again.

