# src/Engineer/Planner/PlannerView.Sections.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs)

### class `ReDefinition.Engineer.PlannerView`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L12)

The planner's sections (docs/player/planner.md): the parts of the vessel the
player adds as a capsule, a lander or a satellite, and the capsule of a crewed
vessel and the one satellite of an uncrewed one that the planner adds by itself.
This part resolves them against the vessel's parts, names them, hands them to
the route and the budget, and holds what the rows ask of them.

### constant `ReDefinition.Engineer.PlannerView.MaxSections`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L15)

The most sections a plan has, the planner's found ones among them.

### class `ReDefinition.Engineer.PlannerView.LiveSection`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L18)

A section as the plan works with it now.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Plan`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L21)

The section as the plan keeps it.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Group`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L23)

Its parts, null where none are picked or the vessel does not have them.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Name`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L25)

"Lander", "Satellite 2": its kind, numbered where the plan has more than one.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Problem`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L27)

It overlaps a section before it, so it counts for nothing.

### field `ReDefinition.Engineer.PlannerView.LiveSection.DeployAt`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L29)

A satellite's destination, -1 for none; whether it docks again by itself; whether it and the rest have docking ports.

### field `ReDefinition.Engineer.PlannerView.LiveSection.Docks`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.LiveSection.CanDock`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L31)

(with the comment of the run above)

### property `ReDefinition.Engineer.PlannerView.LiveSection.Valid`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L34)

Whether it has parts and overlaps no section before it.

### field `ReDefinition.Engineer.PlannerView.parts`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L41)

The vessel's parts as last read; the groups that can be sections; the sections, valid or not, in the rows' order.

### field `ReDefinition.Engineer.PlannerView.groups`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.live`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.valid`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L45)

The valid sections, in the order of their budget groups (group i + 1).

### field `ReDefinition.Engineer.PlannerView.partGroups`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L47)

Per part, the budget group it falls in.

### field `ReDefinition.Engineer.PlannerView.detectedCapsule`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.detectedSatellite`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.detectedLander`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.foundCapsule`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L53)

The capsule, the satellite and the lander the planner finds, shown while it
finds them and kept in the plan only once the player sets something on them.

### field `ReDefinition.Engineer.PlannerView.foundSatellite`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.foundLander`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerView.detectedLogged`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L57)

What the log last said was found, so that it says it once.

### field `ReDefinition.Engineer.PlannerView.groupKeys`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L59)

The groups' keys and sizes as last read.

### method `ReDefinition.Engineer.PlannerView.Detect(List<PartFacts>)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L65)

The sections against the vessel's parts: the planner's own added where the
vessel calls for them, each with its parts, its name, and what it does.

### method `ReDefinition.Engineer.PlannerView.Found(List<PlannedSection>,SectionKind,PartGroupChoice,PlannedSection,int)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L145)

A capsule, satellite or lander the planner found is a section while it finds
it: unless the plan has one of that kind or one it overlaps, the player took
that kind away, or the list is full. It goes into the plan only once the player sets something
on it (Keep).

### method `ReDefinition.Engineer.PlannerView.Keep(PlannedSection)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L162)

The planner's own section becomes the plan's as the player sets something on
it.

### method `ReDefinition.Engineer.PlannerView.Detected(SectionKind)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L169)

The capsule, satellite or lander the planner found on the vessel; null for none.

### method `ReDefinition.Engineer.PlannerView.DeployStop(PlannedSection)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L182)

Where a satellite stays: the player's destination, or the first orbit the
route reaches before it lands or ends.

### method `ReDefinition.Engineer.PlannerView.AutoDeployStop`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L190)

The first orbit on the route that is its end or comes right before a landing; -1 for none.

### method `ReDefinition.Engineer.PlannerView.Group(string)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L199)

The group of parts by its key; null where the vessel has none such.

### method `ReDefinition.Engineer.PlannerView.GroupName(PartGroupChoice)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L205)

The group's name, or "none", for the log.

### method `ReDefinition.Engineer.PlannerView.Lower(string)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L211)

The name as it reads inside a sentence, its first letter small.

### method `ReDefinition.Engineer.PlannerView.HasSections`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L217)

Whether any section is valid.

### method `ReDefinition.Engineer.PlannerView.SectionById(int)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L223)

The section by its id; null where the plan has none such.

### method `ReDefinition.Engineer.PlannerView.RouteSections`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L231)

The valid sections as the route needs them.

### method `ReDefinition.Engineer.PlannerView.BudgetGroup(int)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L250)

A section's budget group: its place among the valid sections, plus one; 0
for the rest.

### method `ReDefinition.Engineer.PlannerView.BudgetSteps`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L259)

The route's steps as the budget takes them: what each needs, which budget groups fly it, are gone as it starts,
are refilled after it, or stay at its destination.

### method `ReDefinition.Engineer.PlannerView.Carries(System.Func<PartFacts,bool>,RouteStep)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L291)

A part of that kind on what flies a step.

