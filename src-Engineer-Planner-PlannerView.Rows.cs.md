# src/Engineer/Planner/PlannerView.Rows.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L17)

The planner's rows, built from KSP's dialog elements, so a UI theme reaches
them as it reaches KSP's dialogs. From the top come the vessel's sections. Next is the
route as a line of destinations, and between each two the steps that follow
from it. Each step shows a bar (its length the step's delta-v, its colours the stages that
pay for it, red what none covers). It also shows who flies it, the choices it offers, and in
red what stands in its way. Then come the fuel for the whole route, and the fuel plan,
the steps with what each needs and leaves, each opening to its stages. A chosen
option is lit in its text rather than by the skin's pressed state. A fixed
number of rows, shown as the plan needs them.

### constant `ReDefinition.Engineer.PlannerView.MaxStops`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L21)

How many stops, stages and bar pieces the fixed rows are made for; in units, the icons' size, the timeline's
column and a stop's letter.

### constant `ReDefinition.Engineer.PlannerView.MaxStages`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.MaxPieces`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L23)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Icon`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Timeline`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L25)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.LetterWidth`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L26)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Square`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L28)

Every button's height, and the size of the square ones: the cross, "..." and +.

### constant `ReDefinition.Engineer.PlannerView.RowEnd`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L30)

What a stop's and a step's rows leave free at their right end.

### constant `ReDefinition.Engineer.PlannerView.Divider`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L32)

The line between a stop's Surface and Orbit and a further choice.

### constant `ReDefinition.Engineer.PlannerView.BarHeight`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.RowHeight`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Swatch`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L36)

The fuel plan's stage rows: the swatch, the stage's name, Drop after.

### constant `ReDefinition.Engineer.PlannerView.StageName_`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.DropButton`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Place`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L40)

Where a step goes, and the room left of a bar.

### constant `ReDefinition.Engineer.PlannerView.VehicleButton`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.StepSpeed_`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.OptionLabel`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L44)

A further choice's name, so that its buttons start under who flies the step.

### constant `ReDefinition.Engineer.PlannerView.BarIndent`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.MaxWarnings`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L46)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Warning`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L47)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Problem`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L48)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Good`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L49)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.Dim`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.stepBars`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L53)

Each step's bar, by leg and role; the altitude fields, for the typing lock; the roles in the order their steps come.

### field `ReDefinition.Engineer.PlannerView.altitudeFields`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.Roles`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.more`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L57)

The steps whose further choices are open ("...").

### field `ReDefinition.Engineer.PlannerView.barFillers`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L61)

After each step's bar, the room its bar leaves, so that the figure stands in
one column: the scroll list stretches its rows under its bar, and a flexible
space would push the figure there.

### field `ReDefinition.Engineer.PlannerView.totalBar`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L62)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.Rows`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L66)

Every row of the planner, made once: the note while KSP's delta-v simulation is off, then the Craft, Route, Fuel
plan and Thrust parts, each row shown as the plan needs it.

### method `ReDefinition.Engineer.PlannerView.StockOffRow`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L102)

Over everything, while KSP's delta-v simulation does not run: the planner
takes its stages from it (EditorReadout), and without them it stays empty.

### constant `ReDefinition.Engineer.PlannerView.SectionGap`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L116)

A part of the planner as KSP's crew and cargo panels show theirs: a lighter
header bar, and under it its rows on a darker box, hidden with `shown` where
it folds; a gap before the next.

### constant `ReDefinition.Engineer.PlannerView.HeaderHeight`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L117)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.BoxMargin`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L119)

Between a box's edge and its rows, on each side.

### field `ReDefinition.Engineer.PlannerView.HeaderColour`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.BoxColour`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.vesselShown`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L124)

Whether the Craft and Route parts are open.

### field `ReDefinition.Engineer.PlannerView.routeShown`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L125)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.RouteSummary`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L128)

Folded, what the route leaves.

### field `ReDefinition.Engineer.PlannerView.headerTints`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L135)

The header bars' backgrounds, rounded at the top while their part is open and
all round while it is folded (Keep).

### method `ReDefinition.Engineer.PlannerView.Section(string,System.Func<bool>,Callback,string,System.Func<string>,IEnumerable<DialogGUIBase>)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L139)

One part of the planner: its heading, which folds it, and its rows on a darker box.

### method `ReDefinition.Engineer.PlannerView.ShapeHeaders`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L152)

Every frame: each heading's corners as its part is open or folded.

### method `ReDefinition.Engineer.PlannerView.SettingsRow`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L159)

The route's settings: the fuel margin and the plane changes.

### method `ReDefinition.Engineer.PlannerView.SectionRows(int)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L179)

The rows of one section. They show what it is in the column of a step's place, its parts
on a button from the column of who flies a step, and its cross where a stop's cross is.
Under a satellite they show where it stays, and in red what is wrong with it.

