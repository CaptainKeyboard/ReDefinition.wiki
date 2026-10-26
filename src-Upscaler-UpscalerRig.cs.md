# src/Upscaler/UpscalerRig.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs)

### class `ReDefinition.Upscaler.UpscalerRig`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L29)

The upscaler on one scene.

KSP stacks several cameras that paint into the same buffer one after the
other: GalaxyCamera the starfield, Camera ScaledSpace the distant planets,
Camera 00 the near scene, then the FX cameras. A viewport rectangle on one
camera cannot scale that stack (CameraRedirect), so the whole 3D stack
renders into one shared RenderTexture at render resolution, and a presenter
camera behind the stack writes the result into the frame buffer before the
UI cameras draw on top.

Here the rig's setup, its frame and its teardown, and FSR 3's dispatch; the
cameras in UpscalerCameras, the textures in UpscalerTextures, depth, motion
vectors and masks in UpscalerInputs; its other parts in UpscalerRig.\*.cs: the
HUD-less copy, the upscalers in the proxy, DLSS Ray Reconstruction, the hooks
other mods register, the camera and its cuts, the diagnostics and the preview.

### field `ReDefinition.Upscaler.UpscalerRig.QualityMode`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L33)

The quality mode, which sets the render size (and DLSS's own mode), and the RCAS strength after FSR 3,
DLSS and XeSS, up to MaximumSharpness.

### field `ReDefinition.Upscaler.UpscalerRig.Sharpness`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.Sharpening`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L39)

Which accumulate shader the context was built with (ShaderBundle.Load):
with sharpening it writes for the RCAS pass, without it straight into the
output. Fixed for the life of the rig.

### field `ReDefinition.Upscaler.UpscalerRig.AutoExposure`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L46)

FSR's own exposure, from the image's luminance, for its internal
tonemapping. AMD: "it is recommended that FFX\_UPSCALE\_ENABLE\_AUTO\_EXPOSURE
is used by the application, unless there is a particular reason not to"
(super-resolution-upscaler.md); ReDefinition has no exposure of its own to
hand over. Fixed for the life of the rig.

### field `ReDefinition.Upscaler.UpscalerRig.EnableMipmapBias`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L51)

The negative mipmap bias: finer mip levels than the render resolution
picks, log2(render/display) - 1 -- so -1 at AA only (ApplyMipmapBias).
Applied only to textures the redirected cameras see (KspMipmapBias).

### field `ReDefinition.Upscaler.UpscalerRig.Bypass`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L56)

Diagnostic mode: the rendered image scaled up bilinearly, without an
upscaler. A correct but soft image here means the camera wiring is
right and a fault lies in the upscaler.

### field `ReDefinition.Upscaler.UpscalerRig.PassThrough`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L62)

The upscaler off and frame generation on: the 3D stack is still
redirected, at full size, so that frame generation gets depth, motion
vectors and the HUD-less copy -- without jitter, masks, mipmap bias,
quality overrides or any upscaler. Fixed for the life of the rig.

### field `ReDefinition.Upscaler.UpscalerRig.EnableJitter`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L65)

Jitter off separates the jitter from the camera redirect.

### field `ReDefinition.Upscaler.UpscalerRig.ForceSkinnedMotionVectors`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L69)

Skinned renderers -- kerbals, flags -- made to draw their own motion
(SkinnedMotionVectors). Live.

### enum `ReDefinition.Upscaler.UpscalerRig.DepthSource`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L76)

Where the depth copy is taken from. In KSP's deferred path
BuiltinRenderTextureType.Depth stays empty and KSP logs "built-in render
texture type 3 not found"; RenderTargetIdentifier has no
RenderTextureSubElement overload in Unity 2019.4, so the depth
sub-element of the camera target is not available either.

### enum member `ReDefinition.Upscaler.UpscalerRig.DepthSource.GlobalDepthTexture`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L79)

The two sources, each named on its line: a global texture, or Unity's built-in resolved depth.

### enum member `ReDefinition.Upscaler.UpscalerRig.DepthSource.ResolvedDepth`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L80)

Unity's BuiltinRenderTextureType.ResolvedDepth, the depth buffer resolved from deferred

### field `ReDefinition.Upscaler.UpscalerRig.Depth`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L86)

ResolvedDepth: in KSP's deferred path the only source that holds depth;
\_CameraDepthTexture stays empty despite depthTextureMode
(docs/development/upscaler.md).

### field `ReDefinition.Upscaler.UpscalerRig.DebugView`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L92)

FSR's own debug view: the output replaced with panels of the dilated mask
channels -- disocclusion, reactive and shading change -- as green
intensity. The add-on sets it in development builds only, where FSR's
debug view pass is compiled in (DEVELOPMENT\_BUILD).

### field `ReDefinition.Upscaler.UpscalerRig.FrameGeneration`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L96)

Frame generation, handled by the native dxgi.dll proxy. Without that
proxy this does nothing and the upscaler is unaffected.

### field `ReDefinition.Upscaler.UpscalerRig.Backend`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L100)

FSR 3 in Unity, or DLSS, AMD's DLL or XeSS through the proxy (DlssBridge,
AmdUpscalerBridge, XessUpscalerBridge). Fixed for the life of the rig; the preset is live.

