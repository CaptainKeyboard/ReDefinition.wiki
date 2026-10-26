# src/Engineer/StageTable.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs)

## class `ReDefinition.Engineer.StageRow`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L9)

One stage of the vessel in the editor, as the planner takes it: what KSP's
own delta-v simulation gives for it (VesselDeltaV) and what is worked out
beside it. Stages are numbered as KSP numbers them: the highest fires
first, stage 0 last.

### field `ReDefinition.Engineer.StageRow.Number`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L12)

KSP's number for the stage: the highest fires first, stage 0 last.

### field `ReDefinition.Engineer.StageRow.DeltaV`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L15)

For the situation chosen (body, sea level, altitude or vacuum).

### field `ReDefinition.Engineer.StageRow.Thrust`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageRow.BurnTime`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageRow.StartMass`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageRow.EndMass`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageRow.DeltaVVacuum`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L22)

In vacuum, whatever situation is chosen: what the planner budgets with.

### field `ReDefinition.Engineer.StageRow.ThrustVacuum`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageRow.ThrustAtSurface`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L25)

At the surface of each body with air, by its name (CelestialBody.bodyName).

### field `ReDefinition.Engineer.StageRow.Solid`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L29)

Its engines cannot be shut down or throttled (solid rocket boosters,
ModuleEngines.throttleLocked or !allowShutdown): once lit it burns out.

### field `ReDefinition.Engineer.StageRow.Air`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L32)

The air-breathing engines' part of the launch (AirLaunch), not a stage of
KSP's.

### field `ReDefinition.Engineer.StageRow.ElectricRate`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L35)

The electric charge its engines burn at full thrust, in units per second
(an ion engine's), which KSP's simulation leaves out.

### method `ReDefinition.Engineer.StageRow.Copy`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L38)

A copy to change, its thrust at the surfaces its own.

## class `ReDefinition.Engineer.StageTable`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L48)

The rocket equation and the propellant thrusters can burn, as the planner
works with them. Free of Unity, tested.

### method `ReDefinition.Engineer.StageTable.RocketDeltaV(double,double,double)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L52)

The delta-v a stage gets from its engines' specific impulse and the
propellant it burns: Tsiolkovsky, with standard gravity as KSP uses it.

### method `ReDefinition.Engineer.StageTable.UsablePropellant(IDictionary<string,double>,IDictionary<string,double>)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L64)

The propellant thrusters can burn from what is held, in tonnes. They draw
their propellants in the mix they burn them in (`mix`, per resource its
share of the flow by mass, in any unit). The resource that runs out
first ends it, and the rest of the others stays. A Vernor's liquid fuel and
oxidizer come from the tanks it reaches, as far as they go together.
`held`: per resource, in tonnes.

### method `ReDefinition.Engineer.StageTable.UsablePropellant(IDictionary<string,Dictionary<string,double>>,IDictionary<string,double>)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L83)

Thrusters of several mixes (monopropellant blocks and Vernors) each burn their
own: the sum of what each mix can burn of what is held, each resource
counted once, for the mix that burns the most of it.

### constant `ReDefinition.Engineer.StageTable.StandardGravity`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/StageTable.cs#L104)

PhysicsGlobals.GravitationalAcceleration, KSP's g0.

