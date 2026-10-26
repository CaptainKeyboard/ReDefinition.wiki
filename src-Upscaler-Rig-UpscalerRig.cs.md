# src/Upscaler/Rig/UpscalerRig.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L28)

The upscaler on one scene.

KSP stacks several cameras that paint into the same buffer one after the
other: GalaxyCamera the starfield, Camera ScaledSpace the distant planets,
Camera 00 the near scene, then the FX cameras. A viewport rectangle on one
camera cannot scale that stack (CameraRedirect). So the whole 3D stack
renders into one shared RenderTexture at render resolution. A presenter
camera behind the stack writes the result into the frame buffer before the
UI cameras draw on top.

Here the rig's setup, its frame and its teardown, and FSR 3's dispatch. The
cameras are in UpscalerCameras, the textures in UpscalerTextures, depth, motion
vectors and masks in UpscalerInputs. Its other parts are in UpscalerRig.\*.cs: the
HUD-less copy, the upscalers in the proxy, DLSS Ray Reconstruction, the hooks
other mods register, the camera and its cuts, the diagnostics and the preview.

### field `ReDefinition.Upscaler.UpscalerRig.QualityMode`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L32)

The quality mode, which sets the render size (and DLSS's own mode), and the RCAS strength after FSR 3,
DLSS and XeSS, up to MaximumSharpness.

### field `ReDefinition.Upscaler.UpscalerRig.Sharpness`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.Sharpening`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L38)

Which accumulate shader the context was built with (ShaderBundle.Load):
with sharpening it writes for the RCAS pass, without it straight into the
output. Fixed for the life of the rig.

### field `ReDefinition.Upscaler.UpscalerRig.AutoExposure`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L45)

FSR's own exposure, from the image's luminance, for its internal
tonemapping. AMD: "it is recommended that FFX\_UPSCALE\_ENABLE\_AUTO\_EXPOSURE
is used by the application, unless there is a particular reason not to"
(super-resolution-upscaler.md); ReDefinition has no exposure of its own to
hand over. Fixed for the life of the rig.

### field `ReDefinition.Upscaler.UpscalerRig.EnableMipmapBias`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L50)

The negative mipmap bias: finer mip levels than the render resolution
picks, log2(render/display) - 1 -- so -1 at AA only (ApplyMipmapBias).
Applied only to textures the redirected cameras see (KspMipmapBias).

### field `ReDefinition.Upscaler.UpscalerRig.Bypass`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L55)

Diagnostic mode: the rendered image scaled up bilinearly, without an
upscaler. A correct but soft image here means the camera wiring is
right and a fault lies in the upscaler.

### field `ReDefinition.Upscaler.UpscalerRig.PassThrough`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L61)

The upscaler off and frame generation on: the 3D stack is still
redirected, at full size, so that frame generation gets depth, motion
vectors and the HUD-less copy -- without jitter, masks, mipmap bias,
quality overrides or any upscaler. Fixed for the life of the rig.

### field `ReDefinition.Upscaler.UpscalerRig.EnableJitter`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L64)

Jitter off separates the jitter from the camera redirect.

### field `ReDefinition.Upscaler.UpscalerRig.ForceSkinnedMotionVectors`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L68)

Skinned renderers -- kerbals, flags -- made to draw their own motion
(SkinnedMotionVectors). Live.

### enum member `ReDefinition.Upscaler.UpscalerRig.DepthSource.GlobalDepthTexture`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L78)

The two sources, each named on its line: a global texture, or Unity's built-in resolved depth.

### enum member `ReDefinition.Upscaler.UpscalerRig.DepthSource.ResolvedDepth`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L79)

Unity's BuiltinRenderTextureType.ResolvedDepth, the depth buffer resolved from deferred

### field `ReDefinition.Upscaler.UpscalerRig.Depth`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L85)

ResolvedDepth: in KSP's deferred path the only source that holds depth;
\_CameraDepthTexture stays empty despite depthTextureMode
(docs/development/flow-frame.md).

### field `ReDefinition.Upscaler.UpscalerRig.DebugView`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L91)

FSR's own debug view: the output replaced with panels of the dilated mask
channels -- disocclusion, reactive and shading change -- as green
intensity. The add-on sets it in development builds only, where FSR's
debug view pass is compiled in (DEVELOPMENT\_BUILD).

### field `ReDefinition.Upscaler.UpscalerRig.FrameGeneration`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L95)

Frame generation, handled by the native dxgi.dll proxy. Without that
proxy this does nothing and the upscaler is unaffected.

### field `ReDefinition.Upscaler.UpscalerRig.Backend`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L99)

FSR 3 in Unity, or DLSS, AMD's DLL or XeSS through the proxy (DlssBridge,
AmdUpscalerBridge, XessUpscalerBridge). Fixed for the life of the rig; the preset is live.

