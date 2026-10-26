# src/Engineer/Planner/StageBudget.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs)

## class `ReDefinition.Engineer.BudgetStage`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L9)

One stage as KSP's delta-v simulation gives it (DeltaVStageInfo): the mass
when it starts and ends burning, and its delta-v in vacuum. A solid stage burns
out once lit (StageRow.Solid).

### field `ReDefinition.Engineer.BudgetStage.Number`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L12)

KSP's stage number; the mass as it starts and ends burning, in tonnes; its delta-v in vacuum; whether it is solid.

### field `ReDefinition.Engineer.BudgetStage.StartMass`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStage.EndMass`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStage.DeltaV`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStage.Solid`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStage.FirstStepOnly`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L19)

Burns on the route's first step only (the air-breathing engines' part of
the launch); what it has not burnt by then counts no more.

## class `ReDefinition.Engineer.StagePlan`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L27)

The player's choices for the stages of one leg, by stage number: kept for a
later leg, or dropped once the leg is over. The player can save a stage on a step:
the step stops before it, and before the stages after it, since KSP cannot fire
those first. The player can drop a stage after a step: at the step's end it goes
with what it still holds, and so do the stages KSP fires before it on what flies the step.

### field `ReDefinition.Engineer.StagePlan.Save`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L30)

The stages saved on the leg, and those dropped once it is over.

### field `ReDefinition.Engineer.StagePlan.DropAfter`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L31)

(with the comment of the run above)

### property `ReDefinition.Engineer.StagePlan.Empty`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L34)

Whether the player chose nothing for the leg.

### method `ReDefinition.Engineer.StagePlan.Copy`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L40)

A copy to change without changing this plan.

## class `ReDefinition.Engineer.VesselSplit`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L55)

How the vessel's mass and stages fall into groups (StageBudget): group 0 the
rest, each other group a section of the vessel (PlannerState.Sections) less the
sections inside it. Per stage, by its number: the group whose parts it fires,
and how the propellant it burns and the mass KSP drops after it share out over
the groups. Built from the parts (VesselShape.Split), or from stage numbers
(ByStages).

### field `ReDefinition.Engineer.VesselSplit.Mass`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L58)

Per group, in tonnes, as the vessel starts.

### field `ReDefinition.Engineer.VesselSplit.Fuel`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L60)

By stage number, per group; shares, summed to one by StageBudget.

### field `ReDefinition.Engineer.VesselSplit.Drop`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Engineer.VesselSplit.Owner`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Engineer.VesselSplit.RestStaysForLander`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L66)

What KSP drops as the whole vessel starts the stages of a group that flies
alone later is the rest itself, and stays while that group is to come back
(ByStages). From the parts, it is what KSP drops there, and goes.

### constructor `ReDefinition.Engineer.VesselSplit.VesselSplit(int)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L69)

Every group's mass zero; at least one group.

### property `ReDefinition.Engineer.VesselSplit.Groups`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L75)

How many groups: the rest and the sections.

### method `ReDefinition.Engineer.VesselSplit.Unit(int)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L81)

Shares that give everything to the group, held within the groups there are.

### method `ReDefinition.Engineer.VesselSplit.ByStages(IList<BudgetStage>,int,int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L93)

The stage-number model, where the vessel has no parts to go by: group 1 the
lander, the stages numbered up to `lander` less the capsule's; group 2 the
capsule, those up to `capsule`; -1 for none. A lander needs something to
leave behind, and something to be; a capsule inside the lander, or with no
lander.

### method `ReDefinition.Engineer.VesselSplit.First(List<BudgetStage>,int)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L120)

Where in `order`, highest number first, the stages numbered up to `top` begin; the count for none or for -1.

## class `ReDefinition.Engineer.GoneGroup`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L132)

A group gone for good as a step starts. It stays where it is as a vessel of its
own (a lander left behind), or is only parts that fall away. Either it was with what
flies, so that what it held goes with it, or it waited elsewhere.

### field `ReDefinition.Engineer.GoneGroup.Group`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L135)

The group; whether it stays as a vessel of its own; whether it waited elsewhere rather than flew with what flies.

### field `ReDefinition.Engineer.GoneGroup.Stays`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Engineer.GoneGroup.Waiting`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L137)

