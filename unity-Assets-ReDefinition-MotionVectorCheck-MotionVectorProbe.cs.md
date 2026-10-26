# unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs)

## class `ReDefinition.MotionVectorCheck.MotionVectorProbe`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L17)

The player half of MotionVectorCheck (Editor/MotionVectorCheck.cs): a deferred camera
that renders into a render texture, as every camera ReDefinition redirects does, and a
sphere. After thirty still frames the camera moves, thirty frames later the sphere.
In the frame of each move Unity's motion vectors are copied at BeforeImageEffects, and
pass 2 of Hidden/ReDefinition/CloudMotion computes its own for the same motion, over a
depth at the far plane everywhere. One line per case goes to the result file: the
sphere's pixels, how many of them the pass covered, and the mean of both motion
vectors over them.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.cloudMotion`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L20)

The shaders the editor side gives the probe: the pass under test, the lit surface, the vessel audit.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.surface`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L21)

(with the comment of the run above)

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.motionAudit`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L22)

(with the comment of the run above)

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.forwardOnly`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L24)

Opaque, and drawn in the forward path only: it has no deferred pass.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.vesselShadow`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L25)

Hidden/ReDefinition/VesselShadow, for the shadow cases

### constant `ReDefinition.MotionVectorCheck.MotionVectorProbe.Width, Height`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L28)

The size of every render texture of the check, and the frames waited before each move.

### constant `ReDefinition.MotionVectorCheck.MotionVectorProbe.StillFrames`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L29)

(with the comment of the run above)

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.cam`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L33)

The check camera and sphere, the textures the cases render, capture and compare, the CloudMotion
material, and the result file's lines.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.sphere`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L34)

(with the comment of the run above)

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.color, unityMotion, sceneDepth, farDepth, noMotion, computed, auditTarget`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L35)

(with the comment of the run above)

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.pass`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L36)

(with the comment of the run above)

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.result`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L37)

(with the comment of the run above)

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.Start`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L40)

Sets up the scene, runs every case in turn, writes the result file and quits the player.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.ResultPath`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L101)

The result file: the -result argument, else next to the player's data folder.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.ViewProjection`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L110)

The check camera's view-projection as the GPU uses it, not flipped for a render texture.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.Measure(string,System.Action)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L117)

One case: makes the move, then at the end of its frame has pass 2 compute the sphere's motion vectors and
writes the sphere's pixels, those covered and both means; before it the line on unwritten pixels.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.DepthSources`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L182)

Which of the camera's depth sources hold an opaque object drawn in the forward
path after the deferred one: a cube with a forward-only shader in front of the
sphere. The rig captures ResolvedDepth; frame generation and the vessel checks
read it. One line: the depth each source holds at the cube's centre, where 0 is
the far plane.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.Audit`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L247)

Hidden/ReDefinition/MotionAudit, as VesselMotionVectors in the plugin draws it, over
the sphere moved in this frame. It draws once with the sphere's previous matrix, where
it must find Unity's motion vectors right, and once with the current matrix in
its place, where it must find them wrong. Then pass 1 writes them into empty
motion vectors, where pass 0 must find them right.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.SetAuditGlobals(CommandBuffer,Matrix4x4,Matrix4x4,RenderTexture)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L270)

The globals of Hidden/ReDefinition/MotionAudit for the sphere, as VesselMotionVectors sets them.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.AuditLine(string,Matrix4x4,Matrix4x4,RenderTexture)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L287)

Draws pass 0 of the audit over the sphere and writes the pixels it audited and found off, and the mean
difference, from its counters.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.ReadBack`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L311)

How MotionVectorAudit in the plugin addresses a pixel: a viewport position,
y up, read with AsyncGPUReadback at row y times the height. The sphere's
centre read so must be the sphere, and the row mirrored must not.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.Read(RenderTexture,TextureFormat)`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbe.cs#L331)

Reads a render texture back into a texture in the given format.