### field `ReDefinition.Upscaler.UpscalerRig.DlssPreset`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.CompensateLodBias`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L105)

Game-wide quality settings, each switchable on its own
(QualityOverrides).

### field `ReDefinition.Upscaler.UpscalerRig.DisableMsaa`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.ForceAnisotropic`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.TufxAfterUpscaling`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L112)

TUFX's image effects that belong after the upscaler -- bloom, tonemapping,
film grain and the like -- drawn over the upscaler's output instead of
into the image it receives (TufxPostProcessing). Live.

### field `ReDefinition.Upscaler.UpscalerRig.TransparencyMask`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L116)

The masks FSR 3 takes beside colour, depth and motion vectors
(UpscalerMasks). Off by default. Live.

### field `ReDefinition.Upscaler.UpscalerRig.ReactiveMask`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L117)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerRig.EffectiveHdr`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L120)

Whether the rig's textures and FSR 3 run in HDR: the scene camera's allowHDR at Setup.

### property `ReDefinition.Upscaler.UpscalerRig.Ready`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L124)

Whether the rig is set up as an upscaler: its textures made, not pass-through, and FSR 3's context
made unless it bypasses or upscales in the proxy.

### property `ReDefinition.Upscaler.UpscalerRig.Status`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L129)

What the rig is doing, or why Setup failed, in words for the log and the window.

### property `ReDefinition.Upscaler.UpscalerRig.RenderSize`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L131)

The size the 3D stack renders at: the quality mode's, or the one DLSS asks for.

### property `ReDefinition.Upscaler.UpscalerRig.DisplaySize`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L133)

The screen's size the rig was built for, which the upscaler writes.

### property `ReDefinition.Upscaler.UpscalerRig.RebuildWanted`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L138)

Set once the rig cannot go on as built; the add-on builds a new one
(RequestRebuild). With a reason when the technique stopped for good and
FSR 3 is to run in its place (NoteNativeState).

### property `ReDefinition.Upscaler.UpscalerRig.FallbackReason`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L140)

Why the technique in the proxy stopped for good, which the add-on keeps to run FSR 3 instead; else null.

### property `ReDefinition.Upscaler.UpscalerRig.FallbackStable`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L143)

Whether the proxy called that failure one that stands (state -2).

### field `ReDefinition.Upscaler.UpscalerRig.cam`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L147)

The scene camera the rig is built on; FSR 3's context (null for the proxy's upscalers, a bypass or
pass-through), its per-frame dispatch description, and the buffer each frame's dispatch and packet go in.

### field `ReDefinition.Upscaler.UpscalerRig.context`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.dispatch`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.dispatchBuffer`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L150)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.textures`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L153)

The rig's parts: its render targets, the inputs beside the colour, and the redirected cameras.