(with the comment of the run above)

## class `ReDefinition.Engineer.BudgetStep`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L143)

One step as the budget sees it. It holds what the step needs with no margin and the groups that
fly it. It holds the groups gone for good as it starts, the group refilled from the rest
once it is over, and the groups left at its destination once it is over.

### field `ReDefinition.Engineer.BudgetStep.Need`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L147)

The delta-v the step needs with no margin; per group, whether it flies the step; the groups gone for good as it
starts; the group refilled from the rest once it is over, -1 for none.

### field `ReDefinition.Engineer.BudgetStep.Side`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStep.Gone`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStep.RefuelGroup`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L150)

(with the comment of the run above)

### field `ReDefinition.Engineer.BudgetStep.RefuelFrom`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L152)

The stage of the rest that refuels it first, by its number; -1 for KSP's order.

### field `ReDefinition.Engineer.BudgetStep.Deploy`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L154)

The groups left at the step's destination once it is over.

## class `ReDefinition.Engineer.StageBudget`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L173)

Which of the vessel's stages pays for which step of the route
(src/Engineer/README.md). Worked out on the mass the stages push, so
that a stage burning over several steps, or a lander that lands, returns and
is carried on to the next body, counts with what it weighs at that moment.

Each stage burns its propellant (start mass less end mass) at the exhaust
velocity its delta-v gives (Tsiolkovsky backwards). The vessel falls into the
rest and its sections (VesselSplit); each stage belongs to the group whose parts
it fires. What flies a step burns its own groups' stages in KSP's order, the
highest number first, until empty; then what KSP drops before its next stage
fires goes. A group gone for good takes its stages with what they hold; a group
deployed stays at the step's destination with what it weighs.

After a step marked for it, a group, docked again, is refilled from the rest:
each of its stages up to what it held at the start, from the rest's stages in
KSP's order. Free of Unity, tested.

### field `ReDefinition.Engineer.StageBudget.StageUse.Stage`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L179)

The stage's number, the step, and the delta-v the stage gives to it.

### field `ReDefinition.Engineer.StageBudget.StageUse.Leg`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L180)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.StageUse.DeltaV`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L181)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.StageUse.Mass`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L184)

What the stage pushes as it starts this part of the step, and as it ends
it, in tonnes.

### field `ReDefinition.Engineer.StageBudget.StageUse.EndMass`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L185)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.StepStage.Stage`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L192)

The stage, by KSP's number.

### field `ReDefinition.Engineer.StageBudget.StepStage.Given`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L195)

What it gives to the step, and what it still gives once the step is
over, or what it held where it was dropped then.

### field `ReDefinition.Engineer.StageBudget.StepStage.LeftAfter`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L196)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.StepStage.Dropped`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L197)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.StepStage.CanDrop`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L199)

A stage follows it on what flies the step, so that it can be dropped.

### field `ReDefinition.Engineer.StageBudget.Result.Uses`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L206)

Every burn of every stage on every step, in the order they happen.

### field `ReDefinition.Engineer.StageBudget.Result.Needed`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L208)

Per step: what it needs with the margin, and what no stage covers.

### field `ReDefinition.Engineer.StageBudget.Result.Short`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L209)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Result.Stages`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L212)

Per step: the stages what flies it has with propellant as it starts,
in KSP's order.

### field `ReDefinition.Engineer.StageBudget.Result.Left`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L215)

Per stage, by its number, as delta-v: what it has at the end of the
route, or what it held when it was dropped or left behind.

### field `ReDefinition.Engineer.StageBudget.Result.Dropped`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L216)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Result.LeftBehind`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L217)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Result.GoneAfter`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L220)

Per stage dropped or left behind: the last step it was part of, -1 for
none.

### field `ReDefinition.Engineer.StageBudget.Result.Refuelled`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L223)

Per step: the propellant moved into a docked group after it, and the mass
deployed after it, in tonnes.

### field `ReDefinition.Engineer.StageBudget.Result.Payload`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L224)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Result.LeftAfter`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L226)

Per step: the delta-v what flew it still has once it is over.

### field `ReDefinition.Engineer.StageBudget.Result.Tankers`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L229)

