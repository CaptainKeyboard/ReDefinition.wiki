# tests/ReDefinition.Tests/StepInterpolatorTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs)

## class `ReDefinition.Tests.StepInterpolatorTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L10)

RenderInterpolation's arithmetic against Unity's loop as KSP runs it: physics steps
of 0.02 s, frames of 1/59 s, a body in steady motion.

### constant `ReDefinition.Tests.StepInterpolatorTests.FixedDelta`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L15)

Unity's loop as KSP runs it: the physics step and a frame at 59 fps, in seconds, and the body's
steady velocity in metres per second.

### constant `ReDefinition.Tests.StepInterpolatorTests.FrameDelta`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Tests.StepInterpolatorTests.Velocity`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L17)

(with the comment of the run above)

### method `ReDefinition.Tests.StepInterpolatorTests.EveryFrameMovesOnWherePhysicsStandsStill`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L21)

With the interpolator's offset a body in steady motion moves by the same distance every frame, where
the raw physics positions stand still in about one frame in six.

### method `ReDefinition.Tests.StepInterpolatorTests.ARebaseKeepsTheOffsets`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L60)

A rebase by the shift the positions are given in keeps the offset an interpolator would give without
it: a floating origin shift must not make the vessel jump.

### method `ReDefinition.Tests.StepInterpolatorTests.ADroppedStageGoesOnFromTheVesselsSteps`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L78)

A stage dropped between two frames goes on from the vessel's steps. There it is drawn
where the vessel is, while a fresh history would draw it ahead by the part of a step
not yet drawn, half the step's 2 m here.

### method `ReDefinition.Tests.StepInterpolatorTests.TwoStepsInOneFrameAreSpreadOverTheFrame`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StepInterpolatorTests.cs#L98)

Two steps run in one frame: the offset draws the body where the second step began, the first step's
2 m back, and the interpolator counts both.