### method `ReDefinition.Engineer.PlannerView.CapsuleCarries(System.Func<PartFacts,bool>)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L304)

A part of that kind on the first capsule, or on the vessel where it has none.

### method `ReDefinition.Engineer.PlannerView.FlyerName(Flyer)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L315)

"Ship", "Lander", "Without lander".

### method `ReDefinition.Engineer.PlannerView.PickFlyer(int,StepRole,DialogGUIBase)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L325)

Who can fly a step, for the list the step's button opens: the whole vessel,
each section alone, a lander left behind; or back to the planner's choice.

### method `ReDefinition.Engineer.PlannerView.FlyerChoices(int,StepRole)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L333)

The list of who can fly the step: the whole vessel, each section alone, the vessel without each lander; and the
planner's choice back where the player chose.

### method `ReDefinition.Engineer.PlannerView.FlyTooltip(SectionKind)`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L357)

What a section flying the step alone does, by its kind.

### method `ReDefinition.Engineer.PlannerView.AddFlyer(List<Choice>,int,StepRole,RouteStep,Flyer,string)`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L368)

One entry for who flies the step; picking the player's choice again keeps it.

### method `ReDefinition.Engineer.PlannerView.ChooseFlyer(int,StepRole,Flyer)`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L384)

The player's choice of who flies a step; the same choice again gives it
back to the planner.

### method `ReDefinition.Engineer.PlannerView.RowSection(int)`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L396)

The section shown in that row; null where there is none.

### method `ReDefinition.Engineer.PlannerView.SectionText(int)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L403)

"Automatic (Mk1-3 Command Pod, 4 parts)", "Mk2 Lander Can, 9 parts": the
section's button; the player's own pick bold and underlined.

### method `ReDefinition.Engineer.PlannerView.SectionLabel(int)`

[line 415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L415)

The section's name, dim, at the row's start.

### method `ReDefinition.Engineer.PlannerView.SectionWarning(int)`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L423)

What a section's line under it says: it overlaps another, or a capsule
without parachutes.

### method `ReDefinition.Engineer.PlannerView.PickSectionParts(PlannedSection,DialogGUIBase)`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L435)

The parts that can be the section, each lit on the vessel while the pointer
is on it: with a command part, a lander's with engines too; none overlapping
another section.

### method `ReDefinition.Engineer.PlannerView.PartChoices(PlannedSection)`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L443)

The groups of parts that can be the section: "Automatic" for the planner's find, then each group with a command part
(and engines for a lander) that overlaps no other section; a line that says so where none fits.

### method `ReDefinition.Engineer.PlannerView.AutomaticTooltip(SectionKind)`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L471)

What "Automatic" picks, by the section's kind.

### method `ReDefinition.Engineer.PlannerView.PartsTooltip(SectionKind)`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L482)

What the parts picked as the section do, by its kind.

### method `ReDefinition.Engineer.PlannerView.AddPart(List<Choice>,string,string,bool,Callback,PartGroupChoice)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L493)

One entry of the parts list, lighting its group on the vessel while the pointer is on it.

### method `ReDefinition.Engineer.PlannerView.SetSectionGroup(PlannedSection,string)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L503)

The section is that group of parts, and goes into the plan.

### method `ReDefinition.Engineer.PlannerView.PickNewSection(DialogGUIBase)`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L512)

The kinds of section to add, for the list the "+" opens; the new section's
parts to pick right after.

### method `ReDefinition.Engineer.PlannerView.NewSectionChoices(DialogGUIBase)`

[line 520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L520)

`button`: where the new section's parts fold out; null where they are picked
elsewhere (the dashboard), from the section's own row.

### method `ReDefinition.Engineer.PlannerView.AddKind(List<Choice>,SectionKind,string,DialogGUIBase)`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L531)

One entry of the list of kinds; the new section's parts fold out under `button` where it is given.

### method `ReDefinition.Engineer.PlannerView.RemoveSection(int)`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L546)

Takes the section away; after one the planner found, or the last of its kind, it adds none of that kind by itself.

### method `ReDefinition.Engineer.PlannerView.IsKind(int,SectionKind)`

[line 561](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L561)

Whether the row's section is valid and of that kind.

### method `ReDefinition.Engineer.PlannerView.DeployText(int)`

[line 569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L569)

"C  Kerbin orbit": where a satellite stays; the planner's choice plain, the
player's bold and underlined.

### method `ReDefinition.Engineer.PlannerView.StopText(int)`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L580)

"C  Kerbin orbit, 2,863 km".

### method `ReDefinition.Engineer.PlannerView.PickDeployStop(int,DialogGUIBase)`

[line 590](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L590)

Folds the satellite's destinations out under the button.

### method `ReDefinition.Engineer.PlannerView.DeployChoices(int)`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L597)

Where the satellite can stay: "Automatic", then every destination after the start.

### method `ReDefinition.Engineer.PlannerView.SetDeployStop(PlannedSection,int)`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerView.Sections.cs#L623)

The satellite stays at that destination, -1 for the planner's, and the section goes into the plan.

