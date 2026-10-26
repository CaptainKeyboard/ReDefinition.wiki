# src/Engineer/Planner/SectionRcs.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/SectionRcs.cs)

## class `ReDefinition.Engineer.SectionRcs`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/SectionRcs.cs#L13)

The RCS of a group of parts as a stage starts or after it burnt (-1 for none).
It gives the thrusters' thrust in kN and their thrust over Isp, the propellant for
them, and the delta-v that gives `mass`, in m/s. Of the group's parts only
those still attached count (PartFacts.AttachedIn). Only the resources
their own RCS thrusters burn count, in the mix they burn them in
(StageTable.UsablePropellant), and no more than what `mass` still holds over those
parts' dry mass. Free of Unity, tested.

### method `ReDefinition.Engineer.SectionRcs.Of(IList<PartFacts>,IEnumerable<int>,int,double,double,double,double,double)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/SectionRcs.cs#L17)

`members`: the group's parts by index; `stage`: the stage they count as, -1 for none; `mass`: what the group weighs
then, in tonnes. The outputs as above.

