# src/Engineer/Planner/RoutePlanner.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs)

## class `ReDefinition.Engineer.PlannerBody`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L8)

A body as the planner needs it, read from the game (PlannerBodies), so that
the planner works for any system Kopernicus loads. Free of Unity.

### field `ReDefinition.Engineer.PlannerBody.Name`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L12)

As the player reads it, and as the game knows it whatever the
language (CelestialBody.bodyName): plans keep the second.

### field `ReDefinition.Engineer.PlannerBody.Id`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerBody.Parent`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L15)

Its parent's index in the list, -1 for the star.

### field `ReDefinition.Engineer.PlannerBody.Mu`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L17)

Its gravitational parameter, in m^3/s^2, its radius and its atmosphere's height in metres, its day in seconds.

### field `ReDefinition.Engineer.PlannerBody.Radius`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerBody.RotationPeriod`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerBody.AtmosphereDepth`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerBody.SurfacePressure`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L22)

At sea level, in atmospheres.

### field `ReDefinition.Engineer.PlannerBody.SemiMajorAxis`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L24)

Its orbit's semi-major axis around the parent, in metres.

### field `ReDefinition.Engineer.PlannerBody.Inclination`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L26)

Degrees, against the parent's reference plane.

### field `ReDefinition.Engineer.PlannerBody.SphereOfInfluence`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L28)

In metres; infinite for the star.

### field `ReDefinition.Engineer.PlannerBody.LowOrbitAltitude`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L30)

Above the atmosphere or the highest ground.

### field `ReDefinition.Engineer.PlannerBody.Oxygen`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L34)

Its air holds oxygen (CelestialBody.atmosphereContainsOxygen), and the
speed of sound in it where the pressure is AirLaunch.HighAir of its sea
level's, in m/s.

### field `ReDefinition.Engineer.PlannerBody.SpeedOfSound`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L35)

(with the comment of the run above)

### property `ReDefinition.Engineer.PlannerBody.HasAtmosphere`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L38)

Whether it has air at all.

## enum `ReDefinition.Engineer.StopKind`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L49)

Entry and Transfer are no destinations the player picks. Entry: the vessel on
its way down into a body's air, with no orbit, where the rest of it is left
before a lander lands with parachutes. Transfer: on the way across after the
burn that leaves, before the one that arrives, where the player splits a
transfer's burns (RouteSteps).

### enum member `ReDefinition.Engineer.StopKind.Surface`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L52)

On the ground; in a circular orbit; on the way down into the air; on the way across between its two burns.

### enum member `ReDefinition.Engineer.StopKind.Orbit`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L53)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.StopKind.Entry`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L54)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.StopKind.Transfer`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L55)

(with the comment of the run above)

## class `ReDefinition.Engineer.RouteStop`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L59)

One point of the route: a body, on its surface or in a circular orbit.

### constant `ReDefinition.Engineer.RouteStop.NoBody`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L62)

A destination whose body the player has not picked yet.

### field `ReDefinition.Engineer.RouteStop.Body`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L65)

The body's index in the planner's list, or NoBody; where at it the stop is.

### field `ReDefinition.Engineer.RouteStop.Kind`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStop.Altitude`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L68)

Above the surface, for an orbit.

### field `ReDefinition.Engineer.RouteStop.UseAtmosphere`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L71)

Arriving here uses the body's atmosphere: aerobraking into the orbit, or
parachutes and heat shield for a landing.

### constant `ReDefinition.Engineer.RouteStop.Roles`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L73)

The steps a way can have: launch, transfer, arrival, landing (StepRole).

### field `ReDefinition.Engineer.RouteStop.By`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L78)

For each step on the way here (by StepRole, RouteSteps), By holds who flies it, as a
Flyer's code, -1 where the planner works it out. Refuel holds whether a section that
docks at the step's end is refilled from the rest's tanks.

### field `ReDefinition.Engineer.RouteStop.Refuel`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStop.RefuelFrom`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L82)

The rest's stage the section is refilled from first, by its number; -1 for
KSP's order.

### field `ReDefinition.Engineer.RouteStop.Stages`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L85)

For each step on the way here: the stages the player saves on it or drops
after it (StageBudget).

### field `ReDefinition.Engineer.RouteStop.OrbitFirst`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L88)

On the way to a landing on parachutes: into an orbit first, rather than
straight into the air.

### field `ReDefinition.Engineer.RouteStop.SplitBurns`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L91)

The way across here in two steps: the burn that leaves, and the one that
arrives (RouteSteps).

### field `ReDefinition.Engineer.RouteStop.Origin`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L93)

For a Transfer point: where the way across starts and where it ends.

### field `ReDefinition.Engineer.RouteStop.Final`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L94)

(with the comment of the run above)

### method `ReDefinition.Engineer.RouteStop.Copy`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L97)

A copy whose arrays and stage plans can be changed without changing this stop.

## class `ReDefinition.Engineer.LegLine`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L109)

One burn of a leg, as the planner lists it.

### field `ReDefinition.Engineer.LegLine.Name`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L112)

What the burn is for the player ("Circularise"), and the delta-v it takes, in m/s.

### field `ReDefinition.Engineer.LegLine.DeltaV`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Engineer.LegLine.Body`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L116)

A burn in a circular orbit: the body and the orbit's radius, in metres; -1
where it is no such burn (a launch, a landing, a plane change on the way).

### field `ReDefinition.Engineer.LegLine.Radius`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L117)

(with the comment of the run above)

