# unity/Assets/ReDefinition/Include/ReDefinition.cginc

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc)

### variable `_ReDefinition_Frame`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L21)

x upscaler active, y frame generation active, z history reset this frame, w interface
version -- 0 without ReDefinition.

### variable `_ReDefinition_RenderSize`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L23)

width, height, 1/width, 1/height.

### variable `_ReDefinition_DisplaySize`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L24)

(with the comment of the run above)

### variable `_ReDefinition_Jitter`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L26)

xy the jitter in pixels at render size, zw in normalized device coordinates.

### variable `_ReDefinition_OriginShift`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L28)

xyz the floating origin's shift since the frame before, w 1 if it shifted.

### function `ReDefinitionInstalled`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L31)

Whether ReDefinition runs and sets the globals: its interface version is not zero.

### function `ReDefinitionUpscalerActive`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L38)

Whether ReDefinition's upscaler reconstructs this frame: the 3D cameras render at
ReDefinitionRenderSize, jittered.

### function `ReDefinitionFrameGenerationActive`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L44)

Whether ReDefinition's frame generation adds frames between the rendered ones.

### function `ReDefinitionHistoryReset`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L50)

Whether temporal history is to be dropped this frame: a camera cut.

### function `ReDefinitionRenderSize`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L57)

width, height, 1/width, 1/height of what the 3D cameras render into. Without
ReDefinition, the current target's (\_ScreenParams).

### function `ReDefinitionDisplaySize`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L65)

The same for the image shown.

### function `ReDefinitionJitterPixels`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L74)

The jitter the 3D cameras render with, in pixels at render size and in normalized device
coordinates, as ReDefinition adds it to the camera's projection. Zero without it.

### function `ReDefinitionJitterNdc`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L80)

The same jitter in normalized device coordinates, as added to the projection's x and y offsets.

### function `ReDefinitionRemoveJitter(float4 clipPosition)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L89)

A clip-space position from the matrices a camera renders with (UNITY\_MATRIX\_P,
UnityObjectToClipPos) without the jitter. ReDefinition adds the jitter to the projection
before Unity makes it the GPU's; Unity flips y where it renders into a texture on
Direct3D, which \_ProjectionParams.x says (-1 if projection is flipped).

### function `ReDefinitionOriginShift`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L98)

The floating origin's shift since the frame before: KSP moved the active vessel, the
camera and nearby objects by minus this. Zero when it did not shift.

### function `ReDefinitionOriginShifted`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L104)

Whether the floating origin shifted since the frame before.

### function `ReDefinitionMotionVector(float4 clipCurrent ,float4 clipPrevious)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc#L118)

A motion vector in the encoding Hidden/Internal-MotionVectors writes for a camera that
renders into a render texture, as every camera ReDefinition redirects does, and every
upscaler and frame generation read. It is the current minus the previous viewport position,
0 to 1, y up. Unity projects there with the render texture's flipped projection and flips
y back where UNITY\_UV\_STARTS\_AT\_TOP, so the two cancel (measured in a Unity 2019.4.18f1
player on Direct3D 11). Both positions are in clip space without jitter, with y up:
a world position through
GL.GetGPUProjectionMatrix(camera.nonJitteredProjectionMatrix, false) \* worldToCameraMatrix,
this frame's and the previous frame's.