### field `ReDefinition.Upscaler.UpscalerRig.inputs`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.cameras`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.displaySize`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L158)

The screen's size the rig was built for, and the size the 3D stack renders at.

### field `ReDefinition.Upscaler.UpscalerRig.renderSize`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.mipmapBias`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L163)

The helpers the rig drives each frame: mipmap bias, game-wide quality settings, TUFX after the
upscaler, the motion vector audit, the vessel's own motion vectors and its shadow layer.

### field `ReDefinition.Upscaler.UpscalerRig.quality`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.tufx`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L165)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionAudit`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.vesselMotion`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L167)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.vesselShadow`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L168)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.hudLessWithShadow`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L170)

VesselShadowLayer.Enabled as the HUD-less capture was recorded with it.

### field `ReDefinition.Upscaler.UpscalerRig.skinned`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L171)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.skinnedSeenLoads`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L172)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.loggedPassThroughMsaa`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L173)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasApplied`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L174)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.resetHistory`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L175)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.skinnedReportTime`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L181)

Once per scene load, a few seconds after the rig first sees it: which
skinned renderers draw their own motion vectors. Static: a rig rebuilt in
the same scene -- a quality change, a camera mode change -- is not another
scene to report on.

### field `ReDefinition.Upscaler.UpscalerRig.skinnedReportedLoad`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L182)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.viewToClip`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L187)

DLSS frame generation's camera matrices for the packet (StreamlineCamera),
reused every frame, and the view-projection of the frame that sent the
last packet, which the next one reprojects into.

### field `ReDefinition.Upscaler.UpscalerRig.clipToView`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L188)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.clipToPrevClip`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L189)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.prevClipToClip`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L190)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastViewProjection`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L191)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastViewProjectionFrame`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L192)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.AcrossOriginShift(Matrix4x4)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L197)

The frame before's view-projection in this frame's world: KSP's floating
origin moved the camera and the vessel by minus OriginShift, so a point now
at p lay at p + OriginShift (docs/development/shared-foundation.md).

### field `ReDefinition.Upscaler.UpscalerRig.originalDepthMode`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L203)

The scene camera's depthTextureMode before Setup, and the bits Setup added to it, which Teardown clears.

### field `ReDefinition.Upscaler.UpscalerRig.addedDepthModes`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L204)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.sceneLoads`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L211)

Every scene load Unity reports, counted by the add-on -- flight to flight
too, a revert or a quickload, and the editors' switch between VAB and SPH,
which loads the building's scenery additively and keeps the rig
(EditorDriver, decompiled). HighLogic.LoadScene loads through a
loading-buffer scene, so the count may rise twice per change.

### constant `ReDefinition.Upscaler.UpscalerRig.MaximumSharpness`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L215)

Up to 2: values above FidelityFX's range of 1 stay numerically sound;
above about 1.2 artefacts appear.

### property `ReDefinition.Upscaler.UpscalerRig.Current`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L219)

The rig in place, or null; set by the add-on as it attaches and
detaches one (SharedFrame, ScattererCompatibility, UnityMouseEvents).

### method `ReDefinition.Upscaler.UpscalerRig.RenderedProjection(Camera,Matrix4x4)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L224)

The projection a camera of the rig rendered this frame with, its jitter in it,
for the raytracing (src/Raytracing/Ksp/RtKsp.cs); false where the rig did not
jitter it.

### method `ReDefinition.Upscaler.UpscalerRig.NoteSceneLoad`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L230)

Counts a scene load; the add-on calls it on each one Unity reports (sceneLoads).

### method `ReDefinition.Upscaler.UpscalerRig.IsSceneCamera(string)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L236)

Every camera that contributes to the 3D image (UpscalerCameras).

### property `ReDefinition.Upscaler.UpscalerRig.UpscalerRuns`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L246)

What the frame's state tells other mods (SharedFrame): whether this rig
upscales -- not its bypass, not frame generation's capture alone, not a rig
waiting to be rebuilt, not an upscaler in the proxy while it shows none of
their frames --, whether frame generation receives its frames, the
jitter the upscaler is told of, and the camera it is built on.

