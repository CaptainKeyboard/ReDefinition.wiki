# src/Upscaler/TufxPostProcessing.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs)

### class `ReDefinition.Upscaler.TufxPostProcessing`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L68)

TUFX's post-processing, split around the upscaler.

TUFX gives its profile to the camera it calls final -- Camera 00 in flight,
InternalCamera in IVA, the scaled camera in the map view, Main Camera in the
editors -- as a PostProcessLayer whose volumeLayer takes the profile's volume
(TexturesUnlimitedFXLoader.ApplyProfileToCamera). The rig redirects those
cameras into its render-size texture, so every effect of the profile would
run before the upscaler. AMD sorts them (super-resolution-upscaler.md, "Post processing A"
and "B"): screen-space reflections, ambient occlusion and exposure before the
upscaler; film grain, chromatic aberration, vignette, tonemapping, bloom,
depth of field and motion blur after it -- "Doing so before an upscaler might
cause the upscaler to amplify the noise".

So each redirected layer keeps what belongs before the upscaler -- ambient
occlusion, screen-space reflections, fog, auto exposure and the effects other
mods inject before the built-in stack -- and a layer of ReDefinition's, on a
camera that never renders, draws the rest over the upscaler's output from the
presenter, blended from the same volumes. Auto exposure stays in front: the
uber pass multiplies it in before bloom and colour grading
(Builtins/Uber.shader), and the layer after the upscaler then reads the image
as exposed, as its bloom and grading would have.

Which layer draws which effect is decided right after PostProcessManager
blends a layer's settings (UpdateSettings, a Harmony postfix): the other
half's effects are switched off for that frame, and the next blend, which
starts from the defaults again, brings them back -- the moment the split ends,
TUFX renders as without it. A redirected layer counts as the profile's by its
volumeLayer at that moment, so a camera change that moves the profile within a
frame is followed in that frame; and ReDefinition's layer draws only in a
frame in which one was split.

Only while the image FSR receives is HDR: in an 8-bit render target the
highlights bloom and tonemapping need are clamped before FSR.

Depth of field and motion blur read \_CameraDepthTexture and
\_CameraMotionVectorsTexture and linearise depth by \_ZBufferParams
(PostProcessing v2, Builtins/DepthOfField.hlsl, Builtins/MotionBlur.shader).
After FSR those are the presenter's, so the rig's copies and the scene
camera's planes are bound for them -- where the profile's layer is the scene
camera's own. Where it is another's, InternalCamera in IVA or the scaled
camera in the map view, the rig has no depth or motion of that camera, and
the two stay in front of FSR with the camera's own. The motion vectors are
bound at the display size, since motion blur turns them into pixels by their
texture's size (\_CameraMotionVectorsTexture\_TexelSize.zw) and caps the blur by
the output's. The globals stay bound afterwards, to the rig's copies, for any
later camera that samples them without asking for depth of its own.

Dithering stays out of the image FSR receives: PostProcessing v2 dithers in
the uber pass of every layer's last stack -- the profile's and the ones TUFX
adds to the galaxy and scaled cameras for HDR -- and noise added at render
size is noise FSR accumulates. Every layer on a redirected camera dithers with
a texture of alpha 0.5, which is no noise (Builtins/Dithering.hlsl);
ReDefinition's layer dithers the final image.

All of it through reflection: TUFX stays optional.

### constant `ReDefinition.Upscaler.TufxPostProcessing.LoaderTypeName`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L72)

TUFX's loader, looked for by name; the namespace of PostProcessing v2 as TUFX carries it; the Harmony id of
the two hooks; and the binding flags of the members read.

### constant `ReDefinition.Upscaler.TufxPostProcessing.PostProcessing`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L73)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.TufxPostProcessing.HarmonyId`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L74)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.TufxPostProcessing.Members`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L75)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.TufxPostProcessing.Statics`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.BuiltinAfterUpscaling`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L81)

PostProcessing v2's own effects that AMD puts after the upscaler. Lens
distortion bends the finished image, which FSR's motion vectors would not
follow.

### field `ReDefinition.Upscaler.TufxPostProcessing.True`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L88)

The value written into TUFX's bool fields, boxed once.

### field `ReDefinition.Upscaler.TufxPostProcessing.resolved`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L92)

Whether Resolve has run; why the split cannot run at all, or null; and why it stopped after an exception,
with the status it shows -- cleared by Dispose, so that the next rig tries again.

### field `ReDefinition.Upscaler.TufxPostProcessing.unavailable`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.broken`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.brokenStatus`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerType`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L98)

