# src/Engineer/Planner/Turning.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs)

## class `ReDefinition.Engineer.Turning`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L23)

How fast what flies a step can turn (docs/player/planner.md) is the time to
turn it by 90 degrees about its pitch or yaw axis, whichever is slower. It
speeds up over the first half and slows down over the second at the
most its torque allows, from rest to rest (2 \* sqrt(angle / acceleration)).

Its torque is as KSP's own ITorqueProvider modules give theirs (decompiled).
Reaction wheels give their PitchTorque and YawTorque at their authority limiter
(ModuleReactionWheel). RCS thrusters give each nozzle its thrust times its
lever about the centre of mass, those that turn one way against those that
turn the other, the weaker of the two counting (ModuleRCS). Gimballing
engines, while they burn, give their thrust times the sine of their gimbal range
times their distance from the centre of mass (ModuleGimbal). Its moment of
inertia is as AtmosphereAutopilot takes a vessel's (RotationModel.get\_moments):
each part's mass at its distance from the centre of mass, plus the part's
own, here a solid box of its colliders' size. Torque in kN m over inertia in
t m^2 gives radians per second squared.

### constant `ReDefinition.Engineer.Turning.Angle`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L26)

A quarter turn, in radians: the turn the time is given for.

### method `ReDefinition.Engineer.Turning.Seconds(IList<PartFacts>,IEnumerable<int>,int,int)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L32)

`members`: the parts that fly, by index; their masses as stage `stage`
starts (-1: as the vessel starts). `burning`: the stage whose engines
burn, their gimbals counting; -1 for none. Seconds, or infinity where it
cannot turn; NaN where nothing flies.

### method `ReDefinition.Engineer.Turning.Time(double,double)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L91)

From rest to rest through Angle at the torque's acceleration; infinity without torque, 0 without inertia.

### method `ReDefinition.Engineer.Turning.MassAt(PartFacts,int)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L102)

A part's mass as stage `stage` starts. It is its dry mass and what its
resources hold then (PartFacts.StageFuel: per stage its resources' mass as
the stage starts and ends). Where the stage leaves them alone, it counts what the
last stage before it left, else all it holds.

## struct `ReDefinition.Engineer.Nozzle`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L121)

One RCS nozzle: where it sits and the force it pushes with at full thrust, in
kN, in the vessel's frame; the axes it fires for.

### field `ReDefinition.Engineer.Nozzle.At`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L124)

Where it sits and the force at full thrust, in the vessel's frame; whether it fires for pitch, and for yaw.

### field `ReDefinition.Engineer.Nozzle.Force`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Engineer.Nozzle.Pitch`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Engineer.Nozzle.Yaw`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/Turning.cs#L127)

(with the comment of the run above)

