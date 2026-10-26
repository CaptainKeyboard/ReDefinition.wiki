# tests/RaytracingPlayer/Assets/Editor/BuildPlayer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Editor/BuildPlayer.cs)

## class `ReDefinition.RaytracingPlayer.BuildPlayer`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Editor/BuildPlayer.cs#L18)

Builds the raytracing test player (docs/development/flow-raytracing.md, "Testing
without the game"). It is a Windows player set up as KSP's is, Direct3D 11 with
native graphics jobs and gamma colour space, with one scene that holds the
runner. The script tools/build\_rt\_player.py copies ReDefinition's raytracing sources and
shaders in first and calls this in batch mode:

Unity.exe -batchmode -quit -projectPath tests/RaytracingPlayer
-executeMethod ReDefinition.RaytracingPlayer.BuildPlayer.Build -output &lt;exe&gt;

### method `ReDefinition.RaytracingPlayer.BuildPlayer.Build`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Editor/BuildPlayer.cs#L22)

Sets the player up, makes the materials and the runner's scene, builds to -output and exits Unity with 0
on success, 1 on failure.

### method `ReDefinition.RaytracingPlayer.BuildPlayer.Argument(string)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Editor/BuildPlayer.cs#L77)

The value after the named command-line argument, or null without one.