## class `ReDefinition.Engineer.Leg`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L121)

What going from one stop to the next costs, burn by burn.

### field `ReDefinition.Engineer.Leg.From`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L124)

The stops it goes from and to, by their index in the route, and its burns.

### field `ReDefinition.Engineer.Leg.To`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Engineer.Leg.Lines`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L126)

(with the comment of the run above)

### property `ReDefinition.Engineer.Leg.DeltaV`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L129)

The delta-v of all its burns, in m/s.

### method `ReDefinition.Engineer.Leg.Add(string,double,int,double)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L140)

Adds a burn, leaving out one under half a metre per second.

## class `ReDefinition.Engineer.RoutePlanner`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L153)

The delta-v of a route, from the bodies' own gravity, size, rotation,
atmosphere and orbits (src/Engineer/README.md). Transfers are Hohmann
transfers between circular orbits, with patched conics across spheres of
influence. A burn from a low orbit leaves with the excess speed the transfer
around the common parent needs. One at the far end captures from the
excess speed it arrives with. Launches and landings are estimates. Free of
Unity, tested.

### constant `ReDefinition.Engineer.RoutePlanner.TurnFactor`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L161)

Launch and landing cost 7 % over the low orbit's speed for the turn and the
gravity lost on the way up, less what the ground's rotation gives. In
an atmosphere they also cost what its drag and the steeper climb take,
sqrt(g \* depth) grown with the air's density. Fitted to the stock
system's known figures: Kerbin 3,400 m/s, Duna 1,450, Eve 8,000,
Laythe 2,900, the Mun 580, Tylo 2,270. Each is within 4 % (PlannerTests).

### constant `ReDefinition.Engineer.RoutePlanner.VacuumAllowance`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L162)

(with the comment of the run above)

### constant `ReDefinition.Engineer.RoutePlanner.AtmosphereLoss`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L163)

(with the comment of the run above)

### constant `ReDefinition.Engineer.RoutePlanner.DenseAtmosphereLoss`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L164)

(with the comment of the run above)

### constant `ReDefinition.Engineer.RoutePlanner.ThinAtmosphere`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L166)

Below this pressure a parachute landing still needs a powered end.

### constant `ReDefinition.Engineer.RoutePlanner.ThinLandingShare`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L167)

(with the comment of the run above)

### constant `ReDefinition.Engineer.RoutePlanner.AerobrakeShare`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L169)

What is left after aerobraking: raising the periapsis out of the air.

### constant `ReDefinition.Engineer.RoutePlanner.AerobrakeDepth`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L171)

Where an aerobraking pass dips to, as a share of the atmosphere's depth.

### method `ReDefinition.Engineer.RoutePlanner.Legs(IList<PlannerBody>,IList<RouteStop>,bool)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L174)

What each step from one stop to the next costs.

### constant `ReDefinition.Engineer.RoutePlanner.LeavingBurn`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L183)

The burn that leaves an orbit on the way across; every other burn of a
transfer arrives.

### method `ReDefinition.Engineer.RoutePlanner.LegOf(IList<PlannerBody>,RouteStop,RouteStop,int,bool)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L187)

What going from `from` to `to` costs, burn by burn; `index`: the leg's number, counted from 0. `planeChanges`:
with the plane change between the bodies' orbits on the way across.

### method `ReDefinition.Engineer.RoutePlanner.Part(Leg,bool)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L309)

The burns of a leg that leave, or the others.

### method `ReDefinition.Engineer.RoutePlanner.Leave(IList<PlannerBody>,List<int>,int,int,double,double)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L320)

The burn in a low orbit of `body` that leaves it, and every parent up
to `top`, with `excess` over `top`'s own speed around the common
parent. The same burn, the other way round, captures on arrival.

### method `ReDefinition.Engineer.RoutePlanner.Launch(PlannerBody)`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L338)

Up from the surface into the body's low orbit: the estimate the constants above describe.

### method `ReDefinition.Engineer.RoutePlanner.Landing(PlannerBody,bool)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L358)

Powered all the way where there is no air or none is used; with
parachutes and a heat shield only thin air leaves a powered end.

### method `ReDefinition.Engineer.RoutePlanner.Hohmann(double,double,double,double,double)`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L370)

The two burns of a Hohmann transfer between circular orbits of radius `r1` and `r2`: the one that leaves and the
one that circularises.

### method `ReDefinition.Engineer.RoutePlanner.Circular(double,double)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L378)

The speed in a circular orbit of that radius.

### method `ReDefinition.Engineer.RoutePlanner.VisViva(double,double,double)`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L384)

The speed at `radius` on an orbit of that semi-major axis.

### method `ReDefinition.Engineer.RoutePlanner.OrbitRadius(PlannerBody,RouteStop)`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L390)

The radius of the stop's orbit: its own, or the body's low orbit for a stop that is not one.

### method `ReDefinition.Engineer.RoutePlanner.Chain(IList<PlannerBody>,int)`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L397)

The body and its parents, the body first.

### method `ReDefinition.Engineer.RoutePlanner.CommonAncestor(List<int>,List<int>)`

[line 405](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L405)

The first body of `up` that `down` has too; -1 for none.

### method `ReDefinition.Engineer.RoutePlanner.ChildOn(List<int>,int)`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L414)

The body on the chain directly below `ancestor`; -1 where the chain
starts at the ancestor.

### method `ReDefinition.Engineer.RoutePlanner.Km(double)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RoutePlanner.cs#L421)

Metres as whole kilometres, for a burn's name ("80 km").

