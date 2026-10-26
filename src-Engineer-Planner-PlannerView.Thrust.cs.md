# src/Engineer/Planner/PlannerView.Thrust.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L9)

The planner's thrust section: its rows, and the heading's summary.

### constant `ReDefinition.Engineer.PlannerView.MassColumn`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L19)

Whether the thrust does the job, for every step that burns. It checks the thrust
against the weight where it decides, a launch and a landing on the engines, and
the time each burn in orbit takes against the orbit it is in. Each step shows
what it needs and what it has. Open, a step shows each stage it burns, with its TWR as it
starts and as it ends its part (in the air where the body has any), its thrust
and how long it burns. After the stages come each burn in orbit and the body.

### constant `ReDefinition.Engineer.PlannerView.IspColumn`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L20)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.TwrColumn`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.ThrustColumn`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.BurnColumn`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L23)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.MaxNotes`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.BurnName`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Step`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L31)

The step's index in `steps`.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Twr`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L33)

Lifts off or sets down on the engines: its TWR decides.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Body`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L36)

The body its TWR is against: the one it lifts off from or sets down on,
else the one of its first burn in orbit.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Uses`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L39)

The stages' burns on the step, as the budget gives them and as the burn check takes them, and the step's burns
in a circular orbit.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Stages`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Burns`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Longest`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L43)

The burn that takes the largest share of its orbit; null where none.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Notes`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L46)

Lines under its burns, coloured: the RCS of what docks, thrust off the
centre of mass at launch.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Warns`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L48)

Whether one of the notes warns, for the summary.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.Turn`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L51)

The seconds what flies it takes to turn by 90 degrees (Turning), NaN
where unknown; more than TurnLimit is slow.

### field `ReDefinition.Engineer.PlannerView.ThrustStep.TurnLimit`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L52)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.TurnLimitLanding`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L58)

How long a turn by 90 degrees may take: at launch and at landing, where the
vessel steers as it climbs or sets down, and in orbit, where it turns to a
burn before it lights.

### constant `ReDefinition.Engineer.PlannerView.TurnLimitOrbit`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L59)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.TurnColumn`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.thrustSteps`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L63)

The steps that burn, in the route's order, one row each.

### field `ReDefinition.Engineer.PlannerView.thrustOf`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L65)

Per step, its entry; null where it burns nothing.

### field `ReDefinition.Engineer.PlannerView.thrustOpen`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.thrustShown`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L67)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.ThrustRows`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L70)

The Thrust part's rows: the columns' names, a line where nothing burns, and each step's rows.

### method `ReDefinition.Engineer.PlannerView.ThrustAt(int)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L92)

The entry of a row; null for none.

### method `ReDefinition.Engineer.PlannerView.OpenThrust(int)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L99)

The entry of an open row; null for none, and for a closed one, so that its
texts are not written.

### method `ReDefinition.Engineer.PlannerView.ToggleThrust(int)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L106)

Opens the row's stages and burns, or folds them.

### method `ReDefinition.Engineer.PlannerView.ThrustStepRows(int)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L116)

A step's line and, while it is open, its stages, its RCS, its burns in orbit, its notes and its body.

### property `ReDefinition.Engineer.PlannerView.ThrustRoom`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L203)

What a step's line leaves beside its cells and its button; the turn's
column stands there where it fits, else its note alone says it.

### property `ReDefinition.Engineer.PlannerView.TurnFits`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L209)

Whether the turn's column fits on a step's line.

### method `ReDefinition.Engineer.PlannerView.TwrNeeded(ThrustStep)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L216)

What a lift-off or a set-down needs: 1.2 from a body with air, 1 otherwise;
nothing along a runway.

### method `ReDefinition.Engineer.PlannerView.Deciding(ThrustStep)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L226)

The stage that lifts off or sets down: the first of a launch, the last of a
landing.

### method `ReDefinition.Engineer.PlannerView.ThrustNeedsText(ThrustStep)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L233)

What the step needs: a TWR, "Runway", or burns under MaxShare of their orbit.

### method `ReDefinition.Engineer.PlannerView.ThrustHasText(ThrustStep)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L244)

A launch or landing: the deciding stage's TWR at the surface, in the air
where the body has any. Otherwise the burn that takes the largest share of
its orbit: its time and share.

### field `ReDefinition.Engineer.PlannerView.MaxShare`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L261)

The share of an orbit a burn may take before it loses MaxLoss of its
delta-v.

### method `ReDefinition.Engineer.PlannerView.ShareAt(double)`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L264)

The share of an orbit a burn may take before it loses `loss` of its delta-v, found by halving.

### method `ReDefinition.Engineer.PlannerView.Percent(double)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L277)

A share as whole per cent: "13%".

### method `ReDefinition.Engineer.PlannerView.BurnColour(Burn)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L283)

Red for a burn too short of thrust or too long, orange for one over WarnLoss, else green.

### method `ReDefinition.Engineer.PlannerView.ThrustStageName(ThrustStep,int)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L290)

The coloured name of the step's stage in that row.

### method `ReDefinition.Engineer.PlannerView.TwrValue(ThrustStep,int,bool,bool)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L297)

As the stage starts or ends its part, in vacuum, or in the air at the surface
on a launch or landing where the body has any.

### method `ReDefinition.Engineer.PlannerView.StageMassText(ThrustStep,int)`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L307)

What the vessel weighs as the stage starts its part of the step.

### method `ReDefinition.Engineer.PlannerView.StageIspText(ThrustStep,int)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L314)

In vacuum: the exhaust speed the stage's delta-v comes from, over g0.

### method `ReDefinition.Engineer.PlannerView.StageThrustText(ThrustStep,int)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L322)

The stage's thrust in vacuum, in whole kN.

### method `ReDefinition.Engineer.PlannerView.StageBurnText(ThrustStep,int)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L329)

How long the stage burns for its part of the step.

### method `ReDefinition.Engineer.PlannerView.BurnName_(ThrustStep,int)`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L336)

A burn in orbit: its name, then "4m 10s, 13% of 32m 05s, 20 m/s lost".

### method `ReDefinition.Engineer.PlannerView.BurnText(ThrustStep,int)`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L343)

The burn's time ("+" where the stages fall short), its share of the orbit, the orbit's period, and the delta-v lost.

### method `ReDefinition.Engineer.PlannerView.ThrustBodyText(ThrustStep)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L354)

"Kerbin: surface gravity 9.81 m/s², atmosphere 1.00 atm".

### method `ReDefinition.Engineer.PlannerView.ThrustSummary`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L368)

"Enough thrust on every step", or the steps where it is too little or a burn
too long.

## class `ReDefinition.Engineer.PlannerView.ThrustStep`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Thrust.cs#L28)

A step as the thrust section shows it, worked out with the budget.

