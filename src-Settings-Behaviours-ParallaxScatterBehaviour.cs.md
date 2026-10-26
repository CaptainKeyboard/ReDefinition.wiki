# src/Settings/Behaviours/ParallaxScatterBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs)

## class `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L19)

Scatter density and distance are baked into every scatter while its configs
load (PerformNormalisationConversions): range times the distance, population
times the density, the originals kept. Its window's change undoes that and
does it again with the new values (UpdateScatterSettings, through
ReverseNormalisationConversions and PerformNormalisationConversions, both
public), then rebuilds the planet while paused.
This class makes the same two calls, but as the next scene is asked for.
A scatter system already running keeps its buffers sized for the density and range it was built with
(ScatterRenderer.Initialize), and rebaking under it would truncate what it
draws until the next body load.
Without those calls the two settings are not offered.

### field `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.scatterBodies`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L23)

Parallax's members as Resolve finds them: the bodies' scatters, and the two conversions; whether they were
looked for, and whether all are there.

### field `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.fastScatters`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.reverse`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.perform`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.resolved`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.canRenormalise`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L28)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L31)

Through the path where the scatters can be rebaked; left out, said so, where they cannot.

### method `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L46)

After a write, the scatters rebaked as the next scene is asked for.

### method `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.Resolve`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L57)

Parallax's members looked for, once.

### method `ReDefinition.Settings.Behaviours.ParallaxScatterBehaviour.Renormalise`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxScatterBehaviour.cs#L79)

Undo and redo the baking with the multipliers now set -- idempotent:
Perform keeps the originals it scales, Reverse returns to them.

