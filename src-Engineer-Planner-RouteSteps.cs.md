# src/Engineer/Planner/RouteSteps.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs)

## enum `ReDefinition.Engineer.StepRole`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L11)

The steps on the way from one destination to the next, each to a place of its
own. They go up from the surface into an orbit, across to the next body's orbit or
straight into its air (or from one orbit to another around the same body), and
down onto the surface. Where the player splits the way across, Transfer is the
burn that leaves and Arrive the burns after it.

### enum member `ReDefinition.Engineer.StepRole.Launch`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L15)

Up from a surface into an orbit; the way across, or the burn that leaves where it is split; the burns after it;
down onto the surface.

### enum member `ReDefinition.Engineer.StepRole.Transfer`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L16)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.StepRole.Arrive`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L17)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.StepRole.Land`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L18)

(with the comment of the run above)

## enum `ReDefinition.Engineer.SectionKind`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L23)

What a section of the vessel is for (PlannerState.Sections): it only sets what
the planner has it do by itself.

### enum member `ReDefinition.Engineer.SectionKind.Capsule`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L27)

Capsule: the crew's way home, which leaves everything else for good; Lander: lands where the rest waits; Satellite:
stays at its destination.

### enum member `ReDefinition.Engineer.SectionKind.Lander`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L28)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.SectionKind.Satellite`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L29)

(with the comment of the run above)

## class `ReDefinition.Engineer.RouteSection`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L33)

A section of the vessel as the route needs it.

### field `ReDefinition.Engineer.RouteSection.Id`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L36)

1 and up; 0 is the rest.

### field `ReDefinition.Engineer.RouteSection.Kind`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSection.Name`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L39)

Its name for the player: "Lander", "Satellite 2".

### field `ReDefinition.Engineer.RouteSection.Parent`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L41)

The section it is part of, 0 for the rest.

### field `ReDefinition.Engineer.RouteSection.Docks`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L44)

By itself, it comes back to what carried it and docks: the whole vessel flies
on after it where it meets the rest (a docking port separates it).

### field `ReDefinition.Engineer.RouteSection.CanDock`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L46)

It has a docking port, and the rest one to dock with.

### field `ReDefinition.Engineer.RouteSection.DeployAt`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L48)

A satellite: the destination it stays at, -1 for none.

## enum `ReDefinition.Engineer.FlyerKind`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L52)

Who flies a step, as Flyer holds it.

### enum member `ReDefinition.Engineer.FlyerKind.Ship`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L55)

The whole vessel; one section, with the sections part of it; the vessel leaving a section behind for good.

### enum member `ReDefinition.Engineer.FlyerKind.Alone`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L56)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.FlyerKind.Without`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L57)

(with the comment of the run above)

## struct `ReDefinition.Engineer.Flyer`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L63)

Who flies a step: the whole vessel; one section, with the sections that are part
of it; or the vessel leaving a section where it is for good. Kept in a stop's By
as a number: 0 the whole vessel, 1000 and 2000 on a section's id.

### field `ReDefinition.Engineer.Flyer.Kind`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L66)

Who, and the section's id for Alone and Without.

### field `ReDefinition.Engineer.Flyer.Section`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Engineer.Flyer.Ship`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L70)

The whole vessel flies it.

### method `ReDefinition.Engineer.Flyer.Alone(int)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L73)

One section flies, with the sections part of it.

### method `ReDefinition.Engineer.Flyer.Without(int)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L79)

The vessel flies on, leaving the section behind for good.

### property `ReDefinition.Engineer.Flyer.Code`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L85)

As kept in a stop's By: 0, or 1000 or 2000 on the section's id.

### method `ReDefinition.Engineer.Flyer.FromCode(int)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L91)

From the number kept in a stop's By.

### method `ReDefinition.Engineer.Flyer.Is(FlyerKind,int)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L99)

Whether it is of that kind, and for a section alone or left, that section.

## class `ReDefinition.Engineer.RouteStep`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L107)

One step of the route: who flies it, from where to where, what it costs, and
what leaves, docks or stays on it.

### field `ReDefinition.Engineer.RouteStep.Goal`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L110)

The destination it leads to; the leg is Goal - 1.

### field `ReDefinition.Engineer.RouteStep.Role`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Flyer`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Chosen`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L114)

Set by the player rather than worked out (RouteStop.By).

### field `ReDefinition.Engineer.RouteStep.From`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.To`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Leg`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Separates`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L120)

At its start, a section leaves what carried it, or the vessel leaves a
section behind: the section, and what it leaves (0 the rest, else a section).

### field `ReDefinition.Engineer.RouteStep.Leaver`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.LeavesFrom`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Docks`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L125)

At its end, the section flying it docks with what carried it, and is refilled
from the rest's tanks where the player wants it.

### field `ReDefinition.Engineer.RouteStep.WantsRefuel`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.RefuelAfter`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Flying`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L130)

What flies it: the rest (0) and sections, by id; the sections gone for good
as it starts; the sections deployed at its end.

### field `ReDefinition.Engineer.RouteStep.Gone`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L131)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Deploys`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L132)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteStep.Problem`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L134)

