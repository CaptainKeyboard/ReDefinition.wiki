# src/Upscaler/MotionVectors/EveCloudMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs)

## class `ReDefinition.Upscaler.EveCloudMotion`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L32)

EVE's raymarched clouds and the upscaler's jitter.

EVE casts the clouds' rays through unity\_CameraInvProjection, the
projection Unity binds for the camera. It reprojects their history and
makes their motion vectors with the projection without the jitter.
DeferredRaymarchedVolumetricCloudsRenderer.OnPreRender takes
GL.GetGPUProjectionMatrix(VRUtils.GetNonJitteredProjectionMatrixForCamera
(targetCamera), false) for currentVP and keeps it for the next frame's
previousVP (Atmosphere.dll 3.2.2, decompiled). The matrices' use is
disassembled from Scatterer-EVE/RaymarchCloud, which Scatterer puts in
place of EVE's. NVIDIA: "Ensure that all input to DLSS is properly
jittered. This includes secondary passes that might otherwise have not been
jittered" (DLSS Programming Guide, 31 March 2026, troubleshooting).

While EVE prepares the clouds for a camera the rig jitters, a Harmony
postfix hands it that camera's jittered projection, and the jitter it
handed is kept. EVE's motion vectors, half the change in normalized device
coordinates since its last frame, then carry half the change of the jitter
too. CloudMotionVectors takes that out again through
\_ReDefinitionCloudJitterDelta. The postfix works only inside OnPreRender: EVE's
screen-space shadows and wet surfaces ask the same helper and stay as they
are.

### constant `ReDefinition.Upscaler.EveCloudMotion.RendererTypeName`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L36)

EVE's types by full name -- the clouds' renderer per camera, the helper that hands out the projection
without jitter, the composite onto the screen -- and the Harmony id of the hooks.

### constant `ReDefinition.Upscaler.EveCloudMotion.VrUtilsTypeName`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCloudMotion.ToScreenTypeName`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCloudMotion.HarmonyId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCloudMotion.KnownReconstruction`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L49)

The reconstruction whose motion vectors CloudMotionVectors reads: Scatterer
replaces EVE's own in EVE's shader dictionary ("replaced
ReconstructRaymarchedClouds in EVE shader dictionary" in KSP.log), and
its output was read (disassembled). That output is the change in viewport position
since the last frame, below -1 where there is none, as Scatterer's
TemporalAntialiasing reads it. With any other reconstruction,
CloudMotionVectors works the clouds' motion out from the cloud layer's
shell (Shell), as it does for EVE's own (CloudMotionVectors.Why).

### field `ReDefinition.Upscaler.EveCloudMotion.Enabled`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L53)

The Debug switch: jitter and motion vectors for the clouds together. Not
saved; on at every start.

### field `ReDefinition.Upscaler.EveCloudMotion.JitterDeltaId`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L57)

The global that hands CloudMotionVectors half the change of the jitter, and the properties EVE sets
on its composite: the clouds' fade and their shell's radii.

### field `ReDefinition.Upscaler.EveCloudMotion.FadeId`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.InnerRadiusId`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.OuterRadiusId`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.resolved`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L64)

EVE's members, looked up once by Resolve: the renderer's camera, its reconstruction shader, the
composite object and its material field; the composite material last found and when to look again.

### field `ReDefinition.Upscaler.EveCloudMotion.targetCamera`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.reconstructionShader`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.toScreen`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.compositeMaterial`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.composite`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.nextCompositeLookup`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.preparing`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L73)

The camera whose clouds EVE prepares right now, on the main thread.

### field `ReDefinition.Upscaler.EveCloudMotion.loggedOutcomes`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L74)

(with the comment of the run above)

### property `ReDefinition.Upscaler.EveCloudMotion.Present`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L77)

Whether EVE's volumetric clouds renderer is installed, with the camera field the hooks read.

### method `ReDefinition.Upscaler.EveCloudMotion.InstallHook`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L87)

From the addon's Awake, before any clouds render.

### method `ReDefinition.Upscaler.EveCloudMotion.BeforePreRender(object)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L128)

Runs inside EVE: nothing may escape.

### method `ReDefinition.Upscaler.EveCloudMotion.AfterPreRender(Exception)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L142)

Finalizer of EVE's OnPreRender: the camera prepared is forgotten however OnPreRender ended, and its
exception, where it threw, passes on unchanged.

### method `ReDefinition.Upscaler.EveCloudMotion.AfterNonJitteredProjection(Camera,Matrix4x4)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L149)

The parameter's name is EVE's own.

### field `ReDefinition.Upscaler.EveCloudMotion.lastJitter`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L175)

The jitter EVE was last handed per camera, by instance id.

### method `ReDefinition.Upscaler.EveCloudMotion.Jittered(Camera,Vector2)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L186)

Whether the rig jitters this camera for the frame EVE prepares, and by how
much in normalized device coordinates. CameraRedirect jitters in its own
OnPreRender. Unity calls EVE's first where the rig's component was
added to the camera after EVE's, in the space centre, so the jitter is
applied from here where it is not yet (EnsureJitter). EVE is handed the
jitter the redirect applied, as long as the camera still has the
projection it applied it to. GL.GetGPUProjectionMatrix, which EVE puts the
projection through, leaves the first two rows as they are unless it
renders into a texture, which EVE does not ask for.

### method `ReDefinition.Upscaler.EveCloudMotion.Note(Camera,string)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L208)

Each change per camera, not every frame.

### method `ReDefinition.Upscaler.EveCloudMotion.ReconstructionShader`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L219)

The shader EVE reconstructs its clouds with, once it has looked it up --
read from the field behind the property, whose getter would look it up
itself, possibly before Scatterer has put its own in place. Null before.

### method `ReDefinition.Upscaler.EveCloudMotion.Fade`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L231)

EVE's fade on its cloud composite as the camera that rendered last left
it -- EVE sets it before each camera renders --, so the scene camera's
value of the frame before. Read without HasProperty, which asks the
shader for the property (Unity: "Checks if material's shader has a
property of a given name") while EVE only sets it on the material. 1
where there is no composite.

### method `ReDefinition.Upscaler.EveCloudMotion.Shell(float,float)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L245)

The radii of the clouds' shell around the body's centre, from the lowest
layer's base to the highest layer's top, in world units. EVE sets them on
its composite in OnPreRender (innerSphereRadius, outerSphereRadius:
planet radius plus the layers' altitudes, CloudsRaymarchedVolume), the
frame before's like Fade. False while there is none.

### method `ReDefinition.Upscaler.EveCloudMotion.Composite`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L258)

EVE's cloud composite material, looked up again once a second in case
EVE made another. Null where there is none.

### method `ReDefinition.Upscaler.EveCloudMotion.Resolve`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/EveCloudMotion.cs#L274)

Looks EVE's renderer and composite members up once; each stays null where EVE lacks it.