### field `ReDefinition.Upscaler.UpscalerRig.DlssPreset`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.CompensateLodBias`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L104)

Game-wide quality settings, each switchable on its own
(QualityOverrides).

### field `ReDefinition.Upscaler.UpscalerRig.DisableMsaa`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.ForceAnisotropic`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.TufxAfterUpscaling`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L111)

TUFX's image effects that belong after the upscaler -- bloom, tonemapping,
film grain and the like -- drawn over the upscaler's output instead of
into the image it receives (TufxPostProcessing). Live.

### field `ReDefinition.Upscaler.UpscalerRig.TransparencyMask`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L115)

The masks FSR 3 takes beside colour, depth and motion vectors
(UpscalerMasks). Off by default. Live.

### field `ReDefinition.Upscaler.UpscalerRig.ReactiveMask`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L116)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerRig.EffectiveHdr`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L119)

Whether the rig's textures and FSR 3 run in HDR: the scene camera's allowHDR at Setup.

### property `ReDefinition.Upscaler.UpscalerRig.Ready`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L123)

Whether the rig is set up as an upscaler: its textures made, not pass-through, and FSR 3's context
made unless it bypasses or upscales in the proxy.

### property `ReDefinition.Upscaler.UpscalerRig.Status`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L128)

What the rig is doing, or why Setup failed, in words for the log and the window.

### property `ReDefinition.Upscaler.UpscalerRig.RenderSize`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L130)

The size the 3D stack renders at: the quality mode's, or the one DLSS asks for.

### property `ReDefinition.Upscaler.UpscalerRig.DisplaySize`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L132)

The screen's size the rig was built for, which the upscaler writes.

### property `ReDefinition.Upscaler.UpscalerRig.RebuildWanted`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L137)

Set once the rig cannot go on as built; the add-on builds a new one
(RequestRebuild). With a reason when the technique stopped for good and
FSR 3 is to run in its place (NoteNativeState).

### property `ReDefinition.Upscaler.UpscalerRig.FallbackReason`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L139)

Why the technique in the proxy stopped for good, which the add-on keeps to run FSR 3 instead; else null.

### property `ReDefinition.Upscaler.UpscalerRig.FallbackStable`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L142)

Whether the proxy called that failure one that stands (state -2).

### field `ReDefinition.Upscaler.UpscalerRig.cam`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L146)

The scene camera the rig is built on; FSR 3's context (null for the proxy's upscalers, a bypass or
pass-through), its per-frame dispatch description, and the buffer each frame's dispatch and packet go in.

### field `ReDefinition.Upscaler.UpscalerRig.context`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.dispatch`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.dispatchBuffer`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.textures`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L152)

The rig's parts: its render targets, the inputs beside the colour, and the redirected cameras.

### field `ReDefinition.Upscaler.UpscalerRig.inputs`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L153)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.cameras`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.displaySize`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L157)

The screen's size the rig was built for, and the size the 3D stack renders at.

### field `ReDefinition.Upscaler.UpscalerRig.renderSize`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.mipmapBias`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L162)

The helpers the rig drives each frame: mipmap bias, game-wide quality settings, TUFX after the
upscaler, the motion vector audit, the vessel's own motion vectors and its shadow layer.

