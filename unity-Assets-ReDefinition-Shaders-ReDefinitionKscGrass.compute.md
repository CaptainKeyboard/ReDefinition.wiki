# unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute)

### variable `_Source`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L11)

Parallax's output this frame (TransformData)

### variable `_Counts`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L12)

its count, copied this frame

### variable `_CountIndex`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L13)

(with the comment of the run above)

### variable `_Capacity`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L14)

(with the comment of the run above)

### variable `_Lifted`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L15)

(with the comment of the run above)

### variable `_Kept`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L16)

(with the comment of the run above)

### variable `_WorldToRoot`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L17)

the space centre's root, y up

### variable `_RootToWorld`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L18)

(with the comment of the run above)

### variable `_Lawns`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L19)

per metre: the lawn's height over \_Grid.w, room in metres (0: no lawn,

### variable `_Grid`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L22)

and no ground of the space centre; -1: its ground, no lawn; -2: lawn
without room for a clump, or under a collider)

### variable `_Size`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L23)

(with the comment of the run above)

### variable `_Reach`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L24)

the model's horizontal reach that must stand on lawn, unscaled

### variable `kTerrainShows`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L26)

How far under the lawn the terrain may lie and still show through it, its blades over the lawn.

### function `Lift(uint3 id SV_DispatchThreadID)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGrass.compute#L30)

One clump per thread: kept as Parallax made it, raised onto the lawn, or dropped where the space centre's
ground covers it without room for it.

