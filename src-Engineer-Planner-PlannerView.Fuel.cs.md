# src/Engineer/Planner/PlannerView.Fuel.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L9)

The planner's fuel plan: its rows, and the heading's summary.

### constant `ReDefinition.Engineer.PlannerView.MaxFuelSteps`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L19)

The fuel plan: every step of the route in its order, with who flies it, what
it needs with the margin, and what what flies it has left once it is over, in
red what it lacks. A step opens to the stages it has with fuel as it starts,
each with what it gives there, what it keeps after, its thrust against the
weight it pushes, and whether it is used there and dropped after it. A stage
gone before a step, dropped or burnt out, is no longer among its stages.

### constant `ReDefinition.Engineer.PlannerView.MaxStepStages`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L20)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.FuelNeeds`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L21)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.FuelLeft`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.StageGives`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L23)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.StageKeeps`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.StageTwr`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L25)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerView.UseButton`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.fuelSwatches`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.fuelOpen`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L29)

The steps open, by destination and role.

### field `ReDefinition.Engineer.PlannerView.fuelShown`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L30)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerView.FuelRows`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L33)

The fuel plan's rows: the columns' names, each step's rows, and how many steps more than it shows.

### method `ReDefinition.Engineer.PlannerView.DimLabel(string,float)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L51)

A label in the dim colour, for a column's name.

### method `ReDefinition.Engineer.PlannerView.FuelStepShown(int)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L57)

Whether the fuel plan shows the step: open, or every row asked for by the dashboard, and the plan worked out.

### method `ReDefinition.Engineer.PlannerView.FuelKey(int)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L63)

The step's key in fuelOpen: its destination and role, kept as steps come and go before it.

### method `ReDefinition.Engineer.PlannerView.FuelIsOpen(int)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L69)

Whether the step's stages are shown: opened by the player, or every row asked for.

### method `ReDefinition.Engineer.PlannerView.ToggleFuel(int)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L75)

Opens the step's stages, or folds them.

### method `ReDefinition.Engineer.PlannerView.FuelStage(int,int)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L86)

A stage row of an open step; null for none, and for every row of a closed
one, so that its texts are not written.

### method `ReDefinition.Engineer.PlannerView.FuelStageCount(int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L93)

How many stages what flies the step has with fuel as it starts.

### method `ReDefinition.Engineer.PlannerView.FuelStepRows(int)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L101)

A step's row, its stages' names, and a row per stage while it is open. The
columns are those of the steps above: where it goes under a step's place, who
flies it under who flies, the button to open it where "..." is.

### constant `ReDefinition.Engineer.PlannerView.MaxFuelLines`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L162)

The most lines under an open step: its burns, the margin, a refill and what stays there.

### method `ReDefinition.Engineer.PlannerView.FuelLines(int)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L166)

The lines of an open step, as name and value: each burn, the margin, a
refill, what stays there.

### field `ReDefinition.Engineer.PlannerView.NoLines`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L188)

No lines, for a step that is not open.

### method `ReDefinition.Engineer.PlannerView.FuelLineName(int,int)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L191)

The name of the open step's line; empty where it has fewer.

### method `ReDefinition.Engineer.PlannerView.FuelLineValue(int,int)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L198)

The value of the open step's line; empty where it has fewer.

### method `ReDefinition.Engineer.PlannerView.FuelWarning(int,int)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L205)

The open step's warning on that line; empty where it has fewer.

### method `ReDefinition.Engineer.PlannerView.FuelStageRow(int,int)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L215)

A stage of an open step. The row holds its swatch in the stage's colour, what it gives here,
and what it keeps after or held as it was dropped. It holds its thrust against the weight at
the body of a launch or a landing. Use and Drop come after, where a stop's cross
ends.

### method `ReDefinition.Engineer.PlannerView.AirStage(int)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L252)

Whether the stage is the air-breathing engines' row, which cannot be kept or dropped.

### method `ReDefinition.Engineer.PlannerView.Burnable(int,int)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L260)

Use is lit where the stage can burn on the step: not kept for later, nor behind
a stage kept for later, as KSP fires the stages in order.

### method `ReDefinition.Engineer.PlannerView.FuelPlace(int)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L274)

"To Mun orbit".
Where the step goes, while the fuel plan shows it.

### method `ReDefinition.Engineer.PlannerView.FuelFlyer(int)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L280)

Who flies the step, while the fuel plan shows it.

### method `ReDefinition.Engineer.PlannerView.StepName(int)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L286)

"To Mun orbit", and who flies it, for the fuel plan and the thrust section.

### method `ReDefinition.Engineer.PlannerView.StepFlyer(int)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L292)

Who flies the step, dim.

### method `ReDefinition.Engineer.PlannerView.FuelNeedsText(int)`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L298)

What the step needs, with the margin, while the fuel plan shows it.

### method `ReDefinition.Engineer.PlannerView.FuelLeftText(int)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L305)

What is left once the step is over, green; in red what the step lacks, or
what stands in its way.

### method `ReDefinition.Engineer.PlannerView.StageGivesText(int,int)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L314)

What the stage gives the step, in its colour; a dim 0 for none.

### method `ReDefinition.Engineer.PlannerView.StageKeepsText(int,int)`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L323)

What the stage keeps after the step; in orange what it held as it was dropped.

### method `ReDefinition.Engineer.PlannerView.StageTwrText(int,int)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L337)

The stage's thrust against the weight it pushes as it starts its part of the
step, at the surface of the body it lifts off from or lands on. The text is red below what
that needs on the stage that lifts off or sets down, the first of a launch and
the last of a landing, as the warnings have it. It gives nothing for a stage the step
does not burn, or away from surfaces.

### field `ReDefinition.Engineer.PlannerView.stageLabels`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L358)

"S4", or "S4+3" for stages that burn together at lift-off (ClampedLaunch).

### method `ReDefinition.Engineer.PlannerView.StageLabel(int)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L361)

The stage's name: its label where it has one ("Air", "S4+3"), else "S" and its number.

### method `ReDefinition.Engineer.PlannerView.ColouredStage(int)`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L368)

"S3" in the colour of its stage, bold; empty for no stage.

### method `ReDefinition.Engineer.PlannerView.UpdateSwatches`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L375)

Each open stage row's swatch in the colour of its stage.

### method `ReDefinition.Engineer.PlannerView.FuelSummary`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Fuel.cs#L391)

"Enough fuel for every step", or the steps short of fuel.

