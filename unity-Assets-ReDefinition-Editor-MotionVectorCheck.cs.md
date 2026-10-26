# unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs)

## class `ReDefinition.EditorTools.MotionVectorCheck`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L27)

Checks the motion vectors ReDefinition computes against Unity's own, in a Windows
player. In the editor the frames do not advance between renders, and Unity keeps the
previous frame's matrices. The check builds the player with MotionVectorProbe in a
scene made for it and runs it. For a moving camera and a moving object it compares
Unity's motion vectors over a sphere with those pass 2 of Hidden/ReDefinition/CloudMotion
computes for it (ScaledSpaceMotion in the plugin, through ReDefinitionMotionVector). It
fails when the pass misses more than a few of the sphere's pixels or its mean differs. A third
case reads the sphere's centre with AsyncGPUReadback at the row MotionVectorAudit in
the plugin reads, the viewport y times the height.

Unity.exe -batchmode -quit -projectPath &lt;unity&gt;
-executeMethod ReDefinition.EditorTools.MotionVectorCheck.RunFromCommandLine
-logFile build/motion-vector-check.log

### constant `ReDefinition.EditorTools.MotionVectorCheck.ScenePath`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L31)

The scene made for the player and deleted after the run, the shaders the probe is given, where the
player is built, and how long it may run.

### constant `ReDefinition.EditorTools.MotionVectorCheck.ShaderPath`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.MotionVectorCheck.AuditShaderPath`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.MotionVectorCheck.ShadowShaderPath`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.MotionVectorCheck.PlayerDirectory`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.MotionVectorCheck.TimeoutMilliseconds`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.MotionVectorCheck.MinimumCoverage`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L39)

The sphere is a mesh, the pass hits a true sphere: its rim differs by a pixel.

### constant `ReDefinition.EditorTools.MotionVectorCheck.RelativeTolerance`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.EditorTools.MotionVectorCheck.AbsoluteTolerance`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L41)

(with the comment of the run above)

### method `ReDefinition.EditorTools.MotionVectorCheck.RunFromCommandLine`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L44)

Entry point for batch mode: builds and runs the player, judges its result file, exits 1 on any problem.

### method `ReDefinition.EditorTools.MotionVectorCheck.BuildPlayer(List<string>)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L70)

Saves a scene holding only the probe with its shaders and builds the player from it; null when it fails.

### method `ReDefinition.EditorTools.MotionVectorCheck.RunPlayer(string,string,List<string>)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L110)

Runs the player windowed at 640 x 360 and waits for it to write its result file, killing it after the timeout.

### method `ReDefinition.EditorTools.MotionVectorCheck.Judge(string,List<string>)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L132)

Logs each line of the result and checks it against the limits for its case; also that every case is there.

### method `ReDefinition.EditorTools.MotionVectorCheck.JudgeFar(string[],List<string>)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L266)

SceneMotion: the ground 150 km away, seen from 150 km from the origin after a move of
10 m sideways and 6 m up, moves by its parallax. It moves the same over neighbouring pixels, and
on average as Unity's vectors in this player show it, `y` up. Unity's own spread is
logged for comparison.

### method `ReDefinition.EditorTools.MotionVectorCheck.JudgeShadow(string[],List<string>)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L295)

VesselShadowLayer: the block's shadow found and nothing else. The shadow is left in place
where the camera follows the block, and to the motion vectors where the block stands. The
shadowed ground is brought to its brightness in the same frame without the shadow, and the
lit ground is unchanged.

### method `ReDefinition.EditorTools.MotionVectorCheck.Float(string)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L328)

Parses a number of the result file, written in the invariant culture.

### method `ReDefinition.EditorTools.MotionVectorCheck.Show(Vector2)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Editor/MotionVectorCheck.cs#L334)

A motion vector with five decimals, for the problem messages.

