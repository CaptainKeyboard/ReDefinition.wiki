# src/Engineer/Planner/PlannerView.Sections.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs)

## class `ReDefinition.Engineer.PlannerView`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L11)

The planner's sections (docs/player/planner.md) are parts of the vessel. The
player adds them as a capsule, a lander or a satellite. The planner adds by itself the
capsule of a crewed vessel and the one satellite of an uncrewed one.
This part resolves them against the vessel's parts, names them, hands them to
the route and the budget, and holds what the rows ask of them.

### constant `ReDefinition.Engineer.PlannerView.MaxSections`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L14)

The most sections a plan has, the planner's found ones among them.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Plan`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L20)

The section as the plan keeps it.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Group`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L22)

Its parts, null where none are picked or the vessel does not have them.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Name`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L24)

"Lander", "Satellite 2": its kind, numbered where the plan has more than one.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Problem`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L26)

It overlaps a section before it, so it counts for nothing.

### field `ReDefinition.Engineer.PlannerView.LiveSection.DeployAt`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L28)

A satellite's destination, -1 for none; whether it docks again by itself; whether it and the rest have docking ports.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Docks`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.LiveSection.CanDock`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L30)

(with the comment of the run above)

### property `ReDefinition.Engineer.PlannerView.LiveSection.Valid`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L33)

Whether it has parts and overlaps no section before it.

### field `ReDefinition.Engineer.PlannerView.parts`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L40)

The vessel's parts as last read; the groups that can be sections; the sections, valid or not, in the rows' order.

### field `ReDefinition.Engineer.PlannerView.groups`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.live`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.valid`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L44)

The valid sections, in the order of their budget groups (group i + 1).

### field `ReDefinition.Engineer.PlannerView.partGroups`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L46)

Per part, the budget group it falls in.

### field `ReDefinition.Engineer.PlannerView.detectedCapsule`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.detectedSatellite`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.detectedLander`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.foundCapsule`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L52)

The capsule, the satellite and the lander the planner finds, shown while it
finds them and kept in the plan only once the player sets something on them.

### field `ReDefinition.Engineer.PlannerView.foundSatellite`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.foundLander`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.detectedLogged`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L56)

What the log last said was found, so that it says it once.

### field `ReDefinition.Engineer.PlannerView.groupKeys`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L58)

The groups' keys and sizes as last read.

### method `ReDefinition.Engineer.PlannerView.Detect(List<PartFacts>)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L64)

The sections against the vessel's parts: the planner's own added where the
vessel calls for them, each with its parts, its name, and what it does.

### method `ReDefinition.Engineer.PlannerView.Found(List<PlannedSection>,SectionKind,PartGroupChoice,PlannedSection,int)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L144)

A capsule, satellite or lander the planner found is a section while it finds
it: unless the plan has one of that kind or one it overlaps, the player took
that kind away, or the list is full. It goes into the plan only once the player sets something
on it (Keep).

### method `ReDefinition.Engineer.PlannerView.Keep(PlannedSection)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L161)

The planner's own section becomes the plan's as the player sets something on
it.

### method `ReDefinition.Engineer.PlannerView.Detected(SectionKind)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L168)

The capsule, satellite or lander the planner found on the vessel; null for none.

### method `ReDefinition.Engineer.PlannerView.DeployStop(PlannedSection)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L181)

Where a satellite stays: the player's destination, or the first orbit the
route reaches before it lands or ends.

### method `ReDefinition.Engineer.PlannerView.AutoDeployStop`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L189)

The first orbit on the route that is its end or comes right before a landing; -1 for none.

### method `ReDefinition.Engineer.PlannerView.Group(string)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L198)

The group of parts by its key; null where the vessel has none such.

### method `ReDefinition.Engineer.PlannerView.GroupName(PartGroupChoice)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L204)

The group's name, or "none", for the log.

### method `ReDefinition.Engineer.PlannerView.Lower(string)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L210)

The name as it reads inside a sentence, its first letter small.

### method `ReDefinition.Engineer.PlannerView.HasSections`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L216)

Whether any section is valid.

### method `ReDefinition.Engineer.PlannerView.SectionById(int)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L222)

The section by its id; null where the plan has none such.

### method `ReDefinition.Engineer.PlannerView.RouteSections`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L230)

The valid sections as the route needs them.

### method `ReDefinition.Engineer.PlannerView.BudgetGroup(int)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L249)

A section's budget group: its place among the valid sections, plus one; 0
for the rest.

### method `ReDefinition.Engineer.PlannerView.BudgetSteps`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L258)

The route's steps as the budget takes them: what each needs, which budget groups fly it, are gone as it starts,
are refilled after it, or stay at its destination.

### method `ReDefinition.Engineer.PlannerView.Carries(System.Func<PartFacts,bool>,RouteStep)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L290)

A part of that kind on what flies a step.

### method `ReDefinition.Engineer.PlannerView.CapsuleCarries(System.Func<PartFacts,bool>)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L303)

A part of that kind on the first capsule, or on the vessel where it has none.

