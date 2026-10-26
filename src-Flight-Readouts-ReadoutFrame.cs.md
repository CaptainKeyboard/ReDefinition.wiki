# src/Flight/Readouts/ReadoutFrame.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs)

### class `ReDefinition.Flight.Readouts.ReadoutFrame`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L12)

What the readouts read, taken once per refresh: the active vessel, its orbit
and body, its target, and the heavier sums, each worked out on first use and
kept for the refresh.
Vectors are in KSP's orbit frame ("zup": z towards the body's north, as
Orbit.getRelativePositionAtUT gives them); the world's is its xzy.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.Vessel`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L15)

The active vessel, its orbit, the body it goes round, its target (null for none), and the universal time now.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.Orbit`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.ReadoutFrame.Body`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.ReadoutFrame.Target`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.ReadoutFrame.Now`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L19)

(with the comment of the run above)

### constructor `ReDefinition.Flight.Readouts.ReadoutFrame.ReadoutFrame(Vessel)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L22)

Takes the vessel as it is now; null for no vessel, which leaves the frame not Ready.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.Ready`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L32)

Whether there is a vessel with an orbit and a body to read.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.Elliptic`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L38)

Whether the vessel's orbit is closed.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.Gravity`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L46)

Gravity where the vessel is, in m/s^2.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.maxThrust`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L58)

NaN until worked out for the refresh.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.MaxThrust`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L64)

What the engines lit now give at full throttle where the vessel is, in kN:
each engine's full fuel flow times its Isp at the pressure here times g0,
at its thrust limit (ModuleEngines: maxFuelFlow, atmosphereCurve,
thrustPercentage), as KSP works an engine's thrust out.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.engineThrust`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L84)

NaN until worked out for the refresh.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.Thrust`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L87)

What the engines give now, in kN.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.impact`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L106)

The time to impact and whether it was worked out for the refresh.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.impactDone`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L107)

(with the comment of the run above)

### property `ReDefinition.Flight.Readouts.ReadoutFrame.ImpactSeconds`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L111)

Seconds until the vessel's path meets the ground, while it falls (Impact.Seconds); NaN while it climbs or does
not meet it.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.suicideDone`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L125)

Whether the last moment to brake was worked out for the refresh, and its figures.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.suicideDistance, suicideSeconds, suicideDeltaV`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L126)

(with the comment of the run above)

### method `ReDefinition.Flight.Readouts.ReadoutFrame.SuicideBurn(double,double,double)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L133)

The last moment to brake to a stop over the ground, falling at the
vertical speed now and gaining speed under gravity until then, at full
thrust (ReadoutMath.SuicideBurn): how high over the ground to light, how
long until then, and the delta-v. The horizontal speed is not counted:
the fall alone, both in the coast and in the burn.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.slope`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L149)

The slope under the vessel and whether it was looked for in the refresh.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.slopeDone`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L150)

(with the comment of the run above)

### property `ReDefinition.Flight.Readouts.ReadoutFrame.Slope`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L155)

The ground's slope under the vessel, in degrees: the normal of KSP's
terrain collider (layer 15, local scenery) where a ray straight down meets
it, against the local vertical; NaN beyond 5 km.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.AeroAngles(double,double)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L175)

The angle between the nose and the flight through the air, in the pitch
plane (angle of attack) and the yaw plane (sideslip), in degrees: the
surface velocity against the control point's up (the nose), forward (the
belly) and right.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.hottestDone`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L192)

Whether the hottest part was looked for in the refresh, its share of its limit, and its name.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.hottest`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L193)

(with the comment of the run above)

### field `ReDefinition.Flight.Readouts.ReadoutFrame.hottestName`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L194)

(with the comment of the run above)

### method `ReDefinition.Flight.Readouts.ReadoutFrame.Hottest(string)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L198)

The part nearest its limit: the higher of its inside's and its skin's
temperature against their maximum, as a share, and its name.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.FindHottest(string)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L210)

The part nearest its temperature limit, by the higher share of its inside's and its skin's.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.Signs`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L228)

Both ways along the line where the planes cross, made once.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.TimeToNode(Orbit,Vector3d,bool)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L233)

How long until the vessel crosses the plane with normal `normal` (zup)
going to its normal's side (ascending) or away from it; NaN where the
orbit does not cross it in a turn.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.TargetOrbit`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L254)

