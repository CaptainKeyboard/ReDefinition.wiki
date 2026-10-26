# src/Engineer/Planner/PlannerView.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L14)

The planner (docs/player/planner.md) holds a route from destination to
destination, A -&gt; B -&gt; C. It holds the steps between them with who flies each
(RouteSteps), and what each step costs. It holds which of the vessel's stages pays for
it, as KSP fires them or as the player saves or drops them on a step. This
part holds the plan and works it out. The vessel's sections are in
PlannerView.Sections.cs, the rows in PlannerView.Rows.cs.

### constant `ReDefinition.Engineer.PlannerView.SaveDelay`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L18)

Seconds after the last change the plan is saved, so that a run of clicks writes the file once; and the step the
altitude buttons take, in metres.

### constant `ReDefinition.Engineer.PlannerView.AltitudeStep`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.owner`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L22)

The planner add-on, whose readout of the vessel the plan is worked out from.

### field `ReDefinition.Engineer.PlannerView.width`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L24)

The rows' width, and the parts' boxes around them, a margin wider on each side.

### field `ReDefinition.Engineer.PlannerView.outer`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.after`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.bodies`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L29)

The system's bodies, read once; the vessel's plan; and the vessel's name the plan is kept under.

### field `ReDefinition.Engineer.PlannerView.state`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.vessel`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.reload`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L34)

KSP loaded a vessel or started a new one: its own plan comes, not the
one on screen; a new one without the sections taken away from the last.

### field `ReDefinition.Engineer.PlannerView.fresh`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.dirty`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L41)

Whether the plan is worked out again. That happens only where something it rests on changed:
the route or a setting in the planner (Changed), the vessel's plan loaded,
or the vessel as read anew. A new readout (EditorEngineer.Readout, read only where KSP
changed it) tells that, by no longer being the one last worked
out from.

### field `ReDefinition.Engineer.PlannerView.evaluated`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.saveAt`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.steps`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L48)

What the plan comes to, worked out where it changed (dirty): the steps, and
for each leg (the way from one destination to the next) and role the step
there, -1 where there is none.

### field `ReDefinition.Engineer.PlannerView.slots`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.warnings`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.budget`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.stages`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L53)

The stages with delta-v, in firing order, and all of them.

### field `ReDefinition.Engineer.PlannerView.allStages`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.highlight`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.planned`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L57)

The stages AirLaunch.Plan gave for this readout and launch.

### field `ReDefinition.Engineer.PlannerView.plannedLaunch`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.plannedLaunchId`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.plannedStages`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.plannedAir`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L61)

(with the comment of the run above)

### constructor `ReDefinition.Engineer.PlannerView.PlannerView(EditorEngineer,float)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L64)

`width`: the room the panel gives the rows' boxes.

### method `ReDefinition.Engineer.PlannerView.Finish`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L74)

Once the rows are created: symbols on the buttons, the bars' images.

### method `ReDefinition.Engineer.PlannerView.Dispose`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L80)

The planner goes with the editor: the plan saved where it waits for it, KSP's events let go.

### method `ReDefinition.Engineer.PlannerView.OnEditorLoad(ShipConstruct,KSP.UI.Screens.CraftBrowserDialog.LoadType)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L88)

A craft merged into the vessel keeps the plan.

### method `ReDefinition.Engineer.PlannerView.OnEditorRestart`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L94)

KSP started a new vessel: its plan is loaded, and the planner adds the sections it finds by itself again.

### method `ReDefinition.Engineer.PlannerView.Tick`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L104)

Every frame the planner is open, or the dashboard asks for it: loads the vessel's plan where the vessel is another,
saves it once SaveDelay has passed, and works it out again where something it rests on changed.

### constant `ReDefinition.Engineer.PlannerView.TypingLock`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L153)

The editor's keys held while an altitude is typed, by this name; and whether they are held now.

### field `ReDefinition.Engineer.PlannerView.typingLocked`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L154)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.Keep(GameObject)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L158)

Every frame while the planner is open. While an altitude is typed, the
editor's keys are held, so that the digits do not reach its shortcuts.

### field `ReDefinition.Engineer.PlannerView.inputs`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L178)

The altitude fields' inputs, looked up once they exist.

### method `ReDefinition.Engineer.PlannerView.Typing`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L181)

Whether one of the altitude fields has the keyboard.

### method `ReDefinition.Engineer.PlannerView.Flush`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L201)

The planner closes: the lists go, then the marks, since a list closing
takes its entry's marks away through the highlight.

### field `ReDefinition.Engineer.PlannerView.textVersion`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L215)

A counter that rises when something the rows show may have changed. The rows' texts, which
KSP's labels ask for in every frame they show (DialogGUILabel.Update), are worked out again
only then, and the string is kept until then. A change is the plan worked out anew, a change
of the route or a setting, or the player's click or key in the editor, which opens and folds rows.

### field `ReDefinition.Engineer.PlannerView.inputLastTick`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L216)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.CachedText.Version`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L222)

-1 until it is first made.

