# src/Upscaler/EveCloudMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs)

### class `ReDefinition.Upscaler.EveCloudMotion`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L32)

EVE's raymarched clouds and the upscaler's jitter.

EVE casts the clouds' rays through unity\_CameraInvProjection, the
projection Unity binds for the camera, but reprojects their history and
makes their motion vectors with the projection without the jitter:
DeferredRaymarchedVolumetricCloudsRenderer.OnPreRender takes
GL.GetGPUProjectionMatrix(VRUtils.GetNonJitteredProjectionMatrixForCamera
(targetCamera), false) for currentVP and keeps it for the next frame's
previousVP (Atmosphere.dll 3.2.2, decompiled; the matrices' use
disassembled from Scatterer-EVE/RaymarchCloud, which Scatterer puts in
place of EVE's). NVIDIA: "Ensure that all input to DLSS is properly
jittered. This includes secondary passes that might otherwise have not been
jittered" (DLSS Programming Guide, 31 March 2026, troubleshooting).

While EVE prepares the clouds for a camera the rig jitters, a Harmony
postfix hands it that camera's jittered projection, and the jitter it
handed is kept: EVE's motion vectors, half the change in normalized device
coordinates since its last frame, then carry half the change of the jitter
too, which CloudMotionVectors takes out again through
\_ReDefinitionCloudJitterDelta. Only inside OnPreRender -- EVE's
screen-space shadows and wet surfaces ask the same helper and stay as they
are.

### constant `ReDefinition.Upscaler.EveCloudMotion.RendererTypeName`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L36)

EVE's types by full name -- the clouds' renderer per camera, the helper that hands out the projection
without jitter, the composite onto the screen -- and the Harmony id of the hooks.

### constant `ReDefinition.Upscaler.EveCloudMotion.VrUtilsTypeName`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCloudMotion.ToScreenTypeName`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCloudMotion.HarmonyId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCloudMotion.KnownReconstruction`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L56)

The reconstruction whose motion vectors CloudMotionVectors reads: Scatterer
replaces EVE's own in EVE's shader dictionary ("replaced
ReconstructRaymarchedClouds in EVE shader dictionary" in KSP.log), and
its output was read (disassembled): the change in viewport position
since the last frame, below -1 where there is none, as Scatterer's
TemporalAntialiasing reads it. EVE's own, EVE/ReconstructRaymarchedClouds
in eveshaders.bundle of EVE 3.2.2, has one pass with three targets --
colour, historySecondaryBuffer, motion vectors (disassembled) -- where
Atmosphere.dll binds four: colour, motion vectors (RGHalf), distance
(RHalf), heuristics (DeferredRaymarchedVolumetricCloudsRenderer
.HandleRenderingCommands, InitRenderTextures). What EVE binds as
scattererReconstructedCloudMotionVectors then holds the secondary
buffer, and the motion vectors land in the distance's single channel:
with any other reconstruction, CloudMotionVectors works the clouds'
motion out from the cloud layer's shell (Shell).

### field `ReDefinition.Upscaler.EveCloudMotion.Enabled`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L60)

The Debug switch: jitter and motion vectors for the clouds together. Not
saved; on at every start.

### field `ReDefinition.Upscaler.EveCloudMotion.JitterDeltaId`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L64)

The global that hands CloudMotionVectors half the change of the jitter, and the properties EVE sets
on its composite: the clouds' fade and their shell's radii.

### field `ReDefinition.Upscaler.EveCloudMotion.FadeId`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.InnerRadiusId`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.OuterRadiusId`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.resolved`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L71)

EVE's members, looked up once by Resolve: the renderer's camera, its reconstruction shader, the
composite object and its material field; the composite material last found and when to look again.

### field `ReDefinition.Upscaler.EveCloudMotion.targetCamera`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.reconstructionShader`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.toScreen`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.compositeMaterial`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.composite`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.nextCompositeLookup`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCloudMotion.preparing`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L80)

The camera whose clouds EVE prepares right now, on the main thread.

### field `ReDefinition.Upscaler.EveCloudMotion.loggedOutcomes`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L81)

(with the comment of the run above)

### property `ReDefinition.Upscaler.EveCloudMotion.Present`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L84)

Whether EVE's volumetric clouds renderer is installed, with the camera field the hooks read.

### method `ReDefinition.Upscaler.EveCloudMotion.InstallHook`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L94)

From the addon's Awake, before any clouds render.

### method `ReDefinition.Upscaler.EveCloudMotion.BeforePreRender(object)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L135)

Runs inside EVE: nothing may escape.

### method `ReDefinition.Upscaler.EveCloudMotion.AfterPreRender(Exception)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L149)

Finalizer of EVE's OnPreRender: the camera prepared is forgotten however OnPreRender ended, and its
exception, where it threw, passes on unchanged.

### method `ReDefinition.Upscaler.EveCloudMotion.AfterNonJitteredProjection(Camera,Matrix4x4)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L156)

The parameter's name is EVE's own.

### field `ReDefinition.Upscaler.EveCloudMotion.lastJitter`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L182)

The jitter EVE was last handed per camera, by instance id.

### method `ReDefinition.Upscaler.EveCloudMotion.Jittered(Camera,Vector2)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L193)

Whether the rig jitters this camera for the frame EVE prepares, and by how
much in normalized device coordinates. CameraRedirect jitters in its own
OnPreRender, and Unity calls EVE's first where the rig's component was
added to the camera after EVE's -- in the space centre -- so the jitter is
applied from here where it is not yet (EnsureJitter). EVE is handed the
jitter the redirect applied, as long as the camera still has the
projection it applied it to. GL.GetGPUProjectionMatrix, which EVE puts the
projection through, leaves the first two rows as they are unless it
renders into a texture, which EVE does not ask for.

### method `ReDefinition.Upscaler.EveCloudMotion.Note(Camera,string)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L215)

Each change per camera, not every frame.

### method `ReDefinition.Upscaler.EveCloudMotion.ReconstructionShader`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L226)

The shader EVE reconstructs its clouds with, once it has looked it up --
read from the field behind the property, whose getter would look it up
itself, possibly before Scatterer has put its own in place. Null before.

### method `ReDefinition.Upscaler.EveCloudMotion.Fade`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L238)

EVE's fade on its cloud composite as the camera that rendered last left
it -- EVE sets it before each camera renders --, so the scene camera's
value of the frame before. Read without HasProperty, which asks the
shader for the property (Unity: "Checks if material's shader has a
property of a given name") while EVE only sets it on the material. 1
where there is no composite.

### method `ReDefinition.Upscaler.EveCloudMotion.Shell(float,float)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L252)

The radii of the clouds' shell around the body's centre, from the lowest
layer's base to the highest layer's top, in world units: EVE sets them on
its composite in OnPreRender (innerSphereRadius, outerSphereRadius:
planet radius plus the layers' altitudes, CloudsRaymarchedVolume), the
frame before's like Fade. False while there is none.

### method `ReDefinition.Upscaler.EveCloudMotion.Composite`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L265)

EVE's cloud composite material, looked up again once a second in case
EVE made another. Null where there is none.

### method `ReDefinition.Upscaler.EveCloudMotion.Resolve`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCloudMotion.cs#L281)

Looks EVE's renderer and composite members up once; each stays null where EVE lacks it.

