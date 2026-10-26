# src/Upscaler/MotionVectors/ScaledSpaceMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs)

## class `ReDefinition.Upscaler.ScaledSpaceMotion`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L26)

The distant planets' own motion in the motion vectors.

Camera ScaledSpace draws the planets seen from afar, their atmospheres and
the clouds on them; Camera 00 draws the near scene over it. The rig's motion
vectors are Camera 00's. Where it draws nothing (depth at the far
plane) Unity fills them with its camera motion at infinity: the camera's
turn, nothing of the planet's rotation or of the vessel travelling along its
orbit. A planet that moves across the screen, fast under time warp, is then
reprojected as if it stood still, and trails.

As the scene camera culls, after LateUpdate, the bodies in view are taken
with their transforms and the scaled camera's view and projection (Sample).
A pass of the cloud motion shader then writes the planets' motion (Merge).
EVE's clouds are blended over the
result (CloudMotionVectors). The scaled camera itself is left as it is.

What a shader moves -- EVE's two-dimensional cloud layers drifting over the
planet -- keeps the planet's motion under it.

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.CameraName`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L29)

The scaled camera's name, the merge pass of the cloud motion shader, and the most bodies it is given.

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.MergePass`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.MaxBodies`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.UnityMotionId`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L34)

The merge pass's inputs: Unity's motion vectors and depth, the texel size, the bodies and the scaled camera.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.SceneDepthId`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.TexelId`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.SpheresId`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.MotionsId`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.BodyCountId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.ViewProjectionId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.PreviousViewProjectionId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.InverseViewProjectionId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.CameraPositionId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.ScaledSpaceMotion.NotLogged`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L46)

The last state written to the log, so that each change is logged once.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.loggedState`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.AngularSize`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L55)

Its outer radius over its distance, to keep the largest on screen. Then its centre and radius in
scaled space; its atmosphere's radius, 0 with the camera inside it; and the change of its transform
that moves a point back to where it stood the frame before.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.Sphere`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.Outer`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Body.Motion`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.previousLocalToWorld`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L63)

Every body's transform of the frame before; the bodies in view; the arrays the shader is given (the spheres,
then the outer radii, and the motions); and the order of the bodies, largest on screen first.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.bodies`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.spheres`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.motions`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.Larger`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.camera`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L71)

The scaled camera; the copy of Unity's motion vectors and the merged result; the merge material; the
scaled camera's view and projection of the frame before; and the frame Sample last ran in.

### field `ReDefinition.Upscaler.ScaledSpaceMotion.scene`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.merged`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.material`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.previousViewProjection`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.havePrevious`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.ScaledSpaceMotion.updatedFrame`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L77)

(with the comment of the run above)

### property `ReDefinition.Upscaler.ScaledSpaceMotion.Active`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L80)

Whether this frame's capture takes the distant planets' motion.

### property `ReDefinition.Upscaler.ScaledSpaceMotion.State`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L83)

Why not, for the diagnostics; null while it does.

### property `ReDefinition.Upscaler.ScaledSpaceMotion.Merged`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L86)

The merged motion vectors, for the clouds to be blended over.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Attach(List<CameraRedirect>,Vector2Int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L93)

Once the cameras are redirected: the scaled camera among them, whose
drawing is in the rig's image.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Merge(CommandBuffer,RenderTexture,Vector2Int)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L119)

In the scene camera's capture: its motion vectors into a copy, and the
distant planets' over them where it drew nothing. A pass of
the cloud motion shader follows the scaled camera's ray through every
pixel Camera 00 left empty to the nearest body it meets, on the surface or,
passing it, in the atmosphere around it. It moves that point back by the body's
change of transform since the frame before, and writes the difference of the
two projections in Unity's encoding.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Sample`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L133)

As the scene camera culls, once a frame: the bodies in view and the
scaled camera, as this frame draws them. Globals, read by the capture at
the scene camera's BeforeImageEffects. KSP places and turns every scaled body in LateUpdate
(ScaledMovement: position from ScaledSpace.LocalToScaledSpace, rotation from the body's), and
hides a faded one by disabling its renderer (ScaledSpaceFader, decompiled).

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Detach`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L202)

Drops the scaled camera, the bodies' last transforms and the textures; the merge stays off until Attach.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Dispose`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L214)

Detach, and the material destroyed with it, when the rig goes.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.Prepare(Vector2Int)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L222)

The material and the two textures at the render size; why not, or null when all are there.

### method `ReDefinition.Upscaler.ScaledSpaceMotion.LogState`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L241)

Each change once, not every frame.

## struct `ReDefinition.Upscaler.ScaledSpaceMotion.Body`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/ScaledSpaceMotion.cs#L50)

A body in view of the scaled camera, as Sample takes it this frame.