What makes the step impossible as set, for the player; null where none.

### property `ReDefinition.Engineer.RouteStep.Segment`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L137)

The leg it belongs to, counted from 0.

## class `ReDefinition.Engineer.GoneSection`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L144)

A section, or the rest (0), gone for good as a step starts (StageBudget.GoneGroup).

### field `ReDefinition.Engineer.GoneSection.Section`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L148)

The section, 0 for the rest; whether it stays as a vessel of its own; whether it waited elsewhere rather than flew
with what flies.

### field `ReDefinition.Engineer.GoneSection.Stays`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Engineer.GoneSection.Waiting`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L150)

(with the comment of the run above)

## class `ReDefinition.Engineer.RouteSteps`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L164)

The steps of a route (src/Engineer/README.md). Between two destinations
come the steps the way needs, each flown by the whole vessel, one of its
sections alone, or the vessel leaving a section behind. A section alone takes the
sections that are part of it along. Where the whole vessel flies the step after
it, the section docks first. Where the vessel leaves it behind then, it docks and is
left from there. A satellite stays at its destination. A capsule leaves
everything else for good. Who flies each step is worked out first, as a
section's climb goes to the rest's own orbit only where it docks after it. Who flies a step is the
player's choice (RouteStop.By), or else Default's. A section climbs to the rest's own
orbit where the rest waits around the body it starts from and the whole vessel flies
on after it. Free of Unity, tested.

### constant `ReDefinition.Engineer.RouteSteps.Rendezvous`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L167)

Finding the rest in its orbit and docking, over the climb to that orbit.

### field `ReDefinition.Engineer.RouteSteps.SectionState.Section`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L173)

The section as the route has it.

### field `ReDefinition.Engineer.RouteSteps.SectionState.Away`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L175)

Flying on its own, rather than part of what carries it.

### field `ReDefinition.Engineer.RouteSteps.SectionState.Gone`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L177)

Left for good, and where, in words for the player; where it is while away; the last step it flew.

### field `ReDefinition.Engineer.RouteSteps.SectionState.GoneAt`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L178)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSteps.SectionState.At`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L179)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSteps.SectionState.LastStep`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L180)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSteps.Walk.Rest`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L187)

Where the rest is; each section's state, by id and in the player's order; who flew the step before.

### field `ReDefinition.Engineer.RouteSteps.Walk.Sections`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L188)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSteps.Walk.Order`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L189)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSteps.Walk.Last`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L190)

(with the comment of the run above)

### field `ReDefinition.Engineer.RouteSteps.Walk.CapsuleOut`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L192)

The capsule that has left everything else, 0 for none.

### field `ReDefinition.Engineer.RouteSteps.Walk.Index`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L196)

The step being flown, and whether a section's climb on it is followed by
its docking; null while who flies is still being worked out, when a
section that docks by itself is taken to.

### field `ReDefinition.Engineer.RouteSteps.Walk.Returns`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L197)

(with the comment of the run above)

### method `ReDefinition.Engineer.RouteSteps.Walk.Of(int)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L200)

The section's state; null for the rest (0) or an id the vessel does not have.

### method `ReDefinition.Engineer.RouteSteps.Walk.Location(int)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L207)

Where a section is: where it flew to, or wherever what carries it is.

### method `ReDefinition.Engineer.RouteSteps.Walk.Carried(int)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L220)

The section, or the rest (0), and every section still part of it.

### method `ReDefinition.Engineer.RouteSteps.Walk.Carrier(int)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L238)

The section a section is part of that flies on its own, or the rest (0).

### method `ReDefinition.Engineer.RouteSteps.Build(IList<PlannerBody>,IList<RouteStop>,IList<RouteSection>,bool)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L255)

The route's steps; with sections, walked through twice: who flies each step first, then the steps again with each
section's climb going to the rest where it docks after it.

### method `ReDefinition.Engineer.RouteSteps.Rejoins(List<RouteStep>,IList<RouteSection>,int)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L269)

Whether a section that flies step `index` docks after it. That is so when the next step of
the whole vessel, or the one that leaves it behind, comes before it flies again itself or
a capsule leaves. The steps of other sections in between wait with it.

### method `ReDefinition.Engineer.RouteSteps.Walkthrough(IList<PlannerBody>,IList<RouteStop>,IList<RouteSection>,bool,List<RouteStep>,System.Func<int,bool>)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L286)

The steps, their flyers the player's or the planner's; or, with `flown`, the
ones worked out before.

### method `ReDefinition.Engineer.RouteSteps.RolesBetween(IList<PlannerBody>,RouteStop,RouteStop)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L325)

The steps the way from one destination to the next needs.

### method `ReDefinition.Engineer.RouteSteps.Crosses(RouteStop,RouteStop)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L340)

Across to another body, or from one orbit to another around this one; a
launch straight into the destination's orbit needs no more.

### method `ReDefinition.Engineer.RouteSteps.Splits(IList<PlannerBody>,RouteStop,RouteStop)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L347)

