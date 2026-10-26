# src/Upscaler/ScattererCompatibility.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs)

### class `ReDefinition.Upscaler.ScattererCompatibility`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L49)

Scatterer's raymarched godrays -- light shafts through EVE's clouds,
useRaymarchedCloudGodrays in its config -- size
themselves by the screen, not by their camera: RaymarchedGodraysRenderer
.Init sets screenWidth = Screen.width, renders at a quarter of it
(renderWidth = screenWidth / 4; renderHeight = screenHeight / 4, or / 2
with terrain godrays) and tells its shader so (godrayRenderingResolution);
afterwards only screenshots resize them (ResizeRenderTextures). A camera
the rig renders smaller gets godrays made for the screen.

A renderer gets its camera's size -- pixelWidth, which for a redirected
camera is the rig texture's and for any other the screen's, as Scatterer
takes it -- the fraction Scatterer takes of it, as Scatterer's Init left it
in screenWidth over renderWidth, and Scatterer's own ResizeRenderTextures,
but only when the size really differs: a resize releases the godrays'
history as Scatterer's own screenshot resize does.
Checked whenever the rig attaches or detaches, and -- since Scatterer
makes godrays whenever it loads a body's effects, often with the rig long
in place (SkyNode.Init) -- straight after each Init, through a Harmony
postfix.

And their history leaves copies of a vessel's outline in the sky while the
camera turns. RaymarchScatteringOcclusion reads last frame's occlusion
(historyGodrayOcclusionBuffer) and its depth (historyGodrayDepthBuffer) at
the reprojected position and keeps the occlusion where the depth matches --
sky against sky, geometry against geometry (disassembled from
scatterershaders-directx). The depth texture is made with point filtering,
the occlusion texture with bilinear (Init: CreateVRFlipFlopRT ... ARGBHalf,
FilterMode.Bilinear), at a quarter of the width. Beside a vessel's edge the
depth read is the sky's and passes, while the occlusion read mixes in the
vessel's texel; the sky keeps about two thirds of its history a frame at
slow turns, so each frame's edge stays behind as one more fading outline.
Measured with the scene probe, the upscaler, frame generation and
raytracing off: the outlines go with useRaymarchedCloudGodrays off, stay
with the terrain godrays off, and go with the history read with point
filtering. The same texture is the next frame's history and this frame's
godrays, which the sky upsamples, so it is set per frame after Scatterer's
OnPreCull has chosen the pair: the history it reads to point, the one it
writes to bilinear, as Scatterer made it.

### constant `ReDefinition.Upscaler.ScattererCompatibility.GodraysTypeName`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L52)

Scatterer's godrays renderer by full type name, and the Harmony id of the sizing hook on its Init.

### constant `ReDefinition.Upscaler.ScattererCompatibility.HarmonyId`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L53)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ScattererCompatibility.HarmonyHistoryId`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L55)

Its own id: a failure takes back only this hook, not the one above.

### field `ReDefinition.Upscaler.ScattererCompatibility.resolved`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L60)

Whether Resolve has run, and the renderer's type and members it found: the screen and render sizes, the
occlusion material and downscaled depth Init makes, ResizeRenderTextures, Init, OnPreCull, the godray textures,
which of each pair is written this frame, and the camera; historyWarned: WarnHistory has warned once.

### field `ReDefinition.Upscaler.ScattererCompatibility.godraysType`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.screenWidth`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.screenHeight`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.renderWidth`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.renderHeight`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.occlusionMaterial`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.downscaledDepth`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.resize`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.init`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.preCull`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.godraysTextures`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.useFlipBuffer`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.targetCamera`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.historyWarned`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L74)

(with the comment of the run above)

### property `ReDefinition.Upscaler.ScattererCompatibility.Present`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L77)

Whether Scatterer's godrays are installed with every member the sizing needs.

### method `ReDefinition.Upscaler.ScattererCompatibility.InstallHook`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L88)

From the addon's Awake, before any scene has godrays.

### field `ReDefinition.Upscaler.ScattererCompatibility.pickTexture`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L134)

Read every frame per renderer through compiled calls: godraysRT is a
FlipFlop&lt;FlipFlop&lt;RenderTexture&gt;&gt; struct, which FieldInfo.GetValue and its
indexer's PropertyInfo box at each read, and so is useFlipBuffer's bool.
Null where they could not be made, or once a call was refused: then by
reflection, as before.

### field `ReDefinition.Upscaler.ScattererCompatibility.cameraOf`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.flipBufferOf`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScattererCompatibility.skyNodeOf`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L139)

Scatterer's OnPreCull renders nothing while its sky node is gone or in
scaled space; nothing to set then. Null where not found: set anyway.

### field `ReDefinition.Upscaler.ScattererCompatibility.inScaledSpaceOf`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L140)

(with the comment of the run above)

### method `ReDefinition.Upscaler.ScattererCompatibility.AfterPreCull(object)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L143)

Runs inside Scatterer: nothing may escape.

### method `ReDefinition.Upscaler.ScattererCompatibility.WarnHistory(Exception)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L192)

Warns once that the godray history could not be set to point filtering.

### method `ReDefinition.Upscaler.ScattererCompatibility.CompileHistoryReads`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L202)

Compiles the per-frame reads AfterPreCull uses -- the textures' indexers, the camera, the flip flag, the sky
node and whether it is in scaled space; leaves pickTexture null where they cannot be made.

### field `ReDefinition.Upscaler.ScattererCompatibility.indexers`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L236)

Scatterer's FlipFlop&lt;T&gt;: its indexer by bool, per closed type.

### field `ReDefinition.Upscaler.ScattererCompatibility.FlipTrue`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L238)

The indexer's argument, made once: read every frame per renderer.

### field `ReDefinition.Upscaler.ScattererCompatibility.FlipFalse`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L239)

(with the comment of the run above)

### method `ReDefinition.Upscaler.ScattererCompatibility.Pick(object,bool)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L242)

The half of a Scatterer FlipFlop that `flip` picks, through its bool indexer.

### method `ReDefinition.Upscaler.ScattererCompatibility.Filter(RenderTexture,FilterMode)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L256)

Sets a texture's filter mode where it differs.

### method `ReDefinition.Upscaler.ScattererCompatibility.AfterInit(object,bool)`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L262)

Runs inside Scatterer: nothing may escape.

### method `ReDefinition.Upscaler.ScattererCompatibility.AfterRenderSizeChange(string)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L286)

Sizes every godrays renderer in the scene for its camera, after the rig changed the render size.

### method `ReDefinition.Upscaler.ScattererCompatibility.Size(Component)`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L312)

True when the renderer was resized; false when it was right already
or is not set up yet -- Init sizes that one, and the hook follows.

### field `ReDefinition.Upscaler.ScattererCompatibility.divisors`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L345)

The fraction of its screen Scatterer renders a renderer's godrays at, as its
Init set them -- a quarter of the width, a half or a quarter of the height --,
read once per renderer before anything here changes them: afterwards both
sizes are the ones set here, in the same ratio. Zero where Init has not run.

### method `ReDefinition.Upscaler.ScattererCompatibility.Divisor(Component)`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L348)

The renderer's fraction of its screen (see divisors), read and kept on first ask.

### method `ReDefinition.Upscaler.ScattererCompatibility.Resolve`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScattererCompatibility.cs#L361)

Looks Scatterer's godrays type and members up by reflection, once; warns when some are missing.

