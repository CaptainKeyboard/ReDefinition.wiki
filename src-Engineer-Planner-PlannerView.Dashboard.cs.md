# src/Engineer/Planner/PlannerView.Dashboard.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs)

### class `ReDefinition.Engineer.PlannerView`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L11)

The planner as the dashboard's VAB page shows and works it (src/Dashboard/EditorTelemetry.cs):
what its rows show, in the texts they show it in, KSP's rich text and all, for the page to
draw as the game does; the lists its buttons fold out; and the same changes its buttons make,
through the same handlers. Every row is read, folded in the game or not.

### field `ReDefinition.Engineer.PlannerView.everyRow`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L15)

Set while the dashboard reads the rows: the fuel plan and the thrust part give every
step's texts, as if each were open (FuelStepShown, FuelIsOpen, ThrustAt, OpenThrust).

### field `ReDefinition.Engineer.PlannerView.snapshotVersion`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.snapshot`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L17)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.Snapshot`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L20)

What the rows show, made again only where their texts may have changed (textVersion).

### method `ReDefinition.Engineer.PlannerView.MakeSnapshot`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L38)

The rows as the page takes them: the craft, the sections, the settings, the stops with their steps, and once the
plan is worked out the summary, the route's bar, the fuel plan and the thrust part.

### method `ReDefinition.Engineer.PlannerView.StepShot(int,StepRole)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L97)

A step on the route: where it goes, who flies it, its bar on the route's scale, its
delta-v, the grey lines, its further choices and in red what blocks it.

### method `ReDefinition.Engineer.PlannerView.Share(double,UnityEngine.Color)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L127)

One piece of a bar for the page: its share of the scale and its colour.

### method `ReDefinition.Engineer.PlannerView.TotalBar`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L133)

The mission's bar as UpdateBars draws it: the stages' share, what is left, what is missing.

### method `ReDefinition.Engineer.PlannerView.FuelShot`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L154)

The fuel plan: every step with what it needs and leaves, its stages with Use and Drop
after, its burns and the margin, and what blocks it.

### method `ReDefinition.Engineer.PlannerView.ThrustShot`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L195)

The thrust part: every step that burns, with what it needs and has and how fast it
turns; its stages, its RCS, its burns, its notes and the body.

### method `ReDefinition.Engineer.PlannerView.ChoicesFor(string,int,int)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L235)

The list a button folds out, by what it is for: "body" (stop), "flyer" (leg, role),
"tanker" (leg, role), "parts" (section row), "newSection", "deploy" (section row);
empty for anything else.

### method `ReDefinition.Engineer.PlannerView.Pick(string,int,int,int,string)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L252)

The choice at `index` of that list, where it still reads `label`: the list may have
changed since the dashboard showed it.

### method `ReDefinition.Engineer.PlannerView.Change(string,string[])`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L265)

A change the dashboard asks for, as the planner's button for it makes it: the name and
its numbers. False for one it does not know.

### method `ReDefinition.Engineer.PlannerView.Int(string[],int)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L290)

The argument at `at`, rounded to a whole number; -1 where there is none.

### method `ReDefinition.Engineer.PlannerView.Number(string[],int)`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Dashboard.cs#L296)

The argument at `at` as a number; -1 where there is none or it is no number.

