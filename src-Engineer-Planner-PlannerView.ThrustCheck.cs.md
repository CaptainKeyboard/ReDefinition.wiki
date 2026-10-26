# src/Engineer/Planner/PlannerView.ThrustCheck.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs)

### class `ReDefinition.Engineer.PlannerView`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L11)

The thrust section's figures and notes, worked out with the budget: per step
its stages and burns, how fast what flies it turns, its RCS and electric
charge.

### field `ReDefinition.Engineer.PlannerView.turnLog`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L14)

What KSP.log last said of the turns, so that it says a change once.

### field `ReDefinition.Engineer.PlannerView.turnLogged`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.turnAlerts`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L18)

Per step, what the route says of how it turns and docks; null where nothing.

### method `ReDefinition.Engineer.PlannerView.Alert(int,string)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L21)

Adds a line under the step on the route about how it turns or docks.

### method `ReDefinition.Engineer.PlannerView.UpdateThrust`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L29)

The steps that burn, each with its stages and its burns in orbit; before the
warnings, which take the burns that last too long from them.

### method `ReDefinition.Engineer.PlannerView.AddTurn(ThrustStep,RouteStep)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L79)

How fast what flies the step turns: at launch as its first stage lights,
its gimbals counting; at landing as its last stage lights, likewise; in
orbit as its first stage starts, before it lights, on its reaction wheels
and RCS alone. A note says it; one in orange where it is slower than the
step allows.

### method `ReDefinition.Engineer.PlannerView.TurnSlow(ThrustStep)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L127)

Whether what flies the step takes longer than its limit to turn by 90 degrees.

### method `ReDefinition.Engineer.PlannerView.Capital(string)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L133)

The text with its first letter capital.

### method `ReDefinition.Engineer.PlannerView.TurnText(ThrustStep)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L139)

"12 s", in orange where slow; "None" where it cannot turn.

### method `ReDefinition.Engineer.PlannerView.AddNotes(ThrustStep)`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L155)

The RCS of what flies the step, as the step starts: the delta-v its RCS
propellant gives it, its thrusters' thrust and combined Isp in vacuum and
their TWR at standard gravity, as KSP states a TWR in the editor; where it
docks, for the last metres, in orange and on the route where it has no RCS
or no RCS propellant. The electric charge an ion engine burns over the
step against what the vessel holds.

### class `ReDefinition.Engineer.PlannerView.RcsInfo`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L191)

What flies a step has of RCS, as the step starts, or as it docks at its
end: its mass, its thrusters' thrust and combined Isp in vacuum, the RCS
propellant on it and the delta-v that gives (SectionRcs).

### field `ReDefinition.Engineer.PlannerView.RcsInfo.Mass, Thrust, Isp, Propellant, DeltaV`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L194)

In tonnes, kN, seconds, tonnes and m/s.

### property `ReDefinition.Engineer.PlannerView.RcsInfo.StartTwr`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L198)

Thrust against weight at standard gravity, as KSP states a TWR in the
editor, full and with the propellant spent.

### property `ReDefinition.Engineer.PlannerView.RcsInfo.EndTwr`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L204)

With the RCS propellant spent.

### property `ReDefinition.Engineer.PlannerView.RcsInfo.Seconds`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L210)

At full thrust until the propellant is spent.

### field `ReDefinition.Engineer.PlannerView.rcsOf`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L217)

Per step, what flies it has of RCS; null where it has none.

### method `ReDefinition.Engineer.PlannerView.RcsAt(int)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L220)

The step's RCS; null where it has none or there is no such step.

### method `ReDefinition.Engineer.PlannerView.RcsCell(ThrustStep,System.Func<RcsInfo,string>)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L226)

A cell of the RCS row, dim; empty where the step has no RCS.

### method `ReDefinition.Engineer.PlannerView.RcsRatio(double)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L233)

An RCS TWR, far below 1: to three places where it is under 0.1.

### method `ReDefinition.Engineer.PlannerView.FlyingParts(RouteStep)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L239)

The parts of what flies a step, by index.

### method `ReDefinition.Engineer.PlannerView.ElectricNote(ThrustStep)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L253)

Where the step's engines burn electric charge (ion engines): what they burn over the step against what the vessel
holds, a note in orange where it holds less.

### method `ReDefinition.Engineer.PlannerView.Launches(RouteStep)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L282)

Whether the step lifts off from a surface.

### method `ReDefinition.Engineer.PlannerView.LandsOnEngines(RouteStep)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.ThrustCheck.cs#L288)

Whether the step lands on its engines, not on parachutes in thick air.

