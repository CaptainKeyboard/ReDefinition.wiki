# src/Upscaler/MotionVectors/SceneMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SceneMotion.cs)

## class `ReDefinition.Upscaler.SceneMotion`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SceneMotion.cs#L24)

The scene camera's move from the frame before to this one, against the
main body, as a matrix from this frame's clip space into the frame
before's. It serves the motion of far points fixed to the body (pass 2 of the
cloud motion shader, ScaledSpaceMotion).

Unity works out a camera's motion vectors from world positions in single
precision. The camera may stand a hundred kilometres or more from the
origin (KSP's flight camera zoomed out to its farthest, over the Mun)
and look at ground as far away. Then the result is noise of several pixels
from one pixel to the next, and the upscaler reprojects every pixel of that
ground somewhere else each frame: it shimmers. Here only the camera's pose
against the body enters, the small difference between two frames, in
double precision. The distance from the origin enters only through the
single-precision transform positions, about a centimetre at 150 km.
Against the body rather than the world, since KSP moves
the world under a fast vessel (Krakensbane) and turns it with the body near
the ground; ground is fixed to the body either way. Free of Unity's native
code, tested.

### method `ReDefinition.Upscaler.SceneMotion.ClipToPreviousClip(Matrix4x4,Matrix4x4,Vector3d,Quaternion,Vector3d,Quaternion)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SceneMotion.cs#L29)

`projection` and `previousProjection`: GL.GetGPUProjectionMatrix(...,
false) without jitter. `position` and `rotation`: the camera's against the
body, this frame and the one before.

### method `ReDefinition.Upscaler.SceneMotion.Conjugate(Quaternion)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SceneMotion.cs#L47)

The inverse of a turn: Quaternion.Inverse is native code.

### method `ReDefinition.Upscaler.SceneMotion.Rotate(Quaternion,Vector3d)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SceneMotion.cs#L53)

A vector turned by a quaternion, in double.

### method `ReDefinition.Upscaler.SceneMotion.Placement(Quaternion,Vector3)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/SceneMotion.cs#L63)

Turn by `q`, then move by `t`.

