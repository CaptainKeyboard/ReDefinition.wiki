# src/Engineer/Planner/PlannerState.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs)

## class `ReDefinition.Engineer.PlannedSection`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L12)

A section of the vessel as the player adds it: what it is for, which of the
vessel's parts it is, and for a satellite where it stays.

### field `ReDefinition.Engineer.PlannedSection.Id`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L15)

1 and up, the same for as long as the plan keeps the section.

### field `ReDefinition.Engineer.PlannedSection.Kind`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannedSection.Group`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L19)

A part group's key (PartGroupChoice.Key), Automatic for what the planner
finds, empty where none is picked yet.

### field `ReDefinition.Engineer.PlannedSection.DeployAt`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L22)

A satellite: the destination it stays at, -1 for the last orbit before the
route lands or ends.

## class `ReDefinition.Engineer.PlannerState`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L30)

One vessel's plan: its route, with who flies to each destination and the
choices for the steps before it, the stages saved or dropped on each step, the
margin, whether plane changes count, and the vessel's sections. Kept per vessel
name in GameData/ReDefinition/PluginData/planner.cfg, so that a craft brings its
plan back when it is loaded into the editor again.

### constant `ReDefinition.Engineer.PlannerState.Automatic`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L33)

The group key of a section the planner finds by itself, rather than one the player picked.

### field `ReDefinition.Engineer.PlannerState.Stops`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L37)

The route, the start first; the margin over the route's delta-v, 0.1 for ten per cent; whether plane changes count;
the sections, with the planner's found ones once kept.

### field `ReDefinition.Engineer.PlannerState.Margin`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerState.PlaneChanges`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerState.Sections`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerState.Dismissed`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L42)

The kinds the planner adds by itself that the player took away.

### field `ReDefinition.Engineer.PlannerState.nextId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerState.FoundCapsule`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L47)

The ids of the capsule, the satellite and the lander the planner finds, as
long as they are its own; the player's sections count up from 1.

### constant `ReDefinition.Engineer.PlannerState.FoundSatellite`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L48)

(with the comment of the run above)

### constant `ReDefinition.Engineer.PlannerState.FoundLander`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerState.AddSection(SectionKind,string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L52)

A new section of the player's, with the next free id below the planner's own.

### method `ReDefinition.Engineer.PlannerState.Keep(PlannedSection)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L64)

A section the planner found, kept in the plan once the player sets something
on it.

### method `ReDefinition.Engineer.PlannerState.RemoveSection(PlannedSection)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L71)

A section goes, and with the last of its kind the planner no longer adds one
by itself; the steps set to it are the planner's again.

### method `ReDefinition.Engineer.PlannerState.RemoveStop(int)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L85)

Adjusts the plan to the stop at `index` being gone (Stops.RemoveAt). The steps into the stop
after it now start elsewhere and cost what they did not, so their stages
burn as KSP fires them again. A satellite staying there stays where the
planner puts it.

### constant `ReDefinition.Engineer.PlannerState.FileName`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L97)

The file in PluginData the plans are kept in, and how many vessels' plans it keeps at most.

### constant `ReDefinition.Engineer.PlannerState.MaxPlans`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L98)

(with the comment of the run above)

### method `ReDefinition.Engineer.PlannerState.Default(PlannerBodies)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L102)

From the home body's surface, where every mission starts, to a destination
the player picks.

### method `ReDefinition.Engineer.PlannerState.Load(string,PlannerBodies)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L111)

The vessel's plan from the file; the default plan where it has none, or none that can be read.

### method `ReDefinition.Engineer.PlannerState.Save(string,PlannerBodies)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L134)

Writes the vessel's plan to the file in place of its old one, as the newest, keeping at most MaxPlans plans.

### method `ReDefinition.Engineer.PlannerState.Key(string)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L159)

The vessel's name as the file keeps it: escaped, since a config file
reads "//" as the start of a comment.

### method `ReDefinition.Engineer.PlannerState.Exists(string)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L165)

Whether the file holds a plan for the vessel.

### method `ReDefinition.Engineer.PlannerState.FlyerText(int)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L183)

Who flies a step as the file keeps it: Auto, Ship, Section 3, Without 3.

### method `ReDefinition.Engineer.PlannerState.FlyerCode(string)`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L196)

Who flies a step from the file's text: a Flyer's code, -1 for Auto or a text it does not know.

### method `ReDefinition.Engineer.PlannerState.ToNode(string,PlannerBodies)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L207)

The plan as the file keeps it: a PLAN node with its sections, its stops and their stage choices.

### method `ReDefinition.Engineer.PlannerState.AddStage(ConfigNode,StepRole,int,string)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L249)

One stage choice for one step on the way to the stop: Save or DropAfter.

### method `ReDefinition.Engineer.PlannerState.FromNode(ConfigNode,PlannerBodies)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerState.cs#L259)

The plan from its PLAN node. A stop on a body the loaded system does not have is left out, and with it the stage
choices of the stops after it and every satellite's destination.

