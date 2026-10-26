# src/Upscaler/Compatibility/HostStack.Duplicates.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs)

## class `ReDefinition.Upscaler.HostStack`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L27)

The other mods' antialiasing without a second one on the same camera, while
ReDefinition neither upscales nor generates frames (OwnSettings.OneAntialiasing).
Measured without ReDefinition, 2026-10-23 (an AaSurvey run, TUFX's Default
profiles). In the space centre, in flight and in IVA the scene camera ran
Scatterer's TAA (JitterAndResolve), Scatterer's SMAA and TUFX's TAA at once. In
the map view the scaled space camera ran Scatterer's TAA and TUFX's SMAA. None of the
mods looks at another's (Scatterer, TUFX and Deferred decompiled): two temporal
filters averaged the frames twice over one jitter, and PostProcessing's read the
motion vectors of Scatterer's replacement shader.

A camera where a Scatterer TAA resolves has its PostProcessLayer set to antialiasing None,
TUFX's profile left as it is. That is the near camera, and the scaled space camera in the map view
(EffectiveRole JitterAndResolve). The layer is given its mode back once that TAA
no longer resolves there, or this stops.
Scatterer's SMAA stays: it smooths alone when Scatterer pauses its TAA under
disableTaaBelowFrameRateThreshold (TemporalAntiAliasing.OnPreCull). Where no
Scatterer TAA resolves -- the editors, the tracking station, the main menu --
nothing changes.

### constant `ReDefinition.Upscaler.HostStack.PostProcessLayerTypeName`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L30)

Post Processing v2's layer, the component TUFX's antialiasing runs on.

### field `ReDefinition.Upscaler.HostStack.duplicateLayers`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L33)

The layers set to None here, with the mode each had.

### field `ReDefinition.Upscaler.HostStack.resolvingLayers`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.givenBack`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.nextDuplicateCheck`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.effectiveRole`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.duplicatesFailed`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L38)

(with the comment of the run above)

### property `ReDefinition.Upscaler.HostStack.DuplicatesTaken`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L41)

Whether a layer is set to None here at the moment.

### method `ReDefinition.Upscaler.HostStack.SyncDuplicates(bool,bool)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L48)

Every frame from the add-on: wanted, the check once a second (or at once with
now); not wanted, every layer given back.

### method `ReDefinition.Upscaler.HostStack.TakeDuplicates`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L72)

Sets None on the PostProcessLayer of every camera a Scatterer TAA resolves on, and gives the layers back where
it no longer does.

### method `ReDefinition.Upscaler.HostStack.GiveBack(Component,object)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L121)

Gives a layer its mode back, where it still holds None.

### method `ReDefinition.Upscaler.HostStack.GiveBackDuplicates(string)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Duplicates.cs#L132)

Gives every layer set to None here its mode back and logs `why`.