### method `ReDefinition.Engineer.PlannerView.VesselText`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L215)

"Mass 45.20 t   Fuel 33.10 t   Δv 5,230 m/s".

### method `ReDefinition.Engineer.PlannerView.AddSectionRow`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L228)

"+" to add a section, in the column of a section's name.

### constant `ReDefinition.Engineer.PlannerView.SectionName`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L240)

A section's name, then its buttons up to where a stop's cross ends.

### property `ReDefinition.Engineer.PlannerView.PartButtonWidth`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L243)

A section's parts button, from the column of who flies a step to the rows' end; 120 wide at least.

### method `ReDefinition.Engineer.PlannerView.StopRows(int)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L252)

A stop's rows: its dot, letter and body, Surface or Orbit, the use of its air and its cross; under an orbit, its
altitude.

### method `ReDefinition.Engineer.PlannerView.AddRow`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L317)

After the last stop: its dot, the next letter and "+" to add it there.

### method `ReDefinition.Engineer.PlannerView.TimelineLine(float)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L333)

The timeline's line through a row of that height.

### method `ReDefinition.Engineer.PlannerView.Choice(string,System.Func<bool>,Callback,float)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L340)

A button of KSP's skin whose text is lit while its option is chosen.

### method `ReDefinition.Engineer.PlannerView.Choice(System.Func<string>,System.Func<bool>,Callback,float)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L346)

As above, with a label that may change.

### method `ReDefinition.Engineer.PlannerView.StepBlock(int,StepRole)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L358)

A step's rows on a lighter background, right of the timeline, with a gap before
it through which the timeline runs on: one block per step between two
destinations.

### method `ReDefinition.Engineer.PlannerView.StepRows(int,StepRole)`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L379)

A step on the way from destination `leg` to the next, on one line in fixed
columns. The line shows where it goes, who flies it (a button opening the list of who can),
its bar, its delta-v and "..." for its further choices. Around it only where
there is something: a grey line where something leaves at its start or the
lander docks at its end, the further choices while "..." is open, and in red
what blocks it.

### method `ReDefinition.Engineer.PlannerView.OptionLine(int,StepRole,string,System.Func<bool>,DialogGUIBase[])`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L459)

A group of further choices, with its name, while "..." is open and it
concerns the step.

### method `ReDefinition.Engineer.PlannerView.VehicleText(int,StepRole)`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L475)

Who flies the step: green, bold and underlined where the player chose it.

### method `ReDefinition.Engineer.PlannerView.StepPlace(int,StepRole)`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L484)

"To Mun surface", "To Kerbin's air", "To Kerbin orbit".

### method `ReDefinition.Engineer.PlannerView.SeparationText(int,StepRole)`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L491)

"The lander separates in Mun orbit", "The lander is left behind on the Mun".

### method `ReDefinition.Engineer.PlannerView.DeployedText(int,StepRole)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L504)

"The satellite is deployed here": the sections deployed at the step's end.

### method `ReDefinition.Engineer.PlannerView.Docks(int,StepRole)`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L514)

Whether the section flying the step docks with the rest at its end.

### method `ReDefinition.Engineer.PlannerView.IntoTheAir(int,StepRole)`

[line 522](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L522)

The way across ends in the air, for a landing on parachutes, or would
without "Orbit first".

### method `ReDefinition.Engineer.PlannerView.HasMore(int,StepRole)`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L531)

Whether the step has further choices behind "...".

### method `ReDefinition.Engineer.PlannerView.CanSplit(int)`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L538)

The way across to the next destination has a burn that leaves and one that
arrives (RouteSteps.Splits).

### method `ReDefinition.Engineer.PlannerView.WarningText(int,StepRole,int)`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L544)

The step's warning on that line; empty where it has fewer.

### method `ReDefinition.Engineer.PlannerView.StepSpeed(int,StepRole)`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L552)

What the step needs, with the margin; in red where something stands in its way.

### method `ReDefinition.Engineer.PlannerView.SummaryRows`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L564)

Under the route: the bar of the whole route's stages, and what is left and needed.

### method `ReDefinition.Engineer.PlannerView.SummaryText`

[line 575](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L575)

"Left +1,200 m/s   Needed 4,500 m/s of 5,700 m/s"; in orange what the stages miss instead of what is left.

### constant `ReDefinition.Engineer.PlannerView.HeadingTitle`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L587)

A heading that opens and closes what is under it: the whole bar answers a
click, with its title, what is under it in short, and "+" or "-" at the right.

### constant `ReDefinition.Engineer.PlannerView.SignEdge`

[line 588](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L588)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.CollapsibleHeading(string,System.Func<bool>,Callback,string,System.Func<string>)`

[line 591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Rows.cs#L591)

A part's heading: its title, its summary where the plan is worked out, and the sign; the whole bar folds the part.

