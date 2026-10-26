# src/Upscaler/Compatibility/TufxPostProcessing.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs)

## class `ReDefinition.Upscaler.TufxPostProcessing`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L33)

TUFX's post-processing, split around the upscaler.

TUFX gives its profile to the camera it calls final (Camera 00 in flight,
InternalCamera in IVA, the scaled camera in the map view, Main Camera in the
editors). It does so as a PostProcessLayer whose volumeLayer takes the profile's volume
(TexturesUnlimitedFXLoader.ApplyProfileToCamera). The rig redirects those
cameras into its render-size texture, so every effect of the profile would
run before the upscaler. AfterUpscaling sorts the effects, and the split
draws only the sorted ones after it.

So each redirected layer keeps what belongs before the upscaler: ambient
occlusion, screen-space reflections, fog, auto exposure and the effects other
mods inject before the built-in stack. A layer of ReDefinition's, on a
camera that never renders, draws the rest over the upscaler's output from the
presenter, blended from the same volumes. Auto exposure stays in front: the
uber pass multiplies it in before bloom and colour grading
(Builtins/Uber.shader), and the layer after the upscaler then reads the image
as exposed, as its bloom and grading would have.

All of it through reflection: TUFX stays optional.

### constant `ReDefinition.Upscaler.TufxPostProcessing.LoaderTypeName`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L37)

TUFX's loader, looked for by name; the namespace of PostProcessing v2 as TUFX carries it; the Harmony id of
the two hooks; and the binding flags of the members read.

### constant `ReDefinition.Upscaler.TufxPostProcessing.PostProcessing`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.TufxPostProcessing.HarmonyId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.TufxPostProcessing.Members`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.TufxPostProcessing.Statics`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.BuiltinAfterUpscaling`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L49)

PostProcessing v2's own effects that AMD puts after the upscaler. AMD sorts them
(super-resolution-upscaler.md, "Post processing A" and "B"). Screen-space reflections, ambient occlusion
and exposure go before the upscaler. Film grain, chromatic aberration, vignette, tonemapping, bloom,
depth of field and motion blur go after it: "Doing so before an upscaler might cause the upscaler to
amplify the noise". Lens distortion bends the finished image, which FSR's motion vectors would not
follow.

### field `ReDefinition.Upscaler.TufxPostProcessing.True`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L56)

The value written into TUFX's bool fields, boxed once.

### field `ReDefinition.Upscaler.TufxPostProcessing.resolved`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L60)

Whether Resolve has run; why the split cannot run at all, or null; and why it stopped after an exception,
with the status it shows -- cleared by Dispose, so that the next rig tries again.

### field `ReDefinition.Upscaler.TufxPostProcessing.unavailable`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.broken`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.brokenStatus`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerType`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L66)

PostProcessing v2's types and members, looked up once by Resolve.

### field `ReDefinition.Upscaler.TufxPostProcessing.contextType`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.depthOfFieldType`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.motionBlurType`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.loaderResources`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.managerInstance`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.managerSettingsTypes`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.attributeBuiltin`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.attributeEvent`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.lerperInstance`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.lerperBeginFrame`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.lerperEndFrame`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerInit`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerGetBundle`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerSetupContext`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerUpdateVolumeSystem`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerRender`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerVolumeLayer`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.volumeLayerOf`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L86)

Read for every layer in every frame through compiled calls, not FieldInfo and
MethodInfo, which box the LayerMask and the bool they return.

### field `ReDefinition.Upscaler.TufxPostProcessing.enabledAndSupported`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerVolumeTrigger`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerStopNaN`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerBreakBeforeGrading`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerAntialiasing`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layerSettingsUpdateNeeded`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.bundleSettings`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.settingsEnabled`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.parameterValue`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.settingsIsEnabled`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.resetContext`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L101)

The public members called every frame, through compiled calls as well:
MethodInfo.Invoke takes an argument array and boxes value types. The
private and internal ones -- SetupContext, TextureLerper, uberSheet,
m\_SettingsUpdateNeeded -- stay reflection calls.

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextCamera`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextCommand`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextSource`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextDestination`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextSourceFormat`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.setContextFlip`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.updateVolumeSystem`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.renderLayer`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.bundleOf`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.settingsOf`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.switchOffSettings`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.registeredTypes`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.contextCameraOf`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.contextUberSheet`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.sheetPropertiesOf`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.antialiasingNone`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.afterTypes`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L121)

The registered effects drawn after and before FSR, the number of them they were sorted from, and the
dither texture of alpha 0.5 the redirected layers draw with.

### field `ReDefinition.Upscaler.TufxPostProcessing.beforeTypes`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.classified`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.neutralDither`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L124)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.redirectedCameras`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L130)