Per step: the rest's stages that still hold propellant as it ends, by their
numbers, for a refill to come from.

### property `ReDefinition.Engineer.StageBudget.Result.TotalShort`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L232)

The delta-v no stage covers over the whole route.

### property `ReDefinition.Engineer.StageBudget.Result.TotalLeft`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L243)

The delta-v all stages still have at the route's end, or held where they were dropped or left behind.

### constant `ReDefinition.Engineer.StageBudget.Tiny`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L255)

Less than this, in tonnes, counts as none.

### method `ReDefinition.Engineer.StageBudget.Allocate(IList<BudgetStage>,IList<BudgetStep>,double,IList<StagePlan>,VesselSplit)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L260)

`steps`: what each step needs and who flies it; `margin`: 0.1 for ten per
cent more; `plans`: per step, the stages saved on it and dropped after it;
`split`: the rest and the sections.

### field `ReDefinition.Engineer.StageBudget.Run.order`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L273)

The stages in KSP's order, highest number first, and the player's plans per step. Then come the
stages' and the groups' counts. Per stage and group, in tonnes, come the propellant held now, what it
held as the vessel started, and the mass KSP drops after the stage. Per stage come its exhaust
velocity, whether it is solid, whether it burns on the first step only, and the group whose parts it fires.

### field `ReDefinition.Engineer.StageBudget.Run.plans`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L274)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.count`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L275)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.groups`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L276)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.fuel`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L277)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.capacity`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L278)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.drop`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L279)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.exhaust`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L280)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.solid`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L281)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.firstOnly`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L282)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.owner`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L283)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.done`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L285)

Fired past: what flies no longer comes back to it.

### field `ReDefinition.Engineer.StageBudget.Run.mass`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L287)

Per group: what it weighs now, in tonnes, and whether it is still with the vessel.

### field `ReDefinition.Engineer.StageBudget.Run.alive`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L288)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.stayed`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L290)

By stage number: what a deployed stage still gives as it stays.

### field `ReDefinition.Engineer.StageBudget.Run.lastFlown`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L292)

Per group, the last step it flew, -1 for none.

### field `ReDefinition.Engineer.StageBudget.Run.restStaysForLander`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L294)

From the split (VesselSplit.RestStaysForLander); and the route's steps.

### field `ReDefinition.Engineer.StageBudget.Run.steps`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L295)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.leg`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L297)

The step worked out now, and what flies it.

### field `ReDefinition.Engineer.StageBudget.Run.flying`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L298)

(with the comment of the run above)

### field `ReDefinition.Engineer.StageBudget.Run.result`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L299)

(with the comment of the run above)

### constructor `ReDefinition.Engineer.StageBudget.Run.Run(IList<BudgetStage>,IList<StagePlan>,VesselSplit)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L303)

Each stage's propellant (start less end mass), exhaust velocity and drop, shared out over the groups by the split;
without a split, the stage-number model with no lander and no capsule.

### method `ReDefinition.Engineer.StageBudget.Run.Shares(VesselSplit,Dictionary<int,double[]>,int,int)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L361)

A stage's shares over the groups from the split's table, summed to one; everything to `fallback` where the table
has none.

### method `ReDefinition.Engineer.StageBudget.Run.Allocate(IList<BudgetStep>,double)`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L375)

Works the route through step by step: the groups gone as it starts, the burn, a refill, the drops after it and the
groups deployed.

### method `ReDefinition.Engineer.StageBudget.Run.Expire`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L422)

A stage for the first step only is done once that step is over: what it
did not burn stays as dead weight, what KSP drops after it goes.

### method `ReDefinition.Engineer.StageBudget.Run.Everything`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L438)

Every group still with the vessel.

### method `ReDefinition.Engineer.StageBudget.Run.MassOf(bool[])`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L448)

What the side's groups weigh now, in tonnes.

### method `ReDefinition.Engineer.StageBudget.Run.FuelOf(int,bool[])`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L457)

The propellant the stage holds now in the side's groups, in tonnes.

### method `ReDefinition.Engineer.StageBudget.Run.NextOf(bool[],int)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L466)

The side's stage KSP fires next, from `after` on; -1 for none.

