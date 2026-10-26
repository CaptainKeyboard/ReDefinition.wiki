# src/Upscaler/Compatibility/HostStack.Smaa.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs)

## class `ReDefinition.Upscaler.HostStack`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L13)

Scatterer's and Deferred's SMAA (HostStack).

### method `ReDefinition.Upscaler.HostStack.DisableSmaa`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L23)

Scatterer's SMAA hangs a CommandBuffer on Camera 00 at
AfterForwardAlpha -- before the rig's capture at BeforeImageEffects. The
upscaler would receive an image whose edges are already smoothed, and
edge aliasing is what it reconstructs from.

Switching the component off rather than the setting -- the setting is
only read when Scatterer builds its camera stack at scene load -- and
taking its CommandBuffer off the camera as well (DetachOwnBuffer).

### field `ReDefinition.Upscaler.HostStack.SmaaState.Owner`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L52)

The SMAA component, its camera, its own buffer and the event it attaches at; whether it was enabled and its
buffer on the camera when switched off here.

### field `ReDefinition.Upscaler.HostStack.SmaaState.Camera`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.SmaaState.Buffer`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.SmaaState.Event`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.SmaaState.WasEnabled`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.SmaaState.WasAttached`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.HostStack.smaaStates`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L61)

Every SMAA switched off here with its buffer taken off, for HandBackSmaa.

### constant `ReDefinition.Upscaler.HostStack.DefaultSmaaEvent`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L66)

Where each mod attaches: its own static SMAACameraEvent, read from the
mod -- AfterForwardAlpha in both, with the same comment in both:
"BeforeImageEffects doesn't work well".

### method `ReDefinition.Upscaler.HostStack.SmaaEventOf(Type)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L69)

The camera event a mod's SMAA attaches its buffer at, read from its static SMAACameraEvent.

### method `ReDefinition.Upscaler.HostStack.DisableSmaa(string,string)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L78)

Switches off every running SMAA of one mod's type and takes its buffer off its camera; one without a readable
buffer is only switched off. Returns the report.

### method `ReDefinition.Upscaler.HostStack.FindSmaaState(Behaviour)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L143)

The state kept for an SMAA component, or null.

### method `ReDefinition.Upscaler.HostStack.OwnSmaaBuffer(Behaviour,bool)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L151)

The component's SMAACommandBuffer; readable tells whether the field or property is there at all.

### method `ReDefinition.Upscaler.HostStack.DetachOwnBuffer(SmaaState)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L160)

Whether the buffer was on the camera: the buffers at the event before
and after taking it off.

### method `ReDefinition.Upscaler.HostStack.ResetInitialized(Behaviour)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L169)

Only a bool field of that name, and set before the component runs
again; for anything else the buffer goes back by hand.

### constant `ReDefinition.Upscaler.HostStack.ScattererSmaaBufferPrefix`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L182)

The status line only reads. What renders is a buffer on a camera, so
it counts buffers by the names both mods give them, once per camera,
plus every enabled component without one yet, which will attach one.
Two SMAA components on one camera can share a name.

### constant `ReDefinition.Upscaler.HostStack.DeferredSmaaBufferPrefix`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L183)

(with the comment of the run above)

### method `ReDefinition.Upscaler.HostStack.AddSmaaLine(List<Line>,string,string,string)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L187)

The report row for one mod's SMAA: the buffers of that name on the cameras, plus every enabled component
without one yet.

### method `ReDefinition.Upscaler.HostStack.CountSmaaBuffers(Camera,string,CameraEvent)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L216)

The buffers at `evt` on `camera` whose name starts with `prefix`.

## class `ReDefinition.Upscaler.HostStack.SmaaState`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Smaa.cs#L48)

Switching the component off is not enough. Scatterer's and Deferred's
SMAA attach their CommandBuffer to their camera in OnPreCull while
their private "initialized" is false, and take it away only in OnDestroy
(SubpixelMorphologicalAntialiasing.cs in Scatterer,
SubpixelMorphologicalAntiAliasing.cs in Deferred). Scatterer attaches again
whenever the camera's HDR setting changes, without taking the old one off. A
disabled component attaches nothing new, but the buffer already on
the camera keeps running. So the component's own buffer, read from
its SMAACommandBuffer field, is taken off its camera as well.
Both create that buffer once, in Awake, and rebuild it in place, so
the field names the very buffer their camera runs; RemoveCommandBuffer
takes it with every copy ("all occurrences of it will be removed",
Unity's scripting reference). Without the field -- another version --
the component is only switched off, and the report counts those.

