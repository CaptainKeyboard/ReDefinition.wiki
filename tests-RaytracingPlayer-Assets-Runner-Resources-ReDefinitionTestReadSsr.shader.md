# tests/RaytracingPlayer/Assets/Runner/Resources/ReDefinitionTestReadSsr.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/Resources/ReDefinitionTestReadSsr.shader)

### shader `Hidden/ReDefinitionTest/ReadSsr`

[line 3](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/Resources/ReDefinitionTestReadSsr.shader#L3)

What Scatterer's ocean reads where it is shaded, after the opaque image effects:
Deferred's ssrOutput, copied for the player's check of the ocean's reflections.

### pass `Pass 0`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/Resources/ReDefinitionTestReadSsr.shader#L9)

Copies ssrOutput over the whole target.

### variable `ssrOutput`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/Resources/ReDefinitionTestReadSsr.shader#L16)

Deferred's screen-space reflections, as the ocean samples them.

### function `frag(v2f_img i)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/Resources/ReDefinitionTestReadSsr.shader#L18)

Each pixel of ssrOutput as it stands, drawn into the copy.