### field `ReDefinition.Upscaler.UpscalerRig.quality`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L163)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.tufx`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionAudit`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L165)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.vesselMotion`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.vesselShadow`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L167)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.hudLessWithShadow`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L169)

VesselShadowLayer.Enabled as the HUD-less capture was recorded with it.

### field `ReDefinition.Upscaler.UpscalerRig.skinned`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L170)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.skinnedSeenLoads`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L171)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.loggedPassThroughMsaa`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L172)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasApplied`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L173)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.resetHistory`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L174)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.skinnedReportTime`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L180)

Once per scene load, a few seconds after the rig first sees it: which
skinned renderers draw their own motion vectors. Static: a rig rebuilt in
the same scene -- a quality change, a camera mode change -- is not another
scene to report on.

### field `ReDefinition.Upscaler.UpscalerRig.skinnedReportedLoad`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L181)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.viewToClip`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L186)

DLSS frame generation's camera matrices for the packet (StreamlineCamera),
reused every frame, and the view-projection of the frame that sent the
last packet, which the next one reprojects into.

### field `ReDefinition.Upscaler.UpscalerRig.clipToView`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L187)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.clipToPrevClip`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L188)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.prevClipToClip`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L189)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastViewProjection`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L190)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastViewProjectionFrame`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L191)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.AcrossOriginShift(Matrix4x4)`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L196)

The frame before's view-projection in this frame's world: KSP's floating
origin moved the camera and the vessel by minus OriginShift, so a point now
at p lay at p + OriginShift (docs/development/flow-mod-interface.md).

### field `ReDefinition.Upscaler.UpscalerRig.originalDepthMode`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L202)

The scene camera's depthTextureMode before Setup, and the bits Setup added to it, which Teardown clears.

### field `ReDefinition.Upscaler.UpscalerRig.addedDepthModes`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L203)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.sceneLoads`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L210)

Every scene load Unity reports, counted by the add-on -- flight to flight
too, a revert or a quickload, and the editors' switch between VAB and SPH,
which loads the building's scenery additively and keeps the rig
(EditorDriver, decompiled). HighLogic.LoadScene loads through a
loading-buffer scene, so the count may rise twice per change.

### constant `ReDefinition.Upscaler.UpscalerRig.MaximumSharpness`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L214)

The largest sharpness: values above FidelityFX's range of 1 stay numerically sound,
but above about 1.2 artefacts appear.

### property `ReDefinition.Upscaler.UpscalerRig.Current`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L218)

The rig in place, or null; set by the add-on as it attaches and
detaches one (SharedFrame, ScattererCompatibility, UnityMouseEvents).

### method `ReDefinition.Upscaler.UpscalerRig.RenderedProjection(Camera,Matrix4x4)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L223)

The projection a camera of the rig rendered this frame with, its jitter in it,
for the raytracing (src/Raytracing/Ksp/RtKsp.cs); false where the rig did not
jitter it.

### method `ReDefinition.Upscaler.UpscalerRig.NoteSceneLoad`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L229)

Counts a scene load; the add-on calls it on each one Unity reports (sceneLoads).

### method `ReDefinition.Upscaler.UpscalerRig.IsSceneCamera(string)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L235)

Every camera that contributes to the 3D image (UpscalerCameras).

### property `ReDefinition.Upscaler.UpscalerRig.UpscalerRuns`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L245)

What the frame's state tells other mods (SharedFrame). First whether this rig
upscales: not its bypass, not frame generation's capture alone, not a rig
waiting to be rebuilt, not an upscaler in the proxy while it shows none of
their frames. Then whether frame generation receives its frames, the
jitter the upscaler is told of, and the camera it is built on.

### property `ReDefinition.Upscaler.UpscalerRig.FrameGenerationReceives`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L252)

Whether frame generation is on and gets this rig's frames: the HUD-less capture attached and the
frame not shown as rendered.

### property `ReDefinition.Upscaler.UpscalerRig.PresentsRendered`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L259)

