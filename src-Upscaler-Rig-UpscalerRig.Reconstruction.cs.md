# src/Upscaler/Rig/UpscalerRig.Reconstruction.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L28)

DLSS Ray Reconstruction in DLSS Super Resolution's place while the scene camera
is raytraced (docs/development/flow-raytracing.md). The raytraced signals
go into the lighting undenoised, and Ray Reconstruction denoises and upscales the
finished frame in one step. Its guides come from the raytraced frame of the same
index (RtCamera.ReconstructionLease), so it needs no G-buffer. It runs in the
proxy: through Streamline where Streamline's swapchain presents -- DLSS frame
generation, or frame generation off -- and through NGX directly beside FSR's or
XeSS's frame generation (rrPath in ReDefinitionProxy.ini).

A frame without guides of this frame -- the first after switching over -- goes
through DLSS Super Resolution. Where Ray Reconstruction shows no new frame for a
second, Super Resolution takes over for ten seconds, and the log says why. Each
switch starts the history afresh.

The raytraced light in frame N's colour was traced for frame N-1 and carried over
(RtCamera); the guides, the reflections' hit distance with them, are frame N's.

### constant `ReDefinition.Upscaler.UpscalerRig.ReconstructionGiveUpSeconds`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L31)

How long Ray Reconstruction may show no new frame before Super Resolution takes over, and for how long.

### constant `ReDefinition.Upscaler.UpscalerRig.ReconstructionRetrySeconds`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructRing`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L36)

Shared by every rig: a ring is never freed (PacketRing), so one per rig would be
left behind with each rebuild.

### field `ReDefinition.Upscaler.UpscalerRig.reconstructPacket`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructPacketMade`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructionSent`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L40)

Whether frames went to Ray Reconstruction since its resources were last freed.

### field `ReDefinition.Upscaler.UpscalerRig.reconstructionWhy`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nextReconstructionCheck`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructionReady`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructionGaveUpAt`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructedSeen`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructedAdvanced`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructedAdvancedAt`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.reconstructedEver`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.handedBack`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L51)

Ray Reconstruction gave up in the last frame: Super Resolution starts its history
afresh in this one, which the give-up frame itself could not tell it.

### field `ReDefinition.Upscaler.UpscalerRig.loggedLdr`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastReconstructViewProjection`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastReconstructFrame`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L54)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerRig.Reconstructing`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L57)

Whether Ray Reconstruction takes this frame, in DLSS Super Resolution's place.

### field `ReDefinition.Upscaler.UpscalerRig.ReconstructionPreset`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L61)

sl::DLSSDPreset: 0 eDefault; -redefinitionProbeRrPreset &lt;4 to 6&gt; (D to F) for a
probe's run.

### method `ReDefinition.Upscaler.UpscalerRig.ProbeReconstructionPreset`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L64)

The preset after -redefinitionProbeRrPreset on the command line, or 0 (eDefault).

### field `ReDefinition.Upscaler.UpscalerRig.UseRayReconstruction`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L76)

Whether the raytraced frame may go to Ray Reconstruction at all; without it the
raytracing's own denoiser and DLSS Super Resolution take it. Off with
-redefinitionProbeNoRayReconstruction, for a probe's run; the player's "Ray
Reconstruction" (OwnSettings.RayReconstruction) is asked beside it (SubmitReconstruction).

### method `ReDefinition.Upscaler.UpscalerRig.SubmitReconstruction(uint,bool)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L82)

DLSS's turn: Ray Reconstruction where it can take this frame, and whether the
proxy has shown one of its frames lately. False where DLSS Super Resolution
takes the frame; with its history reset where Ray Reconstruction had it.

### method `ReDefinition.Upscaler.UpscalerRig.ReleaseReconstruction(CommandBuffer)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L161)

Streamline keeps Ray Reconstruction's resources when its frames stop: "this
does NOT release any resources, for that please use slFreeResources"
(ProgrammingGuideDLSS\_RR.md 5.0), and NGX keeps its feature until it is
released. The proxy frees them on the render thread,
after the last frame sent (Raytracing::OnReconstructRelease): into buffer
behind that frame, or on its own where the rig goes.

### method `ReDefinition.Upscaler.UpscalerRig.ReconstructionReady`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L178)

Whether the proxy offers Ray Reconstruction with a packet of this layout, asked once a second; the log
says when the answer changes, and why.

### method `ReDefinition.Upscaler.UpscalerRig.FillReconstruction(RtCamera,uint)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L208)

The packet as Raytracing.h lays it out. The matrices are as Streamline takes them
(StreamlineCamera), from the projection without the jitter, as the render
textures hold the frame (GL.GetGPUProjectionMatrix(..., true)), like the
raytracing's own. The jitter and the motion vectors' scale are as DLSS Super
Resolution gets them, the scale to Streamline's normalised units.

### method `ReDefinition.Upscaler.UpscalerRig.Write(Vector3,float[])`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L259)

A direction into the packet's four floats, w zero.

