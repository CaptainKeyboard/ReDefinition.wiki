# tests/ReDefinition.Tests/StreamlineCameraTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs)

## class `ReDefinition.Tests.StreamlineCameraTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L11)

The camera matrices DLSS frame generation gets (StreamlineCamera). The tests cover Unity's
column-vector matrices as Streamline's row-major row-vector ones, a view
space looking down +z, and the reprojection from this frame's clip space
into the last one's.

### constant `ReDefinition.Tests.StreamlineCameraTests.Near`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L15)

The projection's near and far plane in metres.

### constant `ReDefinition.Tests.StreamlineCameraTests.Far`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L16)

(with the comment of the run above)

### method `ReDefinition.Tests.StreamlineCameraTests.GpuProjection(float,float)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L21)

What GL.GetGPUProjectionMatrix gives on Direct3D for a perspective
camera, which is native code: view space down -z, clip depth reversed,
1 at the near plane and 0 at the far one.

### method `ReDefinition.Tests.StreamlineCameraTests.View(Vector3)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L35)

A camera at a position looking along world +z, as worldToCameraMatrix
has it: the world moved to the camera, then z turned round.

### method `ReDefinition.Tests.StreamlineCameraTests.RowTimes(Vector4,float[])`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L45)

A row vector times a row-major matrix, as Streamline multiplies.

### method `ReDefinition.Tests.StreamlineCameraTests.ColumnTimes(Matrix4x4,Vector4)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L55)

A Unity matrix times a column vector, as Unity multiplies.

### method `ReDefinition.Tests.StreamlineCameraTests.AssertClose(Vector3,Vector3,float,string)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L65)

Asserts the two points lie within the tolerance of each other, naming both where they do not.

### method `ReDefinition.Tests.StreamlineCameraTests.Divide(Vector4)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L72)

Clip coordinates after the divide by w.

### method `ReDefinition.Tests.StreamlineCameraTests.TheInverseUndoesTheMatrix`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L78)

Invert gives the inverse of a view projection matrix: their product is the identity.

### method `ReDefinition.Tests.StreamlineCameraTests.RowMajorIsTheSameTransformForRowVectors`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L89)

A matrix written row-major transforms a row vector as Unity's matrix does the column vector.

### method `ReDefinition.Tests.StreamlineCameraTests.ViewSpaceLooksDownPlusZWithDepthReversed`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L106)

The view to clip matrix Streamline gets looks down +z with depth reversed, 1 at the near plane, keeps
up as up, and clipToView undoes it.

### method `ReDefinition.Tests.StreamlineCameraTests.ClipToPrevClipReprojectsIntoTheLastFrame`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L134)

clipToPrevClip takes a point's clip position this frame to the last frame's, and prevClipToClip back.

### method `ReDefinition.Tests.StreamlineCameraTests.AStillCameraHasNoReprojection`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs#L154)

A camera that stands still gives identity reprojections both ways.

