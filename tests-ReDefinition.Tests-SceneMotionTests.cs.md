# tests/ReDefinition.Tests/SceneMotionTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs)

## class `ReDefinition.Tests.SceneMotionTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L10)

The scene camera's move as a clip-space matrix (SceneMotion), against the
geometry it has to reproduce. The geometry is KSP's flight camera with its near plane of
0.21 m and far plane of 750 km, looking at ground 150 km away.

### constant `ReDefinition.Tests.SceneMotionTests.Near, Far, Fov, Aspect`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L14)

KSP's flight camera: near and far plane in metres, vertical field of view in degrees, a 16:9 screen.

### method `ReDefinition.Tests.SceneMotionTests.Projection`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L19)

What GL.GetGPUProjectionMatrix(projection, false) gives on Direct3D 11:
reversed depth, 1 at the near plane and 0 at the far one, Unity's camera
space looking down -z.

### method `ReDefinition.Tests.SceneMotionTests.DepthAt(double)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L32)

The depth the projection writes for a point `distance` ahead.

### method `ReDefinition.Tests.SceneMotionTests.Motion(Matrix4x4,Vector2,float)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L39)

Unity's motion vector for a pixel at the screen's centre offset by
`ndc`: this frame's viewport position less the frame before's.

### method `ReDefinition.Tests.SceneMotionTests.Turn(float,float,float,float)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L47)

A turn by `degrees` about a unit axis; Quaternion.AngleAxis is native code.

### method `ReDefinition.Tests.SceneMotionTests.NoMoveGivesNoMotion`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L56)

Two frames with the same placement and the same projection give no motion anywhere on the screen.

### method `ReDefinition.Tests.SceneMotionTests.TenMetresSidewaysAt150KilometresMoveTheGroundByItsParallax`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L67)

A 10 m step sideways moves the ground 150 km ahead by its parallax, the angle 10 m make at that distance.

### method `ReDefinition.Tests.SceneMotionTests.TheSameMoveFarFromTheOriginGivesTheSameMotion`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L87)

The same step and turn give the same motion 150 km from the origin as at it, to a ten-millionth: the
matrix is built from the difference of the placements, not from two large positions.

### method `ReDefinition.Tests.SceneMotionTests.ATurnMovesTheFarPlaneByItsAngle`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SceneMotionTests.cs#L111)

A turn alone moves a point at the far plane across the screen by the tangent of its angle, whatever the
distance.

