# src/Upscaler/CloudMotionVectors.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs)

### class `ReDefinition.Upscaler.CloudMotionVectors`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L36)

EVE's raymarched clouds in the motion vectors every upscaler and frame
generation read. Unity's motion vectors know only the depth buffer, which
the clouds do not write: over them they carry the sky's or the ground's
motion. NVIDIA: "Make sure all objects visible on screen have motion vectors
calculated correctly. Common places to miss out motion vectors include
animated foliage, the sky" (DLSS Programming Guide, 31 March 2026).

EVE binds the clouds' history at the scene camera's AfterForwardOpaque
(scattererReconstructedCloud) and, from Scatterer's reconstruction, their
motion vectors (scattererReconstructedCloudMotionVectors). They are read at
AfterForwardAlpha -- the camera's OnPostRender, where EVE puts the globals
back, runs before BeforeImageEffects (measured for UpscalerMasks) -- into a
copy of the rig's, without the jitter EveCloudMotion gave EVE, and blended
over Unity's where the rig captures those, at BeforeImageEffects, the way
Scatterer's TemporalAntialiasing blends the two (disassembled): the clouds'
where they cover the pixel, over the sky by their transmittance, over
geometry once less than a tenth of it is left.

With any other reconstruction -- EVE's own, without Scatterer, leaves no
motion vectors in that texture (EveCloudMotion.KnownReconstruction) -- the
clouds' motion is worked out instead (pass 4): each pixel's ray meets the
cloud layer's shell around the main body (EveCloudMotion.Shell) where it
enters it from below or above, or half way to where it leaves it from
inside, and that point, fixed to the body, moves by the camera's move
against the body (SceneMotion). The clouds' own drift over the body and
their depth inside the layer are left out. Without a main body, the clouds
keep Unity's.

### constant `ReDefinition.Upscaler.CloudMotionVectors.EvePass`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L40)

The cloud motion shader's passes: the clouds' motion from Scatterer's reconstruction, the blend over
Unity's motion vectors, and the clouds' motion worked out from the shell.

### constant `ReDefinition.Upscaler.CloudMotionVectors.BlendPass`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.CloudMotionVectors.ShellPass`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.CloudTextureId`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L46)

EVE's globals of the clouds' history and motion vectors, and the globals the passes read: fade,
texel size, the two motion textures and the depth for the blend, and pass 4's camera and shell.

### field `ReDefinition.Upscaler.CloudMotionVectors.CloudMotionTextureId`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.FadeId`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.TexelId`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.UnityMotionId`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.CloudMotionId`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.SceneDepthId`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.ProjectionId`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.InverseProjectionId`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.ViewToPrevClipId`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.OriginId`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.ShellId`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.loggedState`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L60)

What LogState last wrote, and whether it wrote at all: the log says each change once.

### field `ReDefinition.Upscaler.CloudMotionVectors.loggedFromShell`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.logged`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.material`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L65)

The material of the bundle's cloud motion shader, made once it is wanted.

### field `ReDefinition.Upscaler.CloudMotionVectors.judgedReconstruction`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L68)

The reconstruction shader last judged, with its verdict: null where it is
Scatterer's, why the clouds' motion comes from the shell otherwise.

### field `ReDefinition.Upscaler.CloudMotionVectors.reconstructionVerdict`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.clouds`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.unityMotion`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.buffer`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.bufferCamera`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.fromShell`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L76)

Whether the clouds take their motion from the shell (pass 4) rather
than from Scatterer's reconstruction, as judged last.

### field `ReDefinition.Upscaler.CloudMotionVectors.previousProjection`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L79)

The camera's pose against the main body the frame before, for pass 4.

### field `ReDefinition.Upscaler.CloudMotionVectors.previousPosition`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.previousRotation`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.previousBody`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.previousFrame`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.havePrevious`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Upscaler.CloudMotionVectors.updatedFrame`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L85)

(with the comment of the run above)

### property `ReDefinition.Upscaler.CloudMotionVectors.Active`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L88)

Whether this frame's capture blends the clouds in, as recorded last.

### property `ReDefinition.Upscaler.CloudMotionVectors.State`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L91)

Why not, for the diagnostics; null while they are blended in.

### method `ReDefinition.Upscaler.CloudMotionVectors.Record(Camera,Vector2Int)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L94)

Every frame, before the scene camera renders.

### method `ReDefinition.Upscaler.CloudMotionVectors.Sample(Camera)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L137)

As the scene camera culls, once a frame, after LateUpdate, where KSP places
the flight camera, and with the frame's state decided (SharedFrame): pass
4's inputs as globals, read by the buffer recorded for this frame at
AfterForwardAlpha. The projection without jitter, built from the camera's
planes and field of view as UnityMotionRepair builds it; the camera against
the body's centre in camera space, with the squared distances to the
shell's two spheres (|o|^2 - r^2) taken in double, which single precision
would lose hundreds of kilometres from the centre; and from camera space
into the frame before's clip space through the camera's move against the
body -- SceneMotion's matrix with an identity for this frame's projection.
Until there is a frame before with the same body, w of the origin is 0 and
the shader leaves the clouds out.

### method `ReDefinition.Upscaler.CloudMotionVectors.Capture(CommandBuffer,RenderTargetIdentifier,RenderTexture,RenderTexture)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L185)

The scene's motion vectors into the rig's capture, after the depth is
copied -- Unity's, or those with the distant planets' merged in
(ScaledSpaceMotion): straight into motionVectors, or with the clouds
recorded for this frame into a copy of their own and blended from there.

### method `ReDefinition.Upscaler.CloudMotionVectors.Dispose`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L201)

Takes the buffer off its camera and frees the textures and the material.

### method `ReDefinition.Upscaler.CloudMotionVectors.Why(Camera)`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L213)

Null where the clouds can be blended in this frame, the reason otherwise; decides fromShell and
makes the material on the way.

### method `ReDefinition.Upscaler.CloudMotionVectors.LogState`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L259)

Each change once, not every frame.

### method `ReDefinition.Upscaler.CloudMotionVectors.Detach`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/CloudMotionVectors.cs#L276)

Takes the command buffer off the camera it was added to and releases it.