### method `ReDefinition.Engineer.StageBudget.Run.FirstOf(bool[])`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L474)

The side's stage KSP fires first; -1 for none.

### method `ReDefinition.Engineer.StageBudget.Run.AloneAhead(int)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L480)

A later step flies the group without the rest: it comes back to it.

### method `ReDefinition.Engineer.StageBudget.Run.PlanOf(int)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L493)

The player's plan for that step; null where there is none.

### method `ReDefinition.Engineer.StageBudget.Run.Saved(int)`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L499)

Whether the player saved the stage on the step worked out now.

### method `ReDefinition.Engineer.StageBudget.Run.Burn(bool[],double)`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L506)

True where a stage saved on this step stopped the burn.

### method `ReDefinition.Engineer.StageBudget.Run.BurnOne(int,bool[],double)`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L526)

Burns the stage for what the step still needs, or all it has where it is solid or holds less, on the mass the
side pushes, and records the burn.

### method `ReDefinition.Engineer.StageBudget.Run.Pass(int,int,bool[],bool)`

[line 550](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L550)

The next stage fires: what KSP drops after `at` goes from the side. In the
stage-number model, the rest's part of it stays where another group's
stages come next and that group flies alone later, as it returns to it.

### method `ReDefinition.Engineer.StageBudget.Run.DeltaV(int,double,double)`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L565)

The delta-v the stage gives burning `available` tonnes with `pushed` tonnes in all (Tsiolkovsky); 0 where it
has nothing or no exhaust velocity.

### method `ReDefinition.Engineer.StageBudget.Run.Present(bool[])`

[line 574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L574)

The stages of what flies the step that still hold propellant.

### method `ReDefinition.Engineer.StageBudget.Run.Close(List<StepStage>)`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L584)

Once the step is over: what each of its stages gave and still gives.

### method `ReDefinition.Engineer.StageBudget.Run.DropAfter(List<StepStage>,bool[])`

[line 600](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L600)

The stages the player drops after this step, with those KSP fires before
them on what flies it.

### method `ReDefinition.Engineer.StageBudget.Run.Jettison(int,bool[])`

[line 625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L625)

The stage goes with what it still holds, recorded as the delta-v that was.

### method `ReDefinition.Engineer.StageBudget.Run.Refuel(int,int)`

[line 641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L641)

A docked group filled up from the rest's tanks, as far as they hold it: the
stage the player names first, then the others in KSP's order.

### method `ReDefinition.Engineer.StageBudget.Run.Leave(GoneGroup)`

[line 677](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L677)

A group gone for good as the step starts: its stages go with what they
hold. What stays is left behind, the stages it owns with it; what was with
what flew is dropped with the delta-v it held.

### method `ReDefinition.Engineer.StageBudget.Run.Deploy(int)`

[line 702](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L702)

A group left at the step's destination, with what it weighs.

### method `ReDefinition.Engineer.StageBudget.Run.Single(int)`

[line 729](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L729)

A side of that group alone.

### method `ReDefinition.Engineer.StageBudget.Run.Finish`

[line 740](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L740)

What each stage still has, burning on in order from where the route
ends. A stage already burnt out has nothing.

### method `ReDefinition.Engineer.StageBudget.Run.Remaining`

[line 749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L749)

What each stage still there gives, burning on in order from here: what
flies, and what waits elsewhere, each on its own.

### method `ReDefinition.Engineer.StageBudget.Run.SideLeft(bool[])`

[line 765](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L765)

What the side still gives, burning on in order.

### method `ReDefinition.Engineer.StageBudget.Run.BurnOn(Dictionary<int,double>,bool[])`

[line 775](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L775)

Into `left`: the delta-v each of the side's stages still gives, burning on in KSP's order with what each drops.

## class `ReDefinition.Engineer.StageBudget.StageUse`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L176)

One stage's part in one step.

## class `ReDefinition.Engineer.StageBudget.StepStage`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L189)

A stage of what flies a step, with propellant as the step starts.

## class `ReDefinition.Engineer.StageBudget.Result`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L203)

What the budget works out for the route.

## class `ReDefinition.Engineer.StageBudget.Run`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/StageBudget.cs#L267)

One working-out of the budget, holding what each stage and group has as the route goes on.

