# src/Upscaler/ScaledSpaceMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs)

### class `ReDefinition.Upscaler.ScaledSpaceMotion`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L32)

The distant planets' own motion in the motion vectors.

Camera ScaledSpace draws the planets seen from afar, their atmospheres and
the clouds on them; Camera 00 draws the near scene over it. The rig's motion
vectors are Camera 00's, and where it draws nothing -- depth at the far
plane -- Unity fills them with its camera motion at infinity: the camera's
turn, nothing of the planet's rotation or of the vessel travelling along its
orbit. A planet that moves across the screen, fast under time warp, is then
reprojected as if it stood still, and trails.

KSP places and turns every scaled body in LateUpdate (ScaledMovement:
position from ScaledSpace.LocalToScaledSpace, rotation from the body's), and
hides a faded one by disabling its renderer (ScaledSpaceFader, decompiled).
As the scene camera culls, after LateUpdate, the bodies in view are taken
with their transforms and the scaled camera's view and projection. A pass of
the cloud motion shader then follows the scaled camera's ray through every
pixel Camera 00 left empty to the nearest body it meets, on the surface or,
passing it, in the atmosphere around it, moves that point back by the body's
change of transform since the frame before, and writes the difference of the
two projections in Unity's encoding. EVE's clouds are blended over the
result (CloudMotionVectors). The scaled camera itself is left as it is.

What a shader moves -- EVE's two-dimensional cloud layers drifting over the
planet -- keeps the planet's motion under it.

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.CameraName`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L35)

The scaled camera's name, the merge pass of the cloud motion shader, and the most bodies it is given.

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.MergePass`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.MaxBodies`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.UnityMotionId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L40)

The merge pass's inputs: Unity's motion vectors and depth, the texel size, the bodies and the scaled camera.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.SceneDepthId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.TexelId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.SpheresId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.MotionsId`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.BodyCountId`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.ViewProjectionId`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.PreviousViewProjectionId`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.InverseViewProjectionId`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.CameraPositionId`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L49)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.NotLogged`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L52)

The last state written to the log, so that each change is logged once.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.loggedState`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L53)

(with the comment of the run above)

### struct `ReDefinition.Upscaler.ScaledSpaceMotion.Body`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L56)

A body in view of the scaled camera, as Sample takes it this frame.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.AngularSize`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L61)

Its outer radius over its distance, to keep the largest on screen; its centre and radius in scaled
space; its atmosphere's radius, 0 with the camera inside it; and the change of its transform that
moves a point back to where it stood the frame before.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.Sphere`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.Outer`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.Motion`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.previousLocalToWorld`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L69)

Every body's transform of the frame before; the bodies in view; the arrays the shader is given (the spheres,
then the outer radii, and the motions); and the order of the bodies, largest on screen first.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.bodies`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.spheres`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.motions`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Larger`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.camera`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L77)

The scaled camera; the copy of Unity's motion vectors and the merged result; the merge material; the
scaled camera's view and projection of the frame before; and the frame Sample last ran in.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.scene`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.merged`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.material`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.previousViewProjection`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.havePrevious`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.updatedFrame`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L83)

(with the comment of the run above)

### property `ReDefinition.Upscaler.ScaledSpaceMotion.Active`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L86)

Whether this frame's capture takes the distant planets' motion.

### property `ReDefinition.Upscaler.ScaledSpaceMotion.State`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L89)

Why not, for the diagnostics; null while it does.

### property `ReDefinition.Upscaler.ScaledSpaceMotion.Merged`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L92)

The merged motion vectors, for the clouds to be blended over.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Attach(List<CameraRedirect>,Vector2Int)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L99)

Once the cameras are redirected: the scaled camera among them, whose
drawing is in the rig's image.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Merge(CommandBuffer,RenderTexture,Vector2Int)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L120)

In the scene camera's capture: its motion vectors into a copy, and the
distant planets' over them where it drew nothing.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Sample`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L132)

As the scene camera culls, once a frame: the bodies in view and the
scaled camera, as this frame draws them. Globals, read by the capture at
the scene camera's BeforeImageEffects.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Detach`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L201)

Drops the scaled camera, the bodies' last transforms and the textures; the merge stays off until Attach.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Dispose`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L213)

Detach, and the material destroyed with it, when the rig goes.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Prepare(Vector2Int)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L221)

The material and the two textures at the render size; why not, or null when all are there.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.LogState`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/ScaledSpaceMotion.cs#L240)

Each change once, not every frame.