The target's orbit; null without a target, or one with no orbit.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.TargetPosition`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L260)

Where the target stands in the world; zero without a target.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.RelativeVelocity`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L266)

The vessel's velocity against the target's, in the world's frame.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.approachDone`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L272)

Whether the closest approach was worked out for the refresh, and how near and how soon it comes.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.approachDistance, approachSeconds`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L273)

(with the comment of the run above)

### method `ReDefinition.Flight.Readouts.ReadoutFrame.ClosestApproach(double,double)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L279)

The closest the vessel comes to its target within a turn of its orbit (at
most ten of KSP's days): both orbits followed at the same times, their
bodies' own paths included (Orbit.getTruePositionAtUT), in 720 steps, then
the nearest step narrowed down by thirds.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.Gap(Orbit,double)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L320)

How far apart the vessel and the target are `after` seconds from now, their bodies' own paths included.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.Mutual(Orbit)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L328)

The orbit that goes round the same body as the target's: the vessel's own,
or, where the target goes round the body the vessel's body goes round (a
planet from another planet's orbit), that body's.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.Phase(Orbit,Orbit)`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L339)

The angle from `own` to `target` round the body, in the way `own` goes,
from 0 to 360.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.Normal(Orbit,double)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L350)

The normal of the orbit's plane at that time, unnormalised (zup).

### property `ReDefinition.Flight.Readouts.ReadoutFrame.ApproachSpeed`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L358)

The speed against the target at the closest approach, in m/s: both
orbits' velocities at that time (Orbit.getOrbitalVelocityAtUT), where
they go round the same body; NaN otherwise.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.rcsDone`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L373)

The RCS's delta-v once worked out, kept for the refresh.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.rcsDeltaV`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L374)

(with the comment of the run above)

### property `ReDefinition.Flight.Readouts.ReadoutFrame.RcsDeltaV`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L386)

What the RCS propellant on board gives the vessel, in m/s: its RCS
thrusters' combined Isp in vacuum (thrust over the sum of thrust over
Isp, ModuleRCS: thrusterPower at thrustPercentage, atmosphereCurve at 0),
and the propellant they can burn, by the rocket equation. NaN without RCS.
Each propellant counts from the parts its thrusters draw it from, as
Part.GetConnectedResourceTotals finds them for its flow mode (the part
itself, its crossfeed set, or the whole vessel), each part once, in the
mix each kind of thruster burns it in (StageTable.UsablePropellant): a
Vernor's liquid fuel and oxidizer from the tanks it reaches, as far as
they go together.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.FindRcsDeltaV`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L400)

The RCS's delta-v as RcsDeltaV says; NaN without RCS.

### method `ReDefinition.Flight.Readouts.ReadoutFrame.AddSources(Part,ResourceFlowMode,HashSet<Part>)`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L445)

The parts a thruster on `part` draws a propellant of flow mode `mode` from,
as Part.GetConnectedResourceTotals takes them.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.TargetPort`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L468)

The target's docking port, where the target is one.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.ownPortDone`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L474)

Whether the own port was looked for in the refresh, and the one found.

### field `ReDefinition.Flight.Readouts.ReadoutFrame.ownPort`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L475)

(with the comment of the run above)

### property `ReDefinition.Flight.Readouts.ReadoutFrame.OwnPort`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L487)

The vessel's own docking port that docks with the target port, for the
distance to it and the closing speed: the port the vessel controls from
("Control from here", ModuleDockingNode.MakeReferenceTransform), where it
is free and fits the target; else its free port nearest the target port
that fits it, the one KSP's magnet takes first as they close; null where
the target is no port or the vessel has none that fits. A port fits where
the two share a node type, free where it is not docked, attached in the
editor or disabled (ReadoutMath.PortFits, PortFree; ModuleDockingNode,
decompiled). The nose the navball marker and PORT ALIGNMENT read stays
the control point: that is what the player turns.

### property `ReDefinition.Flight.Readouts.ReadoutFrame.DockingFrom`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Readouts/ReadoutFrame.cs#L516)

Where the docking readouts measure from: the own port's face (OwnPort),
which meets the target port's at contact, else the control point.

