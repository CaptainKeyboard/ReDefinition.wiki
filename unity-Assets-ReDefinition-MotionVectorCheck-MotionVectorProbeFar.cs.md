# unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeFar.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeFar.cs)

## class `ReDefinition.MotionVectorCheck.MotionVectorProbe`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeFar.cs#L16)

Ground far away, seen from far away (SceneMotion in the plugin). KSP's flight camera
zoomed out over the Mun stands some 150 km from the origin, with its near plane of
0.21 m and far plane of 750 km, and looks at ground 100 to 150 km away. The setup is a
camera of its own, on a layer of its own, at that place, a sphere of 50 km radius ahead,
and a move of 10 m sideways and 6 m up. Over the sphere it measures how much Unity's
motion vectors differ from one pixel to the next. It measures how much pass 2's with the
scene camera's move differ, and how far pass 2's lie from the same motion worked out here
for each pixel. It also measures both means. One line, "far", goes to the result file.

### constant `ReDefinition.MotionVectorCheck.MotionVectorProbe.FarLayer`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeFar.cs#L19)

The layer only the far camera and its ground are on, so neither camera sees the other's scene.

### method `ReDefinition.MotionVectorCheck.MotionVectorProbe.FarCase`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/MotionVectorCheck/MotionVectorProbeFar.cs#L22)

The far case: sets up the far camera and ground, makes the move and writes the "far" line.

