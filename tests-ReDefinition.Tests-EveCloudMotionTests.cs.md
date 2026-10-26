# tests/ReDefinition.Tests/EveCloudMotionTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EveCloudMotionTests.cs)

### class `ReDefinition.Tests.EveCloudMotionTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EveCloudMotionTests.cs#L9)

The jitter handed to EVE's clouds (EveCloudMotion): what it does to EVE's
motion vectors, which CloudMotionVectors takes out again.

### method `ReDefinition.Tests.EveCloudMotionTests.Projection(float,float,float,float)`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EveCloudMotionTests.cs#L13)

An OpenGL-style perspective projection, as Camera.projectionMatrix has it.

### method `ReDefinition.Tests.EveCloudMotionTests.Ndc(Matrix4x4,Vector3)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EveCloudMotionTests.cs#L26)

A view-space point's normalized device coordinates under the projection (after the divide by w).

### method `ReDefinition.Tests.EveCloudMotionTests.AStillPointMovesByHalfTheChangeOfTheJitter`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/EveCloudMotionTests.cs#L36)

EVE's motion vectors are half the change in normalized device coordinates
(Scatterer-EVE/RaymarchCloud): with the jitter in both frames' projections
a point that stands still gets half the change of the jitter, the value
\_ReDefinitionCloudJitterDelta takes out.