Whether Present shows the rendered image as it is, sending neither the
upscaler nor frame generation anything.

### property `ReDefinition.Upscaler.UpscalerRig.Feeding`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L266)

Whether the rig hands its frames to an upscaler or to frame generation: what the
helpers that exist for them wait for (RenderInterpolation, UnityMotionRepair).

### method `ReDefinition.Upscaler.UpscalerRig.AskedForMotionVectors(Camera)`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L278)

Whether the motion vectors of camera are drawn because the rig asked for them,
not another mod.

### property `ReDefinition.Upscaler.UpscalerRig.CurrentJitter`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L286)

This frame's jitter in render pixels, as the upscaler is told of it; zero while none runs.

### method `ReDefinition.Upscaler.UpscalerRig.Setup(Camera,Fsr3UpscalerShaders)`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L293)

Builds the rig on the scene camera target: render size, textures, the redirected stack, the presenter,
the upscaler and the overrides. False with the reason in Status; the caller then destroys the rig, which tears it down.

### method `ReDefinition.Upscaler.UpscalerRig.StartUpscaler(Fsr3UpscalerShaders)`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L394)

The link to the upscaler in the proxy, the sharpening after DLSS and XeSS,
and FSR 3's context.

### method `ReDefinition.Upscaler.UpscalerRig.RecordInputs`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L434)

The scene camera's inputs, recorded anew every frame (UpscalerInputs). Other
mods' motion vectors over Unity's and the clouds' follow as the camera culls
(OnPreCull), with the frame's state decided.

### method `ReDefinition.Upscaler.UpscalerRig.LendScreens(List<CameraRedirect>)`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L448)

For UnityMouseEvents: each redirected camera lends its screen for the
length of Unity's mouse event pass; those that did go into lent.

### property `ReDefinition.Upscaler.UpscalerRig.TornDown`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L455)

Set once Teardown has run: the rig holds nothing any more, whether its
add-on or its camera's OnDisable took it down.

### method `ReDefinition.Upscaler.UpscalerRig.Teardown`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L459)

Undoes everything Setup did and releases what it made, in an order no camera of the stack renders
into a released texture.

### method `ReDefinition.Upscaler.UpscalerRig.RefreshQualityOverrides`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L513)

Live, without rebuilding the rig: a rebuild resets the upscaler's history.

### method `ReDefinition.Upscaler.UpscalerRig.ReassertQualityOverrides`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L524)

After KSP applied its own settings; see QualityOverrides.Reassert.

### method `ReDefinition.Upscaler.UpscalerRig.Awake`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L530)

KSP's events the rig follows: the floating origin's shift, vessels loaded and the editors' ship changed.

### method `ReDefinition.Upscaler.UpscalerRig.FixedUpdate`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L538)

Counts KSP's physics steps for VesselMotionVectors.

### method `ReDefinition.Upscaler.UpscalerRig.OnDestroy`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L549)

