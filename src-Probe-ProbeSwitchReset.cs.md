# src/Probe/ProbeSwitchReset.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ProbeSwitchReset.cs)

### class `ReDefinition.Probe.ProbeSwitchReset`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ProbeSwitchReset.cs#L8)

The light probe's switches (RtCamera.ResetProbeSwitches, MoonGlow.HeldOff, the clouds'
moonlight, the water debug view) off at every scene's start.

### method `ReDefinition.Probe.ProbeSwitchReset.Awake`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ProbeSwitchReset.cs#L12)

Turns them all off, and the clouds' probe overrides back to unset, as each scene's addons wake.