### property `ReDefinition.Upscaler.UpscalerRig.FrameGenerationReceives`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L253)

Whether frame generation is on and gets this rig's frames: the HUD-less capture attached and the
frame not shown as rendered.

### property `ReDefinition.Upscaler.UpscalerRig.PresentsRendered`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L260)

Whether Present shows the rendered image as it is, sending neither the
upscaler nor frame generation anything.

### property `ReDefinition.Upscaler.UpscalerRig.Feeding`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L267)

Whether the rig hands its frames to an upscaler or to frame generation: what the
helpers that exist for them wait for (RenderInterpolation, UnityMotionRepair).

### method `ReDefinition.Upscaler.UpscalerRig.AskedForMotionVectors(Camera)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L279)

Whether the motion vectors of camera are drawn because the rig asked for them,
not another mod.

### property `ReDefinition.Upscaler.UpscalerRig.CurrentJitter`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L287)

This frame's jitter in render pixels, as the upscaler is told of it; zero while none runs.

### method `ReDefinition.Upscaler.UpscalerRig.Setup(Camera,Fsr3UpscalerShaders)`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L294)

Builds the rig on the scene camera target: render size, textures, the redirected stack, the presenter,
the upscaler and the overrides. False with the reason in Status; the caller then destroys the rig, which tears it down.

### method `ReDefinition.Upscaler.UpscalerRig.StartUpscaler(Fsr3UpscalerShaders)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L395)

The link to the upscaler in the proxy, the sharpening after DLSS and XeSS,
and FSR 3's context.

### method `ReDefinition.Upscaler.UpscalerRig.RecordInputs`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L435)

The scene camera's inputs, recorded anew every frame (UpscalerInputs). Other
mods' motion vectors over Unity's and the clouds' follow as the camera culls
(OnPreCull), with the frame's state decided.

### method `ReDefinition.Upscaler.UpscalerRig.LendScreens(List<CameraRedirect>)`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L449)

For UnityMouseEvents: each redirected camera lends its screen for the
length of Unity's mouse event pass; those that did go into lent.

### property `ReDefinition.Upscaler.UpscalerRig.TornDown`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L456)

Set once Teardown has run: the rig holds nothing any more, whether its
add-on or its camera's OnDisable took it down.

### method `ReDefinition.Upscaler.UpscalerRig.Teardown`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L460)

Undoes everything Setup did and releases what it made, in an order no camera of the stack renders
into a released texture.

### method `ReDefinition.Upscaler.UpscalerRig.RefreshQualityOverrides`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L514)

Live, without rebuilding the rig: a rebuild resets the upscaler's history.

### method `ReDefinition.Upscaler.UpscalerRig.ReassertQualityOverrides`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L525)

After KSP applied its own settings; see QualityOverrides.Reassert.

### method `ReDefinition.Upscaler.UpscalerRig.Awake`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L531)

KSP's events the rig follows: the floating origin's shift, vessels loaded and the editors' ship changed.

### method `ReDefinition.Upscaler.UpscalerRig.FixedUpdate`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L539)

Counts KSP's physics steps for VesselMotionVectors.

### method `ReDefinition.Upscaler.UpscalerRig.OnDestroy`

[line 550](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L550)