PostProcessing v2's types and members, looked up once by Resolve.

### field `ReDefinition.Upscaler.TufxPostProcessing.contextType`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.depthOfFieldType`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.motionBlurType`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.loaderResources`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.managerInstance`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.managerSettingsTypes`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.attributeBuiltin`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.attributeEvent`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.lerperInstance`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.lerperBeginFrame`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.lerperEndFrame`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerInit`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerGetBundle`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerSetupContext`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerUpdateVolumeSystem`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerRender`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerVolumeLayer`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.volumeLayerOf`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L118)

Read for every layer in every frame through compiled calls, not FieldInfo and
MethodInfo, which box the LayerMask and the bool they return.

### field `ReDefinition.Upscaler.TufxPostProcessing.enabledAndSupported`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L119)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerVolumeTrigger`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerStopNaN`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerBreakBeforeGrading`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerAntialiasing`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerSettingsUpdateNeeded`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L124)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.bundleSettings`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.settingsEnabled`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.parameterValue`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.settingsIsEnabled`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.resetContext`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L133)

The public members called every frame, through compiled calls as well:
MethodInfo.Invoke takes an argument array and boxes value types. The
private and internal ones -- SetupContext, TextureLerper, uberSheet,
m\_SettingsUpdateNeeded -- stay reflection calls.

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextCamera`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextCommand`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextSource`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextDestination`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextSourceFormat`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L138)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextFlip`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L139)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.updateVolumeSystem`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L140)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.renderLayer`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.bundleOf`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.settingsOf`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.switchOffSettings`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.registeredTypes`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.contextCameraOf`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.contextUberSheet`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.sheetPropertiesOf`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.antialiasingNone`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.afterTypes`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L153)

The registered effects drawn after and before FSR, the number of them they were sorted from, and the
dither texture of alpha 0.5 the redirected layers draw with.

### field `ReDefinition.Upscaler.TufxPostProcessing.beforeTypes`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.classified`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.neutralDither`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L156)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.redirectedCameras`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L162)

What the hooks ask about, one rig at a time: the redirected cameras, the
one whose depth and motion the rig copies, and ReDefinition's layer. The frame in
which a redirected layer carrying the profile was last split, and whether
each one so far was the scene camera's.

### field `ReDefinition.Upscaler.TufxPostProcessing.sceneCamera`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L163)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.ownLayer`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.splitFrame`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L165)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.splitOnSceneCamera`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.host`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L172)

ReDefinition's layer: the inactive object and camera that carry it, the layer, its render context and
command buffer, the display-size texture it draws into and the motion vectors scaled to it; the profile's
layer and the volume mask last copied from it; an argument array for reflection calls; and the status,
why the split is off or null while it runs.

### field `ReDefinition.Upscaler.TufxPostProcessing.ownCamera`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L173)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layer`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L174)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.context`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L175)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.buffer`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L176)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.output`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L177)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.motionAtDisplaySize`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L178)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.copiedFrom`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L179)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.copiedMask`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L180)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.one`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L181)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.status`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L182)

(with the comment of the run above)

### class `ReDefinition.Upscaler.TufxPostProcessing.Ids`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L185)

Kept apart, so that nothing outside the game touches Shader.

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.CameraDepthTexture`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L188)

The globals depth of field and motion blur read, and the dithering properties of the uber sheet.

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.CameraMotionVectorsTexture`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L189)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.ZBufferParams`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L190)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.DitheringTex`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L191)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.DitheringCoords`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L192)

(with the comment of the run above)

### method `ReDefinition.Upscaler.TufxPostProcessing.AfterUpscaling(string,bool,string)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L198)

Whether an effect of PostProcessing v2 is drawn after FSR: its own named in
BuiltinAfterUpscaling, and another mod's where it injects itself after the
built-in stack. Everything else stays before.

### method `ReDefinition.Upscaler.TufxPostProcessing.Refresh(List<CameraRedirect>,Camera,bool,bool,Vector2Int)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L205)

From the rig's Update, before the frame's cameras render: whether the split
can run, and ReDefinition's layer on the profile's volumes.

### method `ReDefinition.Upscaler.TufxPostProcessing.Render(Texture,RenderTexture,RenderTexture,RenderTexture)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L279)

Draws TUFX's effects after the upscaler from source into destination. False
where nothing was drawn: the caller copies the image.

### method `ReDefinition.Upscaler.TufxPostProcessing.Describe`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L343)