What the hooks ask about, one rig at a time: the redirected cameras, the
one whose depth and motion the rig copies, and ReDefinition's layer. The frame in
which a redirected layer carrying the profile was last split, and whether
each one so far was the scene camera's.

### field `ReDefinition.Upscaler.TufxPostProcessing.sceneCamera`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L131)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.ownLayer`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L132)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.splitFrame`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L133)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.splitOnSceneCamera`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.host`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L140)

ReDefinition's layer: the inactive object and camera that carry it, the layer, its render context and
command buffer, the display-size texture it draws into and the motion vectors scaled to it. Then the
profile's layer and the volume mask last copied from it. Then an argument array for reflection calls.
Last the status, why the split is off or null while it runs.

### field `ReDefinition.Upscaler.TufxPostProcessing.ownCamera`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.layer`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.context`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.buffer`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.output`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.motionAtDisplaySize`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.copiedFrom`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.copiedMask`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.one`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.status`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L150)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.CameraDepthTexture`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L156)

The globals depth of field and motion blur read, and the dithering properties of the uber sheet.

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.CameraMotionVectorsTexture`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.ZBufferParams`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.DitheringTex`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Upscaler.TufxPostProcessing.Ids.DitheringCoords`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L160)

(with the comment of the run above)

### method `ReDefinition.Upscaler.TufxPostProcessing.AfterUpscaling(string,bool,string)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L166)

Whether an effect of PostProcessing v2 is drawn after FSR: its own named in
BuiltinAfterUpscaling, and another mod's where it injects itself after the
built-in stack. Everything else stays before.

### method `ReDefinition.Upscaler.TufxPostProcessing.Refresh(List<CameraRedirect>,Camera,bool,bool,Vector2Int)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L174)

From the rig's Update, before the frame's cameras render: whether the split
can run, and ReDefinition's layer on the profile's volumes. It runs only while the image FSR
receives is HDR: in an 8-bit render target the highlights bloom and tonemapping need are clamped before FSR.

### method `ReDefinition.Upscaler.TufxPostProcessing.Render(Texture,RenderTexture,RenderTexture,RenderTexture)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L252)

Draws TUFX's effects after the upscaler from source into destination. False
where nothing was drawn: the caller copies the image. Depth of field and motion blur read
\_CameraDepthTexture and \_CameraMotionVectorsTexture. After FSR those are the presenter's, so the rig's
copies and the scene camera's planes are bound for them, where the profile's layer is the scene camera's
own. The globals stay bound afterwards, to the rig's copies, for any later camera that samples them
without asking for depth of its own.

### method `ReDefinition.Upscaler.TufxPostProcessing.Describe`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L316)

The split for the diagnostics: why it is off, or on which camera the profile was split and which effects
are drawn after FSR and which before it.

### method `ReDefinition.Upscaler.TufxPostProcessing.Dispose`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L327)

A new rig tries again after a failure.

### method `ReDefinition.Upscaler.TufxPostProcessing.Stop(string)`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L341)

The layers go back to drawing everything at TUFX's next blend, and what
ReDefinition's layer holds is let go.

### method `ReDefinition.Upscaler.TufxPostProcessing.Build(Vector2Int)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L356)

ReDefinition's layer on its own camera, made once TUFX has loaded its resources, and its output texture at
the display size; false where either is missing, with the split stopped.

### method `ReDefinition.Upscaler.TufxPostProcessing.AnyAfterEffectOn`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L413)

Whether any effect of the half after FSR is on in ReDefinition's layer this frame. Depth of field and motion
blur only count where the profile was split on the scene camera. Where the profile's layer is another's
(InternalCamera in IVA, the scaled camera in the map view), the rig has no depth or motion of that camera.
The two stay in front of FSR with the camera's own.

### method `ReDefinition.Upscaler.TufxPostProcessing.IsOn(Type)`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L424)

Whether an effect is enabled and supported in ReDefinition's layer, as its blend left it.

### method `ReDefinition.Upscaler.TufxPostProcessing.EnsureMotion(RenderTexture)`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L435)

The motion vectors at the display size for motion blur; false where there are none or the texture fails.
They are bound at the display size, since motion blur turns them into pixels by their texture's size
(\_CameraMotionVectorsTexture\_TexelSize.zw) and caps the blur by the output's.

