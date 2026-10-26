# src/Raytracing/Ksp/SeaFrameAnchor.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaFrameAnchor.cs)

### class `ReDefinition.Raytracing.SeaFrameAnchor`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaFrameAnchor.cs#L11)

The sea's frame for the waves (RtCamera.Sea; RtCommon.hlsli, MakeSeaFrame): a point on
the main body's sea level, by latitude and longitude, so that it turns with the body,
and its east and north, world space. The waves are laid out in metres from it, so
they stay on the water as the camera moves. A float keeps those metres to millimetres
only near the point: it is set anew under the camera once the camera is RebaseMetres
away, or on another body, and the waves' pattern starts afresh there.

### constant `ReDefinition.Raytracing.SeaFrameAnchor.RebaseMetres`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaFrameAnchor.cs#L14)

How far the camera may go from the point before it is set anew; the body and the place of the point.

### field `ReDefinition.Raytracing.SeaFrameAnchor.body`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaFrameAnchor.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaFrameAnchor.latitude, longitude`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaFrameAnchor.cs#L16)

(with the comment of the run above)

### method `ReDefinition.Raytracing.SeaFrameAnchor.Frame(CelestialBody,Vector3d,Vector3,Vector3,Vector3)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaFrameAnchor.cs#L20)

The frame for a camera at `eye` over `main`, the point relative to the eye; false where the body has no sea.
The point is set anew where it lies farther from the eye than RebaseMetres plus the eye's altitude.