The way across has a burn that leaves and one that arrives, so that it can be
two steps: not straight into the air, not down into it by aerobraking.

### method `ReDefinition.Engineer.RouteSteps.Available(Walk,Flyer)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L364)

Who the vessel has to fly a step: the whole vessel, or a section it has.

### method `ReDefinition.Engineer.RouteSteps.Default(IList<PlannerBody>,Walk,StepRole,RouteStop,RouteStop,bool)`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L375)

Who flies a step the player left to the planner. The capsule flies once it has left.
The capsule flies a landing on parachutes on the last destination, where what carries it
is in the air already. A lander flies a landing short of the route's end. From a surface,
whoever stands on it flies. Across to another body, the whole vessel flies where a lander
that docks waits in an orbit of the body the rest is at. Otherwise whoever flew the step
before flies it.

### method `ReDefinition.Engineer.RouteSteps.Usable(Walk,Flyer)`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L418)

Still there to fly: the whole vessel, or a section not left for good.

### method `ReDefinition.Engineer.RouteSteps.OnSurface(RouteStop,RouteStop)`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L426)

Whether `at` stands on the surface of the body the step starts from.

### method `ReDefinition.Engineer.RouteSteps.Fly(IList<PlannerBody>,Walk,int,StepRole,Flyer,RouteStop,RouteStop,bool)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L433)

The step as `flyer` flies it: a section leaving or left behind as it starts, the sections away docking as the whole
vessel flies on, where it goes and its burns; and the walk moved on with it.

### method `ReDefinition.Engineer.RouteSteps.Nothing(RouteStep,Walk,string,RouteStop,int,Flyer)`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L518)

A step that cannot be flown: no burns, and why.

### method `ReDefinition.Engineer.RouteSteps.LeaveBehind(IList<PlannerBody>,Walk,RouteStep,int)`

[line 529](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L529)

The vessel flies on without a section, which stays where it is for good, with
the sections part of it.

### method `ReDefinition.Engineer.RouteSteps.LeaveForCapsule(IList<PlannerBody>,Walk,RouteStep,SectionState)`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L554)

The capsule leaves everything else for good: what carried it is dropped, what
waits elsewhere stays there.

### method `ReDefinition.Engineer.RouteSteps.Returns(Walk,SectionState)`

[line 574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L574)

Back where the rest waits, to dock: in its orbit, or in another orbit of the
same body.

### method `ReDefinition.Engineer.RouteSteps.Dock(IList<PlannerBody>,Walk,SectionState)`

[line 581](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L581)

A section docks with the rest at the end of its last step: the burn to the
rest's orbit where it ended in another one, and the rendezvous.

### method `ReDefinition.Engineer.RouteSteps.DeployAt(IList<PlannerBody>,Walk,RouteStep,int)`

[line 601](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L601)

Satellites that stay at this destination stay there, whether carried there or
flown there themselves, with the sections part of them; a lander part of one
leaves it there to fly on its own.

### method `ReDefinition.Engineer.RouteSteps.Target(IList<PlannerBody>,Walk,StepRole,RouteStop,RouteStop,Flyer)`

[line 635](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L635)

Where a step goes. It is the destination itself where the step reaches it. It is the
body's low orbit, or the rest's own orbit where a section climbs to it to dock
after. It is into the air for a landing on parachutes straight from the way across.
It is a point on the way across, where the player splits it.

### method `ReDefinition.Engineer.RouteSteps.Across(IList<PlannerBody>,RouteStop)`

[line 658](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L658)

Where the way across ends: the destination's orbit, its air, or its low
orbit before a landing.

### method `ReDefinition.Engineer.RouteSteps.LowOrbit(IList<PlannerBody>,int)`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L670)

The body's low orbit, as a stop.

### method `ReDefinition.Engineer.RouteSteps.Meets(RouteStop,RouteStop)`

[line 676](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L676)

Both in orbits of the same body: the one can reach the other.

### method `ReDefinition.Engineer.RouteSteps.SamePlace(RouteStop,RouteStop)`

[line 682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L682)

Whether two stops are one place: the same body and kind, and for orbits altitudes within a tenth or a kilometre.

### method `ReDefinition.Engineer.RouteSteps.Lower(string)`

[line 689](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L689)

The section's name as it reads inside a sentence, its first letter small; "section" for none.

### method `ReDefinition.Engineer.RouteSteps.At(IList<PlannerBody>,RouteStop)`

[line 695](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L695)

"on the Mun", "in Kerbin orbit", "in Kerbin's atmosphere".

### method `ReDefinition.Engineer.RouteSteps.Place(IList<PlannerBody>,RouteStop)`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L704)

"Mun surface", "Kerbin orbit", "Kerbin's atmosphere": a body named with its
article, as KSP names the Mun, without it.

## class `ReDefinition.Engineer.RouteSteps.SectionState`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L170)

Where one section is and what became of it, as the steps are walked through.

## class `ReDefinition.Engineer.RouteSteps.Walk`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/RouteSteps.cs#L184)

The rest and the sections as the steps are walked through, one destination after the other.

