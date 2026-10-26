# src/Engineer/Planner/ClampedLaunch.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/ClampedLaunch.cs)

## class `ReDefinition.Engineer.ClampedLaunch`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/ClampedLaunch.cs#L16)

Stages fired while the vessel still stands on the pad, and the stage that lifts
it off, as they burn in flight: together (src/Engineer/README.md). The pad
holds it while launch clamps do, or, without clamps, while the engines lit
cannot lift its weight.
KSP's delta-v simulation burns every stage after the one before; engines lit
on the pad would burn their tanks alone before the boosters that fire with the
clamps. Here the held stages (the core) and the releasing stage (the boosters)
lift off together, at their summed thrust and flow, until one of them is
empty. The other burns on alone, after the boosters are dropped where the core
stays on longer. Free of Unity, tested.

### method `ReDefinition.Engineer.ClampedLaunch.Parallel(List<StageRow>,IList<PartFacts>,Dictionary<int,string>,double,string)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/ClampedLaunch.cs#L24)

`rows` in firing order, the highest number first. The rows as they burn:
the lift-off, numbered as the last held stage, and what burns on after it,
numbered as the releasing stage. So the order by number stays the order
they burn in. The argument `labels` names them ("S4+3", then "S4" or "S3").
`gravity`: at the launch body's surface, in m/s²; `launchBody`: its name, for the
thrust in its air (StageRow.ThrustAtSurface), null for vacuum.

### method `ReDefinition.Engineer.ClampedLaunch.Burns(PartFacts,int)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/ClampedLaunch.cs#L140)

The part's resources lose mass in the stage (PartFacts.StageFuel).

### method `ReDefinition.Engineer.ClampedLaunch.Decouples(IList<PartFacts>,int,bool)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/ClampedLaunch.cs#L148)

The highest stage that decouples the engines lit on the pad (`core`) or with
the clamps' release.

### method `ReDefinition.Engineer.ClampedLaunch.Exhaust(StageRow)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/ClampedLaunch.cs#L158)

A stage's exhaust speed in vacuum, from its delta-v and its masses.

