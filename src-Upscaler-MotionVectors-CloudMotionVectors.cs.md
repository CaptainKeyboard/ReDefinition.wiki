# src/Upscaler/MotionVectors/CloudMotionVectors.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs)

## class `ReDefinition.Upscaler.CloudMotionVectors`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L29)

EVE's raymarched clouds in the motion vectors every upscaler and frame
generation read. Unity's motion vectors know only the depth buffer, which
the clouds do not write: over them they carry the sky's or the ground's
motion. NVIDIA: "Make sure all objects visible on screen have motion vectors
calculated correctly. Common places to miss out motion vectors include
animated foliage, the sky" (DLSS Programming Guide, 31 March 2026).

EVE binds the clouds' history at the scene camera's AfterForwardOpaque
(scattererReconstructedCloud) and, from Scatterer's reconstruction, their
motion vectors (scattererReconstructedCloudMotionVectors). They are read at
AfterForwardAlpha into a copy of the rig's, without the jitter EveCloudMotion
gave EVE. At BeforeImageEffects they are blended over Unity's where the rig
captures those, the way Scatterer's TemporalAntialiasing blends the two
(disassembled). The blend takes the clouds' where they cover the pixel, over
the sky by their transmittance, over geometry once less than a tenth of it is left.

With any other reconstruction (EVE's own, without Scatterer, leaves no
motion vectors in that texture: EveCloudMotion.KnownReconstruction) the
clouds' motion is worked out instead from the cloud layer's shell (pass 4,
fromShell). Without a main body, the clouds keep Unity's.

### constant `ReDefinition.Upscaler.CloudMotionVectors.EvePass`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L33)

The cloud motion shader's passes: the clouds' motion from Scatterer's reconstruction, the blend over
Unity's motion vectors, and the clouds' motion worked out from the shell.

### constant `ReDefinition.Upscaler.CloudMotionVectors.BlendPass`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.CloudMotionVectors.ShellPass`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.CloudTextureId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L42)

EVE's globals of the clouds' history and motion vectors, and the globals the passes read: fade,
texel size, the two motion textures and the depth for the blend, and pass 4's camera and shell.
Until there is a frame before with the same body, w of pass 4's origin is 0 and the shader leaves the
clouds out. The shell holds the squared distances to its two spheres (|o|^2 - r^2), taken in double,
which single precision would lose hundreds of kilometres from the centre.

### field `ReDefinition.Upscaler.CloudMotionVectors.CloudMotionTextureId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.FadeId`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.TexelId`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.UnityMotionId`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.CloudMotionId`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.SceneDepthId`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.ProjectionId`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.InverseProjectionId`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.ViewToPrevClipId`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.OriginId`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.ShellId`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.loggedState`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L56)

What LogState last wrote, and whether it wrote at all: the log says each change once.

### field `ReDefinition.Upscaler.CloudMotionVectors.loggedFromShell`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.logged`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.material`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L61)

The material of the bundle's cloud motion shader, made once it is wanted.

### field `ReDefinition.Upscaler.CloudMotionVectors.judgedReconstruction`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L64)

The reconstruction shader last judged, with its verdict: null where it is
Scatterer's, why the clouds' motion comes from the shell otherwise.

### field `ReDefinition.Upscaler.CloudMotionVectors.reconstructionVerdict`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.clouds`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.unityMotion`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.buffer`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.bufferCamera`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.fromShell`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L77)

Whether the clouds take their motion from the shell (pass 4) rather
than from Scatterer's reconstruction, as judged last. Each pixel's ray meets the
cloud layer's shell around the main body (EveCloudMotion.Shell) where it
enters it from below or above, or half way to where it leaves it from
inside. That point, fixed to the body, moves by the camera's move
against the body (SceneMotion). The clouds' own drift over the body and
their depth inside the layer are left out.

### field `ReDefinition.Upscaler.CloudMotionVectors.previousProjection`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L80)

The camera's pose against the main body the frame before, for pass 4.

### field `ReDefinition.Upscaler.CloudMotionVectors.previousPosition`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.previousRotation`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.previousBody`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.previousFrame`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.havePrevious`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.updatedFrame`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L86)

(with the comment of the run above)

### property `ReDefinition.Upscaler.CloudMotionVectors.Active`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L89)

Whether this frame's capture blends the clouds in, as recorded last.

### property `ReDefinition.Upscaler.CloudMotionVectors.State`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L92)

Why not, for the diagnostics; null while they are blended in.

### method `ReDefinition.Upscaler.CloudMotionVectors.Record(Camera,Vector2Int)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L97)

Every frame, before the scene camera renders. The buffer reads the clouds' motion at AfterForwardAlpha:
the camera's OnPostRender, where EVE puts the globals back, runs before BeforeImageEffects (measured for
UpscalerMasks).

### method `ReDefinition.Upscaler.CloudMotionVectors.Sample(Camera)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L136)

As the scene camera culls, once a frame, after LateUpdate, where KSP places
the flight camera, and with the frame's state decided (SharedFrame). It sets pass
4's inputs as globals, read by the buffer recorded for this frame at
AfterForwardAlpha. Those are the projection without jitter, built from the camera's
planes and field of view as UnityMotionRepair builds it, and the camera against
the body's centre in camera space with the shell's squared distances.
A matrix takes camera space into the frame before's clip space through the camera's move against the
body: SceneMotion's matrix with an identity for this frame's projection.

### method `ReDefinition.Upscaler.CloudMotionVectors.Capture(CommandBuffer,RenderTargetIdentifier,RenderTexture,RenderTexture)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L184)

The scene's motion vectors into the rig's capture, after the depth is
copied. They are Unity's, or those with the distant planets' merged in
(ScaledSpaceMotion). They go straight into motionVectors, or with the clouds
recorded for this frame into a copy of their own and blended from there.

### method `ReDefinition.Upscaler.CloudMotionVectors.Dispose`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L200)

Takes the buffer off its camera and frees the textures and the material.

### method `ReDefinition.Upscaler.CloudMotionVectors.Why(Camera)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L217)

Null where the clouds can be blended in this frame, the reason otherwise; decides fromShell and
makes the material on the way. EVE's own reconstruction, EVE/ReconstructRaymarchedClouds in
eveshaders.bundle of EVE 3.2.2, has one pass with three targets (colour, historySecondaryBuffer, motion
vectors; disassembled), where Atmosphere.dll binds four. Those are colour, motion vectors (RGHalf),
distance (RHalf), heuristics (DeferredRaymarchedVolumetricCloudsRenderer.HandleRenderingCommands,
InitRenderTextures). What EVE binds as scattererReconstructedCloudMotionVectors then holds the secondary
buffer, and the motion vectors land in the distance's single channel.

### method `ReDefinition.Upscaler.CloudMotionVectors.LogState`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L263)

Each change once, not every frame.

### method `ReDefinition.Upscaler.CloudMotionVectors.Detach`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/CloudMotionVectors.cs#L280)

Takes the command buffer off the camera it was added to and releases it.

