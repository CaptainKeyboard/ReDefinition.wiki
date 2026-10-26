# unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute)

### variable `_Source`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L8)

the mesh's to the world; row 3 may hold a colour

### variable `_Counts`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L9)

the append buffers' counts, copied this frame (raw: D3D11's CopyStructureCount)

### variable `_CountIndex`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L10)

(with the comment of the run above)

### variable `_Capacity`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L11)

(with the comment of the run above)

### variable `_First`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L12)

(with the comment of the run above)

### variable `_Eye`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L13)

(with the comment of the run above)

### variable `_Out`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L14)

(with the comment of the run above)

### function `Gather(uint3 id SV_DispatchThreadID)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtScatter.compute#L18)

One transform per thread: its three rows into the output texture, the camera taken off the position; zeros
past the buffer's count.

