# src/Probe/KscGrassGap.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs)

## class `ReDefinition.Probe.KscGrassGap`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L18)

With -redefinitionKscGrassGap, in a flight at the space centre, the probe logs how far the space
centre's grass surfaces (its ground meshes' grass materials) stand above the terrain
under them (PQS.GetSurfaceHeight with the KSC's flattening). Parallax's grass grows
on that terrain. The probe takes random points on the grass triangles of every space centre renderer
in range, per facility. Whether Parallax's blades reach through the
grass surfaces depends on this gap alone.

### constant `ReDefinition.Probe.KscGrassGap.Argument`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L22)

The command-line switch, and the random points measured on each grass submesh.

### constant `ReDefinition.Probe.KscGrassGap.PointsPerMesh`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L23)

(with the comment of the run above)

### method `ReDefinition.Probe.KscGrassGap.Start`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L26)

With the switch, the measurement eight seconds into the flight.

### method `ReDefinition.Probe.KscGrassGap.Measure`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L41)

The gaps measured per facility's grass submesh, then KSP's flattening decals and Parallax's blade size, into the log.

### method `ReDefinition.Probe.KscGrassGap.Stats(List<float>)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L104)

Minimum, median and maximum of the values, and their count, for the log; sorts the list.