A rig can go without Teardown: destroyed with its camera when a scene
ends (the editor's Main Camera on launch), or by DestroyImmediate after
a failed Setup. Teardown is safe to run twice, so it runs here too;
otherwise the mipmap bias, the quality overrides and frame generation
stay as the rig left them, and the next rig takes them for the
player's own.

### method `ReDefinition.Upscaler.UpscalerRig.VisibleLayerMask`

[line 561](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L561)

The layers the redirected cameras render (UpscalerCameras).

### method `ReDefinition.Upscaler.UpscalerRig.ApplyMipmapBias`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L571)

FSR's formula is log2(render/display) - 1.0: at NativeAA, where render and
display resolution are equal, the bias is -1.0. That constant is AMD's
recommendation for temporal reconstruction in general -- the accumulation
resolves detail a single sample cannot, so the sampler reaches for a
sharper mip level.

### field `ReDefinition.Upscaler.UpscalerRig.biasParts`

[line 595](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L595)

The mipmap bias for what came after ApplyMipmapBias: the parts of a vessel
loaded or of the ship in the editors, taken in the frame after, when they
are in place; and a few seconds after a load that keeps the rig -- the
editors' switch between VAB and SPH -- the whole scene again.

### field `ReDefinition.Upscaler.UpscalerRig.biasRenderers`

[line 596](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L596)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasPartsFrame`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L597)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasSeenLoads`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L598)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasSceneTime`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L599)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.OnVesselLoaded(Vessel)`

[line 602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L602)

A vessel loaded in flight: its parts get the mipmap bias in the next frame.

### method `ReDefinition.Upscaler.UpscalerRig.OnEditorShipModified(ShipConstruct)`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L608)

The ship in the editors changed: its parts get the mipmap bias in the next frame.

### method `ReDefinition.Upscaler.UpscalerRig.NoteBiasParts(List<Part>)`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L614)

Queues parts for ExtendMipmapBias, once the bias is applied at all.

### method `ReDefinition.Upscaler.UpscalerRig.ExtendMipmapBias`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L623)

Each frame: the queued parts, the whole scene a few seconds after a load that kept the rig, and
Parallax's scatter every two seconds get the bias already applied.

### field `ReDefinition.Upscaler.UpscalerRig.biasMaterials`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L664)

Parallax's scatter materials, gathered anew at each look, and when the next look is due.

### field `ReDefinition.Upscaler.UpscalerRig.biasScatterTime`

[line 665](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L665)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.Update`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L670)

Jitter and dispatch parameters once per frame, before any camera
renders. The cameras fetch the value themselves in their OnPreRender,
since KSP sets the projection matrices anew every frame.

### method `ReDefinition.Upscaler.UpscalerRig.ReportSkinnedIfDue`

[line 738](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L738)

Checked here, not at setup: the editors' switch between VAB and SPH is a
load that keeps the rig.

### method `ReDefinition.Upscaler.UpscalerRig.ChooseJitter`

[line 762](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L762)

With an upscaler in the proxy only while its image is the one shown:
before its first frame and after anything stopped it, the rendered
image goes out as it is, and jittered it would shake.

### method `ReDefinition.Upscaler.UpscalerRig.SetupDispatch`

[line 785](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L785)

FSR 3's dispatch description from the rig's textures, masks and camera; the proxy's upscalers and the
frame packet read their sizes, scale, planes and frame time from it too.

### method `ReDefinition.Upscaler.UpscalerRig.OnApplicationFocus(bool)`

[line 838](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L838)

Back in focus, after alt-tab or a full-screen switch: the textures' native
handles are asked for once more.

### method `ReDefinition.Upscaler.UpscalerRig.TexturesCreated`

[line 845](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L845)

Whether every texture whose native pointer went to the proxy at setup still exists (UpscalerTextures),
the RCAS input after DLSS and XeSS included; false asks for a rebuild.

### method `ReDefinition.Upscaler.UpscalerRig.RequestRebuild(string)`

[line 852](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L852)

The add-on builds the new rig in its next Update; until then the frame
goes out without upscaling and the proxy is sent nothing.

### method `ReDefinition.Upscaler.UpscalerRig.Present(RenderTexture)`

[line 861](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L861)

Called by the presenter camera. Returning false means: did nothing,
the caller should pass through.

### method `ReDefinition.Upscaler.UpscalerRig.SubmitFramePacket`

[line 966](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L966)

Frame generation's packet for this frame, into the dispatch buffer.

### method `ReDefinition.Upscaler.UpscalerRig.OnDisable`

[line 1028](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.cs#L1028)

The camera's object deactivated or the rig switched off: everything goes back as with Detach.

