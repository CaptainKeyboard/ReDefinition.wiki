# src/Bridges/StreamlineCamera.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs)

### class `ReDefinition.Bridges.StreamlineCamera`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs#L22)

The camera matrices DLSS frame generation takes from the frame packet
(FrameGeneration.h, FramePacket), in the form Streamline's common constants
want them: "All matrices are row major ... and must NOT contain temporal AA
jitter offset" (sl\_consts.h, Constants).

Unity's matrices are for column vectors, clip = M \* v; Streamline's for row
vectors, clip = v \* M', laid out row by row (sl\_matrix\_helpers.h multiplies
them that way). The same transform is therefore the transpose, and a
product keeps its meaning with its factors in reverse order.

Unity's view space looks down -z (worldToCameraMatrix, OpenGL's
convention); Streamline's looks down +z, as its helpers build a view from the
camera's right, up and forward vectors. The flip goes into viewToClip, so
clip space itself is unchanged: the one Unity drew with.

Only matrix arithmetic Unity implements in managed code is used here, so the
tests run without the game (StreamlineCameraTests).

### field `ReDefinition.Bridges.StreamlineCamera.Augmented`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs#L26)

Invert's [matrix | identity], kept so that every frame's inversion allocates nothing; the main
thread's only.

### method `ReDefinition.Bridges.StreamlineCamera.Fill(Matrix4x4,Matrix4x4,Matrix4x4,float[],float[],float[],float[])`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs#L38)

gpuProjection: GL.GetGPUProjectionMatrix(camera.nonJitteredProjectionMatrix,
false) -- Direct3D's clip space with Unity's reversed depth, top of the
screen up, as the depth and motion vectors reach DLSS-G flipped to the
screen's orientation (fgFlipInputs). viewProjection and
previousViewProjection: that projection times worldToCameraMatrix, this
frame and the one before; the same twice where there is no frame before.

clipToPrevClip = previousViewProjection \* inverse(viewProjection) for
column vectors: from this frame's clip space through the world into the
last frame's -- the way Unity's own camera motion vectors reproject.

### method `ReDefinition.Bridges.StreamlineCamera.WriteRowMajor(Matrix4x4,float[])`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs#L52)

The transpose, row by row: element [row, column] of the row-vector matrix
is element [column, row] of Unity's.

### method `ReDefinition.Bridges.StreamlineCamera.FlipZ`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs#L60)

Unity's view space into one that looks down +z: z negated.

### method `ReDefinition.Bridges.StreamlineCamera.Invert(Matrix4x4)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/StreamlineCamera.cs#L71)

Gauss-Jordan elimination with partial pivoting, in double:
Matrix4x4.inverse is native code, and a projection whose far plane lies
thousands of times further than its near one loses digits in float. The
zero matrix for a singular one.