A rig can go without Teardown: destroyed with its camera when a scene
ends (the editor's Main Camera on launch), or by DestroyImmediate after
a failed Setup. Teardown is safe to run twice, so it runs here too;
otherwise the mipmap bias, the quality overrides and frame generation
stay as the rig left them, and the next rig takes them for the
player's own.

### method `ReDefinition.Upscaler.UpscalerRig.VisibleLayerMask`

[line 560](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L560)

The layers the redirected cameras render (UpscalerCameras).

### method `ReDefinition.Upscaler.UpscalerRig.ApplyMipmapBias`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L570)

FSR's formula is log2(render/display) - 1.0: at NativeAA, where render and
display resolution are equal, the bias is -1.0. That constant is AMD's
recommendation for temporal reconstruction in general -- the accumulation
resolves detail a single sample cannot, so the sampler reaches for a
sharper mip level.

### field `ReDefinition.Upscaler.UpscalerRig.biasParts`

[line 594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L594)

The mipmap bias for what came after ApplyMipmapBias. That is the parts of a vessel
loaded or of the ship in the editors, taken in the frame after, when they
are in place. A few seconds after a load that keeps the rig (the
editors' switch between VAB and SPH) the whole scene is taken again.

### field `ReDefinition.Upscaler.UpscalerRig.biasRenderers`

[line 595](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L595)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasPartsFrame`

[line 596](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L596)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasSeenLoads`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L597)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.biasSceneTime`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L598)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.OnVesselLoaded(Vessel)`

[line 601](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L601)

A vessel loaded in flight: its parts get the mipmap bias in the next frame.

### method `ReDefinition.Upscaler.UpscalerRig.OnEditorShipModified(ShipConstruct)`

[line 607](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L607)

The ship in the editors changed: its parts get the mipmap bias in the next frame.

### method `ReDefinition.Upscaler.UpscalerRig.NoteBiasParts(List<Part>)`

[line 613](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L613)

Queues parts for ExtendMipmapBias, once the bias is applied at all.

### method `ReDefinition.Upscaler.UpscalerRig.ExtendMipmapBias`

[line 622](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L622)

Each frame: the queued parts, the whole scene a few seconds after a load that kept the rig, and
Parallax's scatter every two seconds get the bias already applied.

### field `ReDefinition.Upscaler.UpscalerRig.biasMaterials`

[line 663](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L663)

Parallax's scatter materials, gathered anew at each look, and when the next look is due.

### field `ReDefinition.Upscaler.UpscalerRig.biasScatterTime`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L664)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.Update`

[line 669](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L669)

Jitter and dispatch parameters once per frame, before any camera
renders. The cameras fetch the value themselves in their OnPreRender,
since KSP sets the projection matrices anew every frame.

### method `ReDefinition.Upscaler.UpscalerRig.ReportSkinnedIfDue`

[line 737](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L737)

Checked here, not at setup: the editors' switch between VAB and SPH is a
load that keeps the rig.

### method `ReDefinition.Upscaler.UpscalerRig.ChooseJitter`

[line 761](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L761)

With an upscaler in the proxy only while its image is the one shown:
before its first frame and after anything stopped it, the rendered
image goes out as it is, and jittered it would shake.

### method `ReDefinition.Upscaler.UpscalerRig.SetupDispatch`

[line 784](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L784)

FSR 3's dispatch description from the rig's textures, masks and camera; the proxy's upscalers and the
frame packet read their sizes, scale, planes and frame time from it too.

### method `ReDefinition.Upscaler.UpscalerRig.OnApplicationFocus(bool)`

[line 837](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L837)

Back in focus, after alt-tab or a full-screen switch: the textures' native
handles are asked for once more.

### method `ReDefinition.Upscaler.UpscalerRig.TexturesCreated`

[line 844](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L844)

Whether every texture whose native pointer went to the proxy at setup still exists (UpscalerTextures),
the RCAS input after DLSS and XeSS included; false asks for a rebuild.

### method `ReDefinition.Upscaler.UpscalerRig.RequestRebuild(string)`

[line 851](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L851)

The add-on builds the new rig in its next Update; until then the frame
goes out without upscaling and the proxy is sent nothing.

### method `ReDefinition.Upscaler.UpscalerRig.Present(RenderTexture)`

[line 860](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L860)

Called by the presenter camera. Returning false means: did nothing,
the caller should pass through.

### method `ReDefinition.Upscaler.UpscalerRig.SubmitFramePacket`

[line 965](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L965)

Frame generation's packet for this frame, into the dispatch buffer.

### method `ReDefinition.Upscaler.UpscalerRig.OnDisable`

[line 1027](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L1027)

The camera's object deactivated or the rig switched off: everything goes back as with Detach.

## enum `ReDefinition.Upscaler.UpscalerRig.DepthSource`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs#L75)

Where the depth copy is taken from. In KSP's deferred path
BuiltinRenderTextureType.Depth stays empty and KSP logs "built-in render
texture type 3 not found". RenderTargetIdentifier has no
RenderTextureSubElement overload in Unity 2019.4, so the depth
sub-element of the camera target is not available either.

