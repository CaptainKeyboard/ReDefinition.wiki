# unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs)

### class `ReDefinition.MotionVectorCheck.MotionVectorProbe`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs#L16)

Unity's motion vectors repaired where Unity has not written them
(UnityMotionRepair in the plugin): the same two buffers on the check camera, the
buffer cleared at the end of every frame and pass 3 at BeforeImageEffectsOpaque.
The camera and object cases then show that Unity writes every pixel anew and the
repair keeps its values. Here a buffer before the repair, at the same event,
clears what Unity wrote, as if it had written nothing; the camera moves, and
pass 3 must give the move worked out for each pixel of a sphere ahead. One line,
"repair", to the result file.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.repairCopy`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs#L19)

Unity's motion vectors as the repair reads them, copied before pass 3 writes over them.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.markedCopy`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs#L21)

What the buffer holds right after the mark, at the end of the frame.

### field `ReDefinition.MotionVectorCheck.MotionVectorProbe.repairBuffer`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs#L22)

(with the comment of the run above)

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.AttachRepair`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs#L25)

Adds the repair to the check camera, and the mark that clears the motion vectors at the end of each frame.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.RepairCase`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeRepair.cs#L47)

The repair case: clears Unity's motion vectors before the repair, moves the camera and writes the "repair" line.

