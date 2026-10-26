# src/Bridges/FrameGenerationChoice.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs)

### class `ReDefinition.Bridges.FrameGenerationChoice`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L9)

The frame generation row's choices -- Off, 2x to 6x, Dynamic -- and which of them the
technique that runs allows (what the proxy reports through FrameGenerationBridge.Limits).
Free of Unity, for the tests (FrameGenerationChoiceTests).

### constant `ReDefinition.Bridges.FrameGenerationChoice.Off`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L13)

The row's ends: frame generation switched off, and DLSS-G's dynamic mode, where Streamline chooses the
frames shown.

### constant `ReDefinition.Bridges.FrameGenerationChoice.Dynamic`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationChoice.Steps`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L18)

The multipliers: frames shown per rendered frame, one generated frame more than the
step before.

### field `ReDefinition.Bridges.FrameGenerationChoice.All`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L21)

The row's values in the order it shows them.

### field `ReDefinition.Bridges.FrameGenerationChoice.Shown`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L24)

The multiplier row's buttons: Dynamic first, then the steps.

### constant `ReDefinition.Bridges.FrameGenerationChoice.Default`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L29)

The multiplier a fresh settings file holds: Dynamic, which DLSS-G does where it supports
multi frame generation; everywhere else it runs as 2x (Effective), the one step every
technique does.

### constant `ReDefinition.Bridges.FrameGenerationChoice.DynamicFallback`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L32)

What Dynamic runs as where the technique does not do it.

### method `ReDefinition.Bridges.FrameGenerationChoice.Valid(string)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L36)

A value the setting can hold while frame generation is on (the multiplier's own
field: Off is the switch's).

### method `ReDefinition.Bridges.FrameGenerationChoice.IsDynamic(string)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L42)

Whether the value asks for DLSS-G's dynamic mode.

### method `ReDefinition.Bridges.FrameGenerationChoice.Multiplier(string)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L48)

The frames shown per rendered frame; 0 for Dynamic or a value that is none.

### method `ReDefinition.Bridges.FrameGenerationChoice.StepIndex(string)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L55)

The value's position among Steps; -1 for Dynamic, Off or anything else.

### struct `ReDefinition.Bridges.FrameGenerationChoice.Limits`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L63)

What the proxy says the technique allows now. Technique as KspFgTechnique: 0 none,
1 FSR, 2 DLSS, 3 XeSS. Most: the most frames shown per rendered frame, 0 while it does not
say. Dynamic: -1 not known yet, 0 not supported, 1 supported.

### field `ReDefinition.Bridges.FrameGenerationChoice.Limits.Technique`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L66)

The technique that runs, the most frames it shows per rendered frame, and its dynamic support.

### field `ReDefinition.Bridges.FrameGenerationChoice.Limits.Most`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationChoice.Limits.Dynamic`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L68)

(with the comment of the run above)

### property `ReDefinition.Bridges.FrameGenerationChoice.Limits.Known`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L71)

Everything is offered while the technique has said nothing.

### method `ReDefinition.Bridges.FrameGenerationChoice.Offered(string,Limits)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L78)

Whether the choice can run as it is.

### method `ReDefinition.Bridges.FrameGenerationChoice.Effective(string,Limits)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L88)

The choice as it runs: a multiplier above the most is that most, Dynamic where it is not
supported 2x; the choice itself where it is offered.

### method `ReDefinition.Bridges.FrameGenerationChoice.StepReason(string,Limits)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L97)

Why the step is not offered by the technique that runs, in a few words; null where it is.

### method `ReDefinition.Bridges.FrameGenerationChoice.Note(Limits,bool,string)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L111)

Why each step that is not offered is not, in a few lines, or null where all are.
amperePackage: the RTX 30/20 package is installed, whose MaxGeneratedFrames sets the most.

### method `ReDefinition.Bridges.FrameGenerationChoice.Range(List<string>)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationChoice.cs#L147)

"5x and 6x", "3x to 6x".