### method `ReDefinition.Engineer.PlannerView.FlyerName(Flyer)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L314)

"Ship", "Lander", "Without lander".

### method `ReDefinition.Engineer.PlannerView.PickFlyer(int,StepRole,DialogGUIBase)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L324)

Who can fly a step, for the list the step's button opens: the whole vessel,
each section alone, a lander left behind; or back to the planner's choice.

### method `ReDefinition.Engineer.PlannerView.FlyerChoices(int,StepRole)`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L332)

The list of who can fly the step: the whole vessel, each section alone, the vessel without each lander; and the
planner's choice back where the player chose.

### method `ReDefinition.Engineer.PlannerView.FlyTooltip(SectionKind)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L356)

What a section flying the step alone does, by its kind.

### method `ReDefinition.Engineer.PlannerView.AddFlyer(List<Choice>,int,StepRole,RouteStep,Flyer,string)`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L367)

One entry for who flies the step; picking the player's choice again keeps it.

### method `ReDefinition.Engineer.PlannerView.ChooseFlyer(int,StepRole,Flyer)`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L383)

The player's choice of who flies a step; the same choice again gives it
back to the planner.

### method `ReDefinition.Engineer.PlannerView.RowSection(int)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L395)

The section shown in that row; null where there is none.

### method `ReDefinition.Engineer.PlannerView.SectionText(int)`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L402)

"Automatic (Mk1-3 Command Pod, 4 parts)", "Mk2 Lander Can, 9 parts": the
section's button; the player's own pick bold and underlined.

### method `ReDefinition.Engineer.PlannerView.SectionLabel(int)`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L414)

The section's name, dim, at the row's start.

### method `ReDefinition.Engineer.PlannerView.SectionWarning(int)`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L422)

What a section's line under it says: it overlaps another, or a capsule
without parachutes.

### method `ReDefinition.Engineer.PlannerView.PickSectionParts(PlannedSection,DialogGUIBase)`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L434)

The parts that can be the section, each lit on the vessel while the pointer
is on it: with a command part, a lander's with engines too; none overlapping
another section.

### method `ReDefinition.Engineer.PlannerView.PartChoices(PlannedSection)`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L442)

The groups of parts that can be the section: "Automatic" for the planner's find, then each group with a command part
(and engines for a lander) that overlaps no other section; a line that says so where none fits.

### method `ReDefinition.Engineer.PlannerView.AutomaticTooltip(SectionKind)`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L470)

What "Automatic" picks, by the section's kind.

### method `ReDefinition.Engineer.PlannerView.PartsTooltip(SectionKind)`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L481)

What the parts picked as the section do, by its kind.

### method `ReDefinition.Engineer.PlannerView.AddPart(List<Choice>,string,string,bool,Callback,PartGroupChoice)`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L492)

One entry of the parts list, lighting its group on the vessel while the pointer is on it.

### method `ReDefinition.Engineer.PlannerView.SetSectionGroup(PlannedSection,string)`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L502)

The section is that group of parts, and goes into the plan.

### method `ReDefinition.Engineer.PlannerView.PickNewSection(DialogGUIBase)`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L511)

The kinds of section to add, for the list the "+" opens; the new section's
parts to pick right after.

### method `ReDefinition.Engineer.PlannerView.NewSectionChoices(DialogGUIBase)`

[line 519](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L519)

`button`: where the new section's parts fold out; null where they are picked
elsewhere (the dashboard), from the section's own row.

### method `ReDefinition.Engineer.PlannerView.AddKind(List<Choice>,SectionKind,string,DialogGUIBase)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L530)

One entry of the list of kinds; the new section's parts fold out under `button` where it is given.

### method `ReDefinition.Engineer.PlannerView.RemoveSection(int)`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L545)

Takes the section away; after one the planner found, or the last of its kind, it adds none of that kind by itself.

### method `ReDefinition.Engineer.PlannerView.IsKind(int,SectionKind)`

[line 560](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L560)

Whether the row's section is valid and of that kind.

### method `ReDefinition.Engineer.PlannerView.DeployText(int)`

[line 568](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L568)

"C  Kerbin orbit": where a satellite stays; the planner's choice plain, the
player's bold and underlined.

### method `ReDefinition.Engineer.PlannerView.StopText(int)`

[line 579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L579)

"C  Kerbin orbit, 2,863 km".

### method `ReDefinition.Engineer.PlannerView.PickDeployStop(int,DialogGUIBase)`

[line 589](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L589)

Folds the satellite's destinations out under the button.

### method `ReDefinition.Engineer.PlannerView.DeployChoices(int)`

[line 596](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L596)

Where the satellite can stay: "Automatic", then every destination after the start.

### method `ReDefinition.Engineer.PlannerView.SetDeployStop(PlannedSection,int)`

[line 622](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L622)

The satellite stays at that destination, -1 for the planner's, and the section goes into the plan.

## class `ReDefinition.Engineer.PlannerView.LiveSection`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L17)

A section as the plan works with it now.

