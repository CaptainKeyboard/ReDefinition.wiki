# src/Engineer/Planner/PlannerView.ThrustCheck.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L8)

The thrust section's figures and notes, worked out with the budget: per step
its stages and burns, how fast what flies it turns, its RCS and electric
charge.

### field `ReDefinition.Engineer.PlannerView.turnLog`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L11)

What KSP.log last said of the turns, so that it says a change once.

### field `ReDefinition.Engineer.PlannerView.turnLogged`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L12)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.turnAlerts`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L15)

Per step, what the route says of how it turns and docks; null where nothing.

### method `ReDefinition.Engineer.PlannerView.Alert(int,string)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L18)

Adds a line under the step on the route about how it turns or docks.

### method `ReDefinition.Engineer.PlannerView.UpdateThrust`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L26)

The steps that burn, each with its stages and its burns in orbit; before the
warnings, which take the burns that last too long from them.

### method `ReDefinition.Engineer.PlannerView.AddTurn(ThrustStep,RouteStep)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L76)

Works out how fast what flies the step turns. At launch it is as its first stage lights,
its gimbals counting. At landing it is as its last stage lights, likewise. In
orbit it is as its first stage starts, before it lights, on its reaction wheels
and RCS alone. A note says it, and one in orange where it is slower than the
step allows.

### method `ReDefinition.Engineer.PlannerView.TurnSlow(ThrustStep)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L124)

Whether what flies the step takes longer than its limit to turn by 90 degrees.

### method `ReDefinition.Engineer.PlannerView.Capital(string)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L130)

The text with its first letter capital.

### method `ReDefinition.Engineer.PlannerView.TurnText(ThrustStep)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L136)

"12 s", in orange where slow; "None" where it cannot turn.

### method `ReDefinition.Engineer.PlannerView.AddNotes(ThrustStep)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L152)

Adds the notes of a step on the RCS of what flies it, as the step starts. They give the delta-v
its RCS propellant gives it, its thrusters' thrust and combined Isp in vacuum and
their TWR at standard gravity, as KSP states a TWR in the editor. Where it
docks, for the last metres, a note in orange and on the route says it has no RCS
or no RCS propellant. The electric charge an ion engine burns over the
step is set against what the vessel holds.

### field `ReDefinition.Engineer.PlannerView.RcsInfo.Mass, Thrust, Isp, Propellant, DeltaV`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L191)

In tonnes, kN, seconds, tonnes and m/s.

### property `ReDefinition.Engineer.PlannerView.RcsInfo.StartTwr`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L195)

Thrust against weight at standard gravity, as KSP states a TWR in the
editor, full and with the propellant spent.

### property `ReDefinition.Engineer.PlannerView.RcsInfo.EndTwr`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L201)

With the RCS propellant spent.

### property `ReDefinition.Engineer.PlannerView.RcsInfo.Seconds`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L207)

At full thrust until the propellant is spent.

### field `ReDefinition.Engineer.PlannerView.rcsOf`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L214)

Per step, what flies it has of RCS; null where it has none.

### method `ReDefinition.Engineer.PlannerView.RcsAt(int)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L217)

The step's RCS; null where it has none or there is no such step.

### method `ReDefinition.Engineer.PlannerView.RcsCell(ThrustStep,System.Func<RcsInfo,string>)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L223)

A cell of the RCS row, dim; empty where the step has no RCS.

### method `ReDefinition.Engineer.PlannerView.RcsRatio(double)`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L230)

An RCS TWR, far below 1: to three places where it is under 0.1.

### method `ReDefinition.Engineer.PlannerView.FlyingParts(RouteStep)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L236)

The parts of what flies a step, by index.

### method `ReDefinition.Engineer.PlannerView.ElectricNote(ThrustStep)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L250)

Where the step's engines burn electric charge (ion engines): what they burn over the step against what the vessel
holds, a note in orange where it holds less.

### method `ReDefinition.Engineer.PlannerView.Launches(RouteStep)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L279)

Whether the step lifts off from a surface.

### method `ReDefinition.Engineer.PlannerView.LandsOnEngines(RouteStep)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L285)

Whether the step lands on its engines, not on parachutes in thick air.

## class `ReDefinition.Engineer.PlannerView.RcsInfo`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L188)

What flies a step has of RCS, as the step starts, or as it docks at its
end: its mass, its thrusters' thrust and combined Isp in vacuum, the RCS
propellant on it and the delta-v that gives (SectionRcs).