### field `ReDefinition.Engineer.PlannerView.CachedText.Text`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L223)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.Text(Func<string>)`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L227)

The text `make` gives, made again only where textVersion has moved on.

### method `ReDefinition.Engineer.PlannerView.Evaluate`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L243)

Works the plan out: the stages the planner budgets with, the vessel's sections, the steps, which stage pays for
which step, the thrust checks, each step's warnings, the bars and the marks on the vessel.

### method `ReDefinition.Engineer.PlannerView.LaunchGravity`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L295)

At the surface of the route's first stop, where the vessel lifts off.

### method `ReDefinition.Engineer.PlannerView.LaunchSurface`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L303)

The body the route lifts off from, where it starts on a surface; null else.

### method `ReDefinition.Engineer.PlannerView.LaunchBody`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L311)

The name of the route's first body, whose air the vessel lifts off in; null
for none picked.

### method `ReDefinition.Engineer.PlannerView.Ready`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L318)

Whether the bodies are read and the plan loaded.

### method `ReDefinition.Engineer.PlannerView.Worked`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L324)

Whether the plan is worked out for the steps there are now.

### method `ReDefinition.Engineer.PlannerView.Slot(int,StepRole)`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L330)

The index in `steps` of the leg's step in that role; -1 where it has none or the plan is not worked out.

### method `ReDefinition.Engineer.PlannerView.VesselName`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L336)

The vessel's name in the editor; "Untitled" where it has none yet.

### method `ReDefinition.Engineer.PlannerView.Changed`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L343)

The plan changed: the texts are made again, the plan is saved after SaveDelay and worked out again.

### method `ReDefinition.Engineer.PlannerView.Shown(int)`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L353)

Whether the route has a stop at `index`.

### method `ReDefinition.Engineer.PlannerView.PickedStops`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L359)

The stops up to the first whose body is not picked yet: the route so far.

### method `ReDefinition.Engineer.PlannerView.HasBody(int)`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L371)

Whether the stop at `index` has a body picked.

### method `ReDefinition.Engineer.PlannerView.Letter(int)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L377)

The stop's letter in the route: A for the first.

### method `ReDefinition.Engineer.PlannerView.BodyName(int)`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L383)

The stop's body's name, or "Destination" as a problem where none is picked.

### method `ReDefinition.Engineer.PlannerView.Kind(int)`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L391)

The stop's kind; an orbit where there is no such stop.

### method `ReDefinition.Engineer.PlannerView.HasAtmosphere(int)`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L397)

Whether the stop's body has air.

### method `ReDefinition.Engineer.PlannerView.UsesAtmosphere(int)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L403)

Whether arriving at the stop uses its body's air.

### method `ReDefinition.Engineer.PlannerView.AltitudeKm(int)`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L409)

The stop's altitude in whole kilometres, as the field shows it.

### method `ReDefinition.Engineer.PlannerView.SetAltitude(int,string)`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L416)

Typed in kilometres, kept between the lowest safe orbit and the edge of the
body's sphere of influence.

### field `ReDefinition.Engineer.PlannerView.bodyButtons`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L429)

The body buttons of the stops, for the list to fold out under.

### method `ReDefinition.Engineer.PlannerView.PickBody(int)`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L432)

Folds the list of bodies out under the stop's body button.

### method `ReDefinition.Engineer.PlannerView.BodyChoices(int)`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L439)

The bodies, each moon under its planet.

### method `ReDefinition.Engineer.PlannerView.SetBody(int,int)`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L458)

The stop goes to `body`, at its low orbit; without air, the way down does not use it.

### method `ReDefinition.Engineer.PlannerView.SetKind(int,StopKind)`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L470)

The stop becomes a surface or an orbit; an orbit with no altitude takes the body's low orbit.

### method `ReDefinition.Engineer.PlannerView.StepAltitude(int,int)`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L481)

One AltitudeStep up (1) or down (-1), kept between the low orbit and the edge of the sphere of influence.

### method `ReDefinition.Engineer.PlannerView.AutoChutes(int)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L493)

The last destination, a surface with air: home on the parachutes, where
what lands there has any, the capsule's where there is one.

### method `ReDefinition.Engineer.PlannerView.ToggleAtmosphere(int)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L503)

Arriving at the stop uses its body's air, or no longer does.

### method `ReDefinition.Engineer.PlannerView.AddStop`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L511)

A new stop where the route ends: the same body, in its low orbit.

### method `ReDefinition.Engineer.PlannerView.RemoveStop(int)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L524)

Takes the stop out of the route, keeping two at least.

### field `ReDefinition.Engineer.PlannerView.litGroup`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L540)

The part group under the pointer in a section's list, the only thing the
planner marks on the vessel; null for none.

### method `ReDefinition.Engineer.PlannerView.Mark`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L546)

Its parts lit, or the vessel unmarked. Worked out again with the plan and
as the pointer enters or leaves an entry (ShowGroup; a list closing
leaves its entry): the group by its key, as the vessel's parts are read
anew each time.