The split for the diagnostics: why it is off, or on which camera the profile was split and which effects
are drawn after FSR and which before it.

### method `ReDefinition.Upscaler.TufxPostProcessing.Dispose`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L354)

A new rig tries again after a failure.

### method `ReDefinition.Upscaler.TufxPostProcessing.Stop(string)`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L368)

The layers go back to drawing everything at TUFX's next blend, and what
ReDefinition's layer holds is let go.

### method `ReDefinition.Upscaler.TufxPostProcessing.Build(Vector2Int)`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L383)

ReDefinition's layer on its own camera, made once TUFX has loaded its resources, and its output texture at
the display size; false where either is missing, with the split stopped.

### method `ReDefinition.Upscaler.TufxPostProcessing.AnyAfterEffectOn`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L438)

Whether any effect of the half after FSR is on in ReDefinition's layer this frame; depth of field and motion
blur only count where the profile was split on the scene camera.

### method `ReDefinition.Upscaler.TufxPostProcessing.IsOn(Type)`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L449)

Whether an effect is enabled and supported in ReDefinition's layer, as its blend left it.

### method `ReDefinition.Upscaler.TufxPostProcessing.EnsureMotion(RenderTexture)`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L458)

The motion vectors at the display size for motion blur; false where there are none or the texture fails.

### method `ReDefinition.Upscaler.TufxPostProcessing.ReleaseTextures`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L477)

Lets go of the output and the display-size motion vectors.

### method `ReDefinition.Upscaler.TufxPostProcessing.DestroyHost`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L485)

Destroys ReDefinition's layer with its object and camera; the next Build makes them anew.

### method `ReDefinition.Upscaler.TufxPostProcessing.ZBufferParamsOf(Camera)`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L498)

As UnityShaderVariables.cginc defines it, for a reversed depth buffer --
Direct3D 11's -- and for the other.

### method `ReDefinition.Upscaler.TufxPostProcessing.Resolve`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L513)

Finds TUFX and every type and member of PostProcessing v2 the split reads, compiles the calls made every
frame and installs the hooks, once; false with the reason in unavailable where any of it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.Classify`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L630)

Anew whenever PostProcessing v2 knows another number of effects: another
mod's registered after the first look.

### method `ReDefinition.Upscaler.TufxPostProcessing.UpdateSettingsPostfix(object)`

[line 652](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L652)

PostProcessManager.UpdateSettings, after it blended a layer's settings: the
layer, its first argument -- by position, which Harmony hands over without
an array of all of them.

### method `ReDefinition.Upscaler.TufxPostProcessing.DitheringPrefix(object)`

[line 693](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L693)

Dithering.Render, for the uber pass of a layer on a redirected camera: no
noise. Its context by position, as above.

### method `ReDefinition.Upscaler.TufxPostProcessing.SwitchOff(Component,Type[])`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L716)

Switches the given effects off in a layer for this frame.

### method `ReDefinition.Upscaler.TufxPostProcessing.SwitchOff(Component,Type)`

[line 722](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L722)

Switches an effect off in a layer for this frame, where the layer has it; the next blend brings it back.

### method `ReDefinition.Upscaler.TufxPostProcessing.Bundle(Component,Type)`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L730)

A layer built before an effect was registered has none of it.

### method `ReDefinition.Upscaler.TufxPostProcessing.Break(Exception)`

[line 744](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L744)

Stops the split after an exception: the layers draw everything again until Dispose.

### method `ReDefinition.Upscaler.TufxPostProcessing.NeutralDither`

[line 754](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L754)

A one-texel texture of alpha 0.5, made once, which PostProcessing v2's dithering turns into no noise.

### method `ReDefinition.Upscaler.TufxPostProcessing.Names(Type[])`

[line 770](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L770)

The effects' type names, comma-separated, or "none".

### method `ReDefinition.Upscaler.TufxPostProcessing.TypeIn(Assembly,string)`

[line 783](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L783)

A type of PostProcessing v2 in TUFX's assembly; throws where it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.FieldOf(Type,string)`

[line 789](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L789)

An instance field, public or not; throws where it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.PropertyOf(Type,string,BindingFlags)`

[line 797](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L797)

A property with the given binding flags; throws where it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.Setter(PropertyInfo)`

[line 805](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L805)

A compiled call of the property's setter on an object of its declaring type.

### method `ReDefinition.Upscaler.TufxPostProcessing.MethodOf(Type,string,Type[])`

[line 817](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/TufxPostProcessing.cs#L817)

An instance method, public or not, of the given parameter types; throws where it is missing.

