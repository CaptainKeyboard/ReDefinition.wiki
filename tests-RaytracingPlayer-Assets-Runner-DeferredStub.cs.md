# tests/RaytracingPlayer/Assets/Runner/DeferredStub.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/DeferredStub.cs)

### class `Deferred.Deferred`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/DeferredStub.cs#L7)

Deferred's main type, as ForeignAssumptions.DeferredReflections looks for it: the
player sets Deferred's shaders and globals itself (RtPlayerRunner.LoadDeferred),
and this assembly names the globals as Deferred's does. It stands for the mod,
which needs KSP to load.