### method `ReDefinition.Engineer.PlannerView.ShowGroup(PartGroupChoice)`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L565)

The pointer onto a list's entry, or off it.

### field `ReDefinition.Engineer.PlannerView.Picked`

[line 572](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L572)

The colour of the parts a list's entry names.

### method `ReDefinition.Engineer.PlannerView.PlanOf(int)`

[line 576](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L576)

The stages the player keeps from a step, or drops after it (StagePlan, kept
on the stop the step leads to, by role).

### method `ReDefinition.Engineer.PlannerView.Saved(int,int)`

[line 582](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L582)

Whether the player saved the stage on the step.

### method `ReDefinition.Engineer.PlannerView.DropsAfter(int,int)`

[line 589](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L589)

Whether the player drops the stage after the step.

### method `ReDefinition.Engineer.PlannerView.ToggleSaved(int,int)`

[line 596](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L596)

Saves the stage on the step, or no longer does.

### method `ReDefinition.Engineer.PlannerView.ToggleDropAfter(int,int)`

[line 605](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L605)

Drops the stage after the step, or no longer does.

### method `ReDefinition.Engineer.PlannerView.Tankers(int,StepRole)`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L614)

The rest's stages that hold fuel as the step ends, for its refill.

### method `ReDefinition.Engineer.PlannerView.TankerText(int,StepRole)`

[line 622](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L622)

"from S3", "from the rest": where a refill comes from first; in orange a stage
that holds nothing then, so that the rest gives it in KSP's order.

### method `ReDefinition.Engineer.PlannerView.PickTanker(int,StepRole,DialogGUIBase)`

[line 632](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L632)

The rest's stages with fuel at that point, for the refill to come from first.

### method `ReDefinition.Engineer.PlannerView.TankerChoices(int,StepRole)`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L639)

The list a refill's first source is picked from: the rest in KSP's order, then each of the rest's stages with fuel.

### method `ReDefinition.Engineer.PlannerView.SetTanker(int,StepRole,int)`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L664)

The refill on the leg's step in that role comes first from `stage`, -1 for the rest in KSP's order.

### method `ReDefinition.Engineer.PlannerView.StepWarnings(int)`

[line 673](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L673)

What stands in the way of a step, for a line under it; empty where
nothing does.

### method `ReDefinition.Engineer.PlannerView.Chutes(RouteStop)`

[line 722](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L722)

Parachutes that leave nothing to burn: air thick enough to land on them.

### method `ReDefinition.Engineer.PlannerView.FromAfar(int)`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L730)

The landing comes in from another body: straight, or carried by the rest
just before.

### method `ReDefinition.Engineer.PlannerView.TwrAt(int,double,int,bool)`

[line 740](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L740)

The stage's thrust over the weight of `mass` at the body's surface: in vacuum,
or in the air there where it has any (StageRow.ThrustAtSurface).

### method `ReDefinition.Engineer.PlannerView.Runway(int)`

[line 754](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L754)

Lifting off on air-breathing engines with wings and wheels: along a runway,
at any TWR.

### method `ReDefinition.Engineer.PlannerView.SurfaceAir(int)`

[line 761](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L761)

The air at a body's surface, in atmospheres; 0 where it has none.

### method `ReDefinition.Engineer.PlannerView.Refuels(int,StepRole)`

[line 768](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L768)

A section refilled from the rest when it docks at the end of the step.

### method `ReDefinition.Engineer.PlannerView.ToggleRefuel(int,StepRole)`

[line 774](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L774)

The section docking at the end of the step is refilled from the rest, or no longer is.

### method `ReDefinition.Engineer.PlannerView.SplitsBurns(int)`

[line 783](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L783)

Whether the way across to the stop is two steps, the burn that leaves and the one that arrives.

### method `ReDefinition.Engineer.PlannerView.SetSplitBurns(int,bool)`

[line 789](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L789)

Splits the way across to the stop into two steps, or joins them.

### method `ReDefinition.Engineer.PlannerView.OrbitFirst(int)`

[line 797](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L797)

Whether the way down to the stop goes into an orbit first rather than straight into the air.

### method `ReDefinition.Engineer.PlannerView.SetOrbitFirst(int,bool)`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L803)

Has the way down to the stop go into an orbit first, or straight into the air.

### method `ReDefinition.Engineer.PlannerView.SetMargin(float)`

[line 811](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L811)

The margin, from the slider's per cent.

### method `ReDefinition.Engineer.PlannerView.SetPlaneChanges(bool)`

[line 820](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L820)

Plane changes count on the way across, or no longer do.

### method `ReDefinition.Engineer.PlannerView.TotalNeeded`

[line 828](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L828)

What the route's steps need, with the margin, in m/s.

### method `ReDefinition.Engineer.PlannerView.TotalHas`

[line 836](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L836)

What all stages with delta-v have in vacuum, in m/s.

## class `ReDefinition.Engineer.PlannerView.CachedText`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.cs#L219)

One row's text and the text version it was made for.

