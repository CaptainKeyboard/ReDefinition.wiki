# src/Upscaler/Compatibility/ScattererCompatibility.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs)

## class `ReDefinition.Upscaler.ScattererCompatibility`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L25)

Scatterer's raymarched godrays, the light shafts through EVE's clouds
(useRaymarchedCloudGodrays in its config), size
themselves by the screen, not by their camera. RaymarchedGodraysRenderer
.Init sets screenWidth = Screen.width, renders at a quarter of it
(renderWidth = screenWidth / 4; renderHeight = screenHeight / 4, or / 2
with terrain godrays) and tells its shader so (godrayRenderingResolution).
Afterwards only screenshots resize them (ResizeRenderTextures). A camera
the rig renders smaller gets godrays made for the screen. Size gives each
renderer its camera's size.

The godrays' history also leaves copies of a vessel's outline in the sky
while the camera turns (AfterPreCull, Filter). The same texture is the next
frame's history and this frame's godrays, which the sky upsamples, so its
filter mode is set per frame.

### constant `ReDefinition.Upscaler.ScattererCompatibility.GodraysTypeName`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L28)

Scatterer's godrays renderer by full type name, and the Harmony id of the sizing hook on its Init.

### constant `ReDefinition.Upscaler.ScattererCompatibility.HarmonyId`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L29)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ScattererCompatibility.HarmonyHistoryId`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L31)

Its own id: a failure takes back only this hook, not the one above.

### field `ReDefinition.Upscaler.ScattererCompatibility.resolved`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L36)

Whether Resolve has run, and the renderer's type and members it found. They are the screen and render sizes, the
occlusion material and downscaled depth Init makes, ResizeRenderTextures, Init, OnPreCull, the godray textures,
which of each pair is written this frame, and the camera. historyWarned: WarnHistory has warned once.

### field `ReDefinition.Upscaler.ScattererCompatibility.godraysType`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.screenWidth`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.screenHeight`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.renderWidth`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.renderHeight`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.occlusionMaterial`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.downscaledDepth`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.resize`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.init`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.preCull`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.godraysTextures`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.useFlipBuffer`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.targetCamera`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.historyWarned`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L50)

(with the comment of the run above)

### property `ReDefinition.Upscaler.ScattererCompatibility.Present`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L53)

Whether Scatterer's godrays are installed with every member the sizing needs.

### method `ReDefinition.Upscaler.ScattererCompatibility.InstallHook`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L64)

From the addon's Awake, before any scene has godrays.

### field `ReDefinition.Upscaler.ScattererCompatibility.pickTexture`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L110)

Read every frame per renderer through compiled calls: godraysRT is a
FlipFlop&lt;FlipFlop&lt;RenderTexture&gt;&gt; struct, which FieldInfo.GetValue and its
indexer's PropertyInfo box at each read, and so is useFlipBuffer's bool.
Null where they could not be made, or once a call was refused: then by
reflection, as before.

### field `ReDefinition.Upscaler.ScattererCompatibility.cameraOf`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.flipBufferOf`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.skyNodeOf`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L115)

Scatterer's OnPreCull renders nothing while its sky node is gone or in
scaled space; nothing to set then. Null where not found: set anyway.

### field `ReDefinition.Upscaler.ScattererCompatibility.inScaledSpaceOf`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L116)

(with the comment of the run above)

### method `ReDefinition.Upscaler.ScattererCompatibility.AfterPreCull(object)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L126)

Runs inside Scatterer: nothing may escape. After Scatterer's OnPreCull has chosen the pair, it sets the
history it reads to point filtering and the one it writes to bilinear, as Scatterer made it. The history
leaves copies of a vessel's outline in the sky while the camera turns. RaymarchScatteringOcclusion reads
last frame's occlusion (historyGodrayOcclusionBuffer) and its depth (historyGodrayDepthBuffer) at the
reprojected position and keeps the occlusion where the depth matches, sky against sky, geometry against
geometry (disassembled from scatterershaders-directx). The depth texture is made with point filtering, the
occlusion texture with bilinear (Init: CreateVRFlipFlopRT ... ARGBHalf, FilterMode.Bilinear), at a quarter
of the width.

### method `ReDefinition.Upscaler.ScattererCompatibility.WarnHistory(Exception)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L175)

Warns once that the godray history could not be set to point filtering.

### method `ReDefinition.Upscaler.ScattererCompatibility.CompileHistoryReads`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L185)

Compiles the per-frame reads AfterPreCull uses -- the textures' indexers, the camera, the flip flag, the sky
node and whether it is in scaled space; leaves pickTexture null where they cannot be made.

### field `ReDefinition.Upscaler.ScattererCompatibility.indexers`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L219)

Scatterer's FlipFlop&lt;T&gt;: its indexer by bool, per closed type.

### field `ReDefinition.Upscaler.ScattererCompatibility.FlipTrue`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L221)

The indexer's argument, made once: read every frame per renderer.

### field `ReDefinition.Upscaler.ScattererCompatibility.FlipFalse`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L222)

(with the comment of the run above)

### method `ReDefinition.Upscaler.ScattererCompatibility.Pick(object,bool)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L225)

The half of a Scatterer FlipFlop that `flip` picks, through its bool indexer.

### method `ReDefinition.Upscaler.ScattererCompatibility.Filter(RenderTexture,FilterMode)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L243)

Sets a texture's filter mode where it differs. Beside a vessel's edge the depth read is the sky's and passes,
while the occlusion read mixes in the vessel's texel. The sky keeps about two thirds of its history a frame
at slow turns, so each frame's edge stays behind as one more fading outline. Measured with the scene probe,
the upscaler, frame generation and raytracing off: the outlines go with useRaymarchedCloudGodrays off, stay
with the terrain godrays off, and go with the history read with point filtering.

### method `ReDefinition.Upscaler.ScattererCompatibility.AfterInit(object,bool)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L250)

Runs inside Scatterer: nothing may escape. Scatterer makes godrays whenever it loads a body's effects, often
with the rig long in place (SkyNode.Init), so a Harmony postfix sizes the renderer straight after each Init.

### method `ReDefinition.Upscaler.ScattererCompatibility.AfterRenderSizeChange(string)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L275)

Sizes every godrays renderer in the scene for its camera, after the rig changed the render size. It is
checked whenever the rig attaches or detaches.

### method `ReDefinition.Upscaler.ScattererCompatibility.Size(Component)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L305)

True when the renderer was resized; false when it was right already
or is not set up yet (Init sizes that one, and the hook follows). A renderer gets its camera's size,
pixelWidth, which for a redirected camera is the rig texture's and for any other the screen's, as
Scatterer takes it. It gets the fraction Scatterer takes of it, as Scatterer's Init left it in screenWidth
over renderWidth, and Scatterer's own ResizeRenderTextures does the resize. It is resized only when the
size really differs: a resize releases the godrays' history as Scatterer's own screenshot resize does.

### field `ReDefinition.Upscaler.ScattererCompatibility.divisors`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L338)

The fraction of its screen Scatterer renders a renderer's godrays at, as its
Init set them: a quarter of the width, a half or a quarter of the height.
Read once per renderer before anything here changes them, as afterwards both
sizes are the ones set here, in the same ratio. Zero where Init has not run.

### method `ReDefinition.Upscaler.ScattererCompatibility.Divisor(Component)`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L341)

The renderer's fraction of its screen (see divisors), read and kept on first ask.

### method `ReDefinition.Upscaler.ScattererCompatibility.Resolve`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/ScattererCompatibility.cs#L354)

Looks Scatterer's godrays type and members up by reflection, once; warns when some are missing.

