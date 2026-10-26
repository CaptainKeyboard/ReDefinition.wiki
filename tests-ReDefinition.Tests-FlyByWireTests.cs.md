# tests/ReDefinition.Tests/FlyByWireTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs)

### class `ReDefinition.Tests.FlyByWireTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs#L9)

The dashboard's turn to a target attitude (FlyByWire.Inputs), flown on a rigid body whose input
on each axis changes its turning speed about that axis by the vessel's alpha.

### constant `ReDefinition.Tests.FlyByWireTests.Dt, Degree`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs#L13)

The simulated time step, a physics frame's 0.02 s, and one degree in radians.

### method `ReDefinition.Tests.FlyByWireTests.TheNoseGoesStraightWhileTheVesselRolls`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs#L17)

The target 60 degrees away with its top rolled 90 degrees further: the nose goes the
shortest way there while the vessel rolls, not off to the side.

### method `ReDefinition.Tests.FlyByWireTests.StraightBehindItTurnsRound`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs#L36)

The target straight behind: the vessel takes a way round and keeps it.

### method `ReDefinition.Tests.FlyByWireTests.Fly(Vector3d,Vector3d,Vector3d,Vector3d,Vector3d,Vector3d,double,Action)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs#L48)

Flies the body for `seconds`: each step takes FlyByWire.Inputs for its axes, adds input times alpha to
the turning speed, turns nose, right and top by it, and then calls `watch`.

### method `ReDefinition.Tests.FlyByWireTests.Turned(Vector3d,Vector3d,double)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FlyByWireTests.cs#L71)

`v` turned by `angle` about `axis` (a unit vector), a point of it moving at axis x v.