### method `ReDefinition.Upscaler.TufxPostProcessing.ReleaseTextures`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L454)

Lets go of the output and the display-size motion vectors.

### method `ReDefinition.Upscaler.TufxPostProcessing.DestroyHost`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L462)

Destroys ReDefinition's layer with its object and camera; the next Build makes them anew.

### method `ReDefinition.Upscaler.TufxPostProcessing.ZBufferParamsOf(Camera)`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L476)

The \_ZBufferParams of a camera, which depth of field and motion blur linearise depth by (PostProcessing v2,
Builtins/DepthOfField.hlsl, Builtins/MotionBlur.shader). As UnityShaderVariables.cginc defines it, for a
reversed depth buffer (Direct3D 11's) and for the other.

### method `ReDefinition.Upscaler.TufxPostProcessing.Resolve`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L491)

Finds TUFX and every type and member of PostProcessing v2 the split reads, compiles the calls made every
frame and installs the hooks, once; false with the reason in unavailable where any of it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.Classify`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L608)

Anew whenever PostProcessing v2 knows another number of effects: another
mod's registered after the first look.

### method `ReDefinition.Upscaler.TufxPostProcessing.UpdateSettingsPostfix(object)`

[line 636](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L636)

PostProcessManager.UpdateSettings, after it blended a layer's settings: the
layer is its first argument, by position, which Harmony hands over without
an array of all of them. This decides which layer draws which effect. The other
half's effects are switched off for that frame. The next blend, which
starts from the defaults again, brings them back, so when the split ends
TUFX renders as without it. A redirected layer counts as the profile's by its
volumeLayer at that moment, so a camera change that moves the profile within a
frame is followed at once. ReDefinition's layer draws only in a
frame in which one was split.

### method `ReDefinition.Upscaler.TufxPostProcessing.DitheringPrefix(object)`

[line 682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L682)

Dithering.Render, for the uber pass of a layer on a redirected camera: no
noise. Its context by position, as above. Dithering stays out of the image FSR receives.
PostProcessing v2 dithers in the uber pass of every layer's last stack, the profile's and the ones TUFX
adds to the galaxy and scaled cameras for HDR, and noise added at render
size is noise FSR accumulates. Every layer on a redirected camera dithers with
a texture of alpha 0.5, which is no noise (Builtins/Dithering.hlsl).
ReDefinition's layer dithers the final image.

### method `ReDefinition.Upscaler.TufxPostProcessing.SwitchOff(Component,Type[])`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L705)

Switches the given effects off in a layer for this frame.

### method `ReDefinition.Upscaler.TufxPostProcessing.SwitchOff(Component,Type)`

[line 711](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L711)

Switches an effect off in a layer for this frame, where the layer has it; the next blend brings it back.

### method `ReDefinition.Upscaler.TufxPostProcessing.Bundle(Component,Type)`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L719)

A layer built before an effect was registered has none of it.

### method `ReDefinition.Upscaler.TufxPostProcessing.Break(Exception)`

[line 733](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L733)

Stops the split after an exception: the layers draw everything again until Dispose.

### method `ReDefinition.Upscaler.TufxPostProcessing.NeutralDither`

[line 743](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L743)

A one-texel texture of alpha 0.5, made once, which PostProcessing v2's dithering turns into no noise.

### method `ReDefinition.Upscaler.TufxPostProcessing.Names(Type[])`

[line 759](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L759)

The effects' type names, comma-separated, or "none".

### method `ReDefinition.Upscaler.TufxPostProcessing.TypeIn(Assembly,string)`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L772)

A type of PostProcessing v2 in TUFX's assembly; throws where it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.FieldOf(Type,string)`

[line 778](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L778)

An instance field, public or not; throws where it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.PropertyOf(Type,string,BindingFlags)`

[line 786](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L786)

A property with the given binding flags; throws where it is missing.

### method `ReDefinition.Upscaler.TufxPostProcessing.Setter(PropertyInfo)`

[line 794](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L794)

A compiled call of the property's setter on an object of its declaring type.

### method `ReDefinition.Upscaler.TufxPostProcessing.MethodOf(Type,string,Type[])`

[line 806](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L806)

An instance method, public or not, of the given parameter types; throws where it is missing.

## class `ReDefinition.Upscaler.TufxPostProcessing.Ids`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/TufxPostProcessing.cs#L153)

Kept apart, so that nothing outside the game touches Shader.

