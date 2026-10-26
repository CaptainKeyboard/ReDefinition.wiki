# src/Dashboard/EditorTelemetry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs)

## class `ReDefinition.Dashboard.EditorTelemetry`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L16)

What the dashboard's VAB and SPH page shows and does. It shows the Engineer, the vessel as
built. It shows its parts, mass, cost and size against what the buildings allow in a career.
It shows its stages and their delta-v, TWR, Isp, thrust and burn time in the situation KSP's
delta-v app has, and its resources and crew. These are read from KSP's own delta-v simulation as the staging stack shows
them. It also shows the planner (PlannerView.Dashboard.cs), its plan, its lists and its
changes. It reads in the editors only.

### constant `ReDefinition.Dashboard.EditorTelemetry.ShipEvery`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L19)

The vessel read again at most this often: KSP's simulation runs by itself as it changes.

### field `ReDefinition.Dashboard.EditorTelemetry.shipRead`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Dashboard.EditorTelemetry.ship`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Dashboard.EditorTelemetry.choicesAsked`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L25)

The list a button folds out, as the dashboard last asked for it, with a number that
changes with every request, so that the same list asked again goes out again.

### field `ReDefinition.Dashboard.EditorTelemetry.choices`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L26)

(with the comment of the run above)

### property `ReDefinition.Dashboard.EditorTelemetry.InEditor`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L29)

Whether the VAB or the SPH is open and its editor has started.

### method `ReDefinition.Dashboard.EditorTelemetry.Ship`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L35)

e.ship: the vessel as built (ReadShip), written as JSON at most every ShipEvery; null outside the editors.

### field `ReDefinition.Dashboard.EditorTelemetry.planShot`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L48)

Written as JSON once for each snapshot the planner makes, not at every update.

### field `ReDefinition.Dashboard.EditorTelemetry.plan`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Dashboard.EditorTelemetry.Plan`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L52)

e.plan: the planner's latest snapshot; null where the editor has no planner.

### method `ReDefinition.Dashboard.EditorTelemetry.Choices`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L66)

e.choiceList: the list last asked for with e.choices (AskChoices), in the editors only.

### method `ReDefinition.Dashboard.EditorTelemetry.Planner`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L72)

The Engineer's planner in the open editor, null where there is none.

### method `ReDefinition.Dashboard.EditorTelemetry.Change(string[])`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L79)

e.plan[change, numbers...]: a change of the plan (PlannerView.Change).

### method `ReDefinition.Dashboard.EditorTelemetry.AskChoices(string[])`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L89)

e.choices[list, a, b]: the list a planner button folds out, answered in e.choiceList.

### method `ReDefinition.Dashboard.EditorTelemetry.Pick(string[])`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L109)

e.pick[list, a, b, index, label]: that choice of the list, where it still reads the
label (URI-encoded, as a label may hold commas and brackets).

### method `ReDefinition.Dashboard.EditorTelemetry.Int(string[],int)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L119)

The argument at that place as a whole number, -1 where it is missing or no number.

### method `ReDefinition.Dashboard.EditorTelemetry.ReadShip`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L129)

The vessel in the editor: facility and name, parts, mass and cost (dry and fuel), size, the
buildings' limits, the delta-v app's situation, the stages, resources, seats and the crew aboard.

### method `ReDefinition.Dashboard.EditorTelemetry.Limits(bool)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L186)

What the buildings allow at their levels, as KSP checks it at launch. Parts depend on the
VAB's or the SPH's level, mass and size on the launch pad's or the runway's. It is null
outside a career, where buildings have no levels.

### method `ReDefinition.Dashboard.EditorTelemetry.Stages(ShipConstruct,DeltaVSituationOptions)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L204)

KSP's stages, the one that fires first first, with the figures of the situation chosen;
the TWR also as the stage burns out (its thrust against its end mass).

### method `ReDefinition.Dashboard.EditorTelemetry.Resources(ShipConstruct)`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L228)

The resources in it, each summed over the parts, as KSP names them.

### method `ReDefinition.Dashboard.EditorTelemetry.LogLine(string)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/EditorTelemetry.cs#L261)

A line in KSP.log under the dashboard's tag.

