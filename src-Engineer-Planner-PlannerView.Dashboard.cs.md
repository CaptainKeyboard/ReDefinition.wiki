# src/Engineer/Planner/PlannerView.Dashboard.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L12)

The planner as the dashboard's VAB page shows and works it (src/Dashboard/EditorTelemetry.cs).
This part gives the page what the rows show, in the texts they show it in, KSP's rich text and
all, for the page to draw as the game does. It gives the lists the buttons fold out, and makes
the same changes the buttons make, through the same handlers. Every row is read, folded in the
game or not.

### field `ReDefinition.Engineer.PlannerView.everyRow`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L16)

Set while the dashboard reads the rows: the fuel plan and the thrust part give every
step's texts, as if each were open (FuelStepShown, FuelIsOpen, ThrustAt, OpenThrust).

### field `ReDefinition.Engineer.PlannerView.snapshotVersion`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.snapshot`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L18)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.Snapshot`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L21)

What the rows show, made again only where their texts may have changed (textVersion).

### method `ReDefinition.Engineer.PlannerView.MakeSnapshot`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L39)

The rows as the page takes them: the craft, the sections, the settings, the stops with their steps, and once the
plan is worked out the summary, the route's bar, the fuel plan and the thrust part.

### method `ReDefinition.Engineer.PlannerView.StepShot(int,StepRole)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L98)

A step on the route: where it goes, who flies it, its bar on the route's scale, its
delta-v, the grey lines, its further choices and in red what blocks it.

### method `ReDefinition.Engineer.PlannerView.Share(double,UnityEngine.Color)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L128)

One piece of a bar for the page: its share of the scale and its colour.

### method `ReDefinition.Engineer.PlannerView.TotalBar`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L134)

The mission's bar as UpdateBars draws it: the stages' share, what is left, what is missing.

### method `ReDefinition.Engineer.PlannerView.FuelShot`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L155)

The fuel plan: every step with what it needs and leaves, its stages with Use and Drop
after, its burns and the margin, and what blocks it.

### method `ReDefinition.Engineer.PlannerView.ThrustShot`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L196)

The thrust part: every step that burns, with what it needs and has and how fast it
turns; its stages, its RCS, its burns, its notes and the body.

### method `ReDefinition.Engineer.PlannerView.ChoicesFor(string,int,int)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L236)

The list a button folds out, by what it is for: "body" (stop), "flyer" (leg, role),
"tanker" (leg, role), "parts" (section row), "newSection", "deploy" (section row);
empty for anything else.

### method `ReDefinition.Engineer.PlannerView.Pick(string,int,int,int,string)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L253)

The choice at `index` of that list, where it still reads `label`: the list may have
changed since the dashboard showed it.

### method `ReDefinition.Engineer.PlannerView.Change(string,string[])`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L266)

A change the dashboard asks for, as the planner's button for it makes it: the name and
its numbers. False for one it does not know.

### method `ReDefinition.Engineer.PlannerView.Int(string[],int)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L291)

The argument at `at`, rounded to a whole number; -1 where there is none.

### method `ReDefinition.Engineer.PlannerView.Number(string[],int)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L297)

The argument at `at` as a number; -1 where there is none or it is no number.

