# src/Engineer/Planner/BurnCheck.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs)

## class `ReDefinition.Engineer.BurnStage`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L8)

A stage's part of a step as the burns take it: its delta-v, the mass it pushes
as it starts and ends that part, in tonnes, and its thrust in vacuum, in kN.

### field `ReDefinition.Engineer.BurnStage.Stage`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L11)

The stage's number; its delta-v for this part, in m/s; its masses as it starts and ends it; its thrust in vacuum.

### field `ReDefinition.Engineer.BurnStage.DeltaV`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L12)

(with the comment of the run above)

### field `ReDefinition.Engineer.BurnStage.Mass`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Engineer.BurnStage.EndMass`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Engineer.BurnStage.Thrust`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L15)

(with the comment of the run above)

### property `ReDefinition.Engineer.BurnStage.Seconds`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L18)

The time the stage burns for its part.

## class `ReDefinition.Engineer.Burn`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L26)

One burn of a step in a circular orbit: how long it takes, against how long the
orbit takes.

### field `ReDefinition.Engineer.Burn.Line`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L29)

The burn of the leg; how long it takes, and how long one round of its orbit takes, in seconds.

### field `ReDefinition.Engineer.Burn.Seconds`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Engineer.Burn.Period`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Engineer.Burn.Short`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L34)

The stages had less than the burn, or a stage burning for it has no thrust:
Seconds is the part they cover.

### property `ReDefinition.Engineer.Burn.Share`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L37)

The share of the orbit the vessel goes round while it burns.

### property `ReDefinition.Engineer.Burn.Loss`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L46)

The share of the burn's delta-v that goes astray, 1 - sin(a/2) / (a/2) for the arc a.
A burn in one direction across the arc of the orbit it spans, centred on the point it
is meant for, pushes where it should only by the average of the cosine over that arc.
That average is sin(a/2) / (a/2).

## class `ReDefinition.Engineer.BurnCheck`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L62)

How long a step's burns in orbit take with the stages that fly them
(src/Engineer/README.md). The stages burn in their order, each at its
thrust in vacuum and its exhaust speed. A stage gives the delta-v over the log of
its start and end mass. The burns take the step's delta-v in their order, the
margin left over. Free of Unity, tested.

### constant `ReDefinition.Engineer.BurnCheck.WarnLoss`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L66)

Above this share of a burn's delta-v lost it warns, above the second it is
too long: about 11 % and 17 % of the orbit.

### constant `ReDefinition.Engineer.BurnCheck.MaxLoss`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L67)

(with the comment of the run above)

### method `ReDefinition.Engineer.BurnCheck.Burns(IList<PlannerBody>,Leg,IList<BurnStage>)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L71)

The leg's burns in a circular orbit, each with how long the stages take for it, burning on from where the burn
before left them; burns not in such an orbit only use up the stages' delta-v.

### method `ReDefinition.Engineer.BurnCheck.Seconds(BurnStage,double,double)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L116)

The time `deltaV` takes from `mass` on: the propellant it burns at the
stage's flow, thrust over exhaust speed.

### method `ReDefinition.Engineer.BurnCheck.MassAfter(BurnStage,double,double)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L125)

The mass after the stage has burnt `deltaV` from `mass` on (Tsiolkovsky).

### method `ReDefinition.Engineer.BurnCheck.Exhaust(BurnStage)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/BurnCheck.cs#L132)

The stage's exhaust speed, in m/s; 0 where it gives no delta-v.

