# tests/ReDefinition.Tests/PlannerTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs)

## class `ReDefinition.Tests.PlannerTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L10)

The planner's route (RoutePlanner) against the stock system's known
delta-v figures, and the stage budget (StageBudget).

### constant `ReDefinition.Tests.PlannerTests.Sun, Kerbin, Mun, Minmus, Duna, Eve, Laythe, Tylo, StockJool`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L14)

The bodies' indices in Stock().

### method `ReDefinition.Tests.PlannerTests.Stock`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L17)

The stock bodies, as KSP 1.12.5 defines them.

### method `ReDefinition.Tests.PlannerTests.Orbit(int,double)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L71)

A stop in orbit of the body at that altitude in metres.

### method `ReDefinition.Tests.PlannerTests.Surface(int,bool)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L77)

A stop on the body's surface, landed on parachutes or aerobraking where `atmosphere` says so.

### method `ReDefinition.Tests.PlannerTests.Near(double,double,double,string)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L83)

Asserts the value lies within the tolerance of what was expected, naming both where it does not.

### method `ReDefinition.Tests.PlannerTests.LaunchesMatchTheStockMapWithinAFewPerCent`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L90)

The launches to low orbit from six bodies match the stock delta-v map within 4 %.

### method `ReDefinition.Tests.PlannerTests.KerbinOrbitToMunOrbitIsAboutEightSixtyAndThreeTen`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L103)

From Kerbin's 80 km orbit to the Mun's 14 km one the transfer is about 856 m/s and the capture 310.

### method `ReDefinition.Tests.PlannerTests.KerbinOrbitToDunaOrbitLeavesAndCapturesAcrossTheSun`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L113)

From Kerbin's orbit to Duna's the ejection and the capture match the stock figures of 1072 and 616 m/s.

### method `ReDefinition.Tests.PlannerTests.AerobrakingLeavesOnlyTheCircularisation`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L123)

Aerobraking at Duna leaves only a small burn to circularise.

### method `ReDefinition.Tests.PlannerTests.FromAMoonHomeTheBurnLeavesTheMoonAndTheCaptureIsAtThePlanet`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L135)

From a moon home the burn leaves the moon and the capture is at the planet: the Mun's 856 and 310 the
other way round.

### method `ReDefinition.Tests.PlannerTests.FromTheMunToDunaTheBurnLeavesBothTheMunAndKerbin`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L146)

Leaving the Mun for Duna takes more than leaving the Mun alone and less than going down to Kerbin's
orbit first.

### method `ReDefinition.Tests.PlannerTests.SurfaceToSurfaceHasALaunchAndALanding`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L162)

From Kerbin's surface to the Mun's a leg is the launch, the transfer, the capture and the landing, near
the stock map's sum.

### method `ReDefinition.Tests.PlannerTests.ParachutesOnKerbinNeedNothingAndOnDunaAPoweredEnd`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L173)

A landing on parachutes needs no burn on Kerbin and a powered end on Duna's thin air.

### method `ReDefinition.Tests.PlannerTests.APlaneChangeIsAddedOnlyWhenWanted`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L184)

A plane change is added to a leg between bodies of different inclination only when the route asks for
one, and costs more.

### method `ReDefinition.Tests.PlannerTests.ARouteOfFourStopsHasThreeLegs`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L196)

A route of four stops is three legs, one between each two.

### enum member `ReDefinition.Tests.PlannerTests.LegMode.Whole`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L209)

In order: the whole vessel, the lander alone, the rest leaving the lander for good, the capsule alone.

### enum member `ReDefinition.Tests.PlannerTests.LegMode.Lander`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L210)

(with the comment of the run above)

### enum member `ReDefinition.Tests.PlannerTests.LegMode.WithoutLander`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L211)

(with the comment of the run above)

### enum member `ReDefinition.Tests.PlannerTests.LegMode.Capsule`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L212)

(with the comment of the run above)

### method `ReDefinition.Tests.PlannerTests.Allocate(IList<BudgetStage>,IList<double>,double,IList<StagePlan>,int,IList<LegMode>,IList<bool>,int)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L220)

The budget with the lander the stages numbered up to `lander` and the capsule
those up to `capsule` (VesselSplit.ByStages). Each step is flown as `modes` says.
The lander flies alone while the rest waits, and docks again with the next
step of the whole vessel. The rest leaves the lander for good. The capsule leaves
everything else, dropped where it was with the capsule, left where it waited.

### method `ReDefinition.Tests.PlannerTests.Stage(int,double,double)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L270)

A stage from KSP's figures: number, start mass and end mass (tonnes); its
delta-v follows from the exhaust velocity of 3000 m/s used throughout.

### constant `ReDefinition.Tests.PlannerTests.Exhaust`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L276)

The exhaust velocity of every stage made by Stage, in metres per second.

### method `ReDefinition.Tests.PlannerTests.Used(StageBudget.Result,int,int)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L279)

The delta-v a stage gives on a leg.

### method `ReDefinition.Tests.PlannerTests.BurningAStackThroughGivesKspsDeltaV`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L285)

Two stages burnt through give the delta-v KSP shows for them together.

### method `ReDefinition.Tests.PlannerTests.AStageCarriesOnIntoTheNextLegWithTheSameDeltaVInAll`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L297)

A stage that outlasts a leg carries on into the next, and splitting a burn over legs leaves the total as
KSP counts it.

### method `ReDefinition.Tests.PlannerTests.TheMarginIsAddedToEveryLeg`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L310)

The margin is added to every leg's need, and what the stages lack of it is the shortfall.

### method `ReDefinition.Tests.PlannerTests.Plans(int,int[][],int[][])`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L322)

Per leg: the stages saved on it; `drop` the same for the stages dropped
after it.

### method `ReDefinition.Tests.PlannerTests.ASavedStageStopsTheStepAndTheStagesAfterIt`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L337)

A stage saved on a step does not burn there, nor do the stages after it: the step comes up short, and
the next step burns the saved stage.

### method `ReDefinition.Tests.PlannerTests.ADroppedStageGoesWithWhatItHolds`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L351)

A stage dropped after a step goes with what it still holds, and the next step pushes only what is left.

### method `ReDefinition.Tests.PlannerTests.DroppingAStageDropsTheOnesKspFiresBeforeIt`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L367)

Dropping a stage drops the ones KSP fires before it as well.

### method `ReDefinition.Tests.PlannerTests.TheLastStageCannotBeDropped`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L379)

The last stage cannot be dropped: there is nothing to fly on.

### method `ReDefinition.Tests.PlannerTests.AStepListsTheStagesThatStillHoldFuel`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L392)

A step lists the stages that still hold fuel as it starts, with what each gives in it and what it has
left after.

### method `ReDefinition.Tests.PlannerTests.DroppingTheRestLeavesTheLanderToFlyAlone`

[line 405](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L405)

Dropping the rest's stage after a step leaves the lander, which pushes only itself, to fly on alone.

### method `ReDefinition.Tests.PlannerTests.Mothership`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L417)

A mothership (stage 1, 12 t of which 6 t propellant, 2 t structure
that stays) and a 4 t lander (stage 0, 2 t propellant).

### method `ReDefinition.Tests.PlannerTests.TheLanderFliesAloneAndTheRestWaits`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L424)

The lander flies its steps alone on its own stage, pushing only itself, while the rest waits, and the
mothership carries it on afterwards.

### method `ReDefinition.Tests.PlannerTests.AnEmptierLanderMakesTheMothershipGoFurther`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L438)

The lander comes back lighter by what it burnt alone, so the mothership pushes less on the way on.

### method `ReDefinition.Tests.PlannerTests.WithoutTheLanderTheRestFliesLighterAndTheLanderStaysBehind`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L453)

With the rest flying on without the lander, the lander stays behind with its stages, and the rest is
lighter by its four tonnes.

### method `ReDefinition.Tests.PlannerTests.WhatIsLeftIsWhatTheStagesStillGiveFromWhereTheRouteEnds`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L468)

What is left is the delta-v each stage still gives where the route ends: none of a stage burnt out, the
rest of one burning, all of one untouched.

### method `ReDefinition.Tests.PlannerTests.WithALanderThatNeverFliesAloneTheStagesGiveKspsDeltaV`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L480)

With a lander that never flies alone the stages burn through as KSP counts them, every stage's delta-v used.

### method `ReDefinition.Tests.PlannerTests.ASavedStageOfTheRestHoldsBackTheLanderToo`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L491)

A stage of the rest saved on a step holds back the lander's stages behind it too, as KSP fires them in
order; the step after the saving burns it.

### method `ReDefinition.Tests.PlannerTests.Part(int,int,double,string,bool,bool,bool,bool,Separation,int)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L503)

A part hanging under `parent` in the part tree.

### method `ReDefinition.Tests.PlannerTests.KerbalX`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L517)

The Kerbal X's shape: a pod with a parachute on top, a decoupler under it,
the upper stage, another decoupler, the booster.

### method `ReDefinition.Tests.PlannerTests.Apollo`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L532)

Apollo's shape. From the top come the command module with its parachute (0, 1), a decoupler,
and the service module with its engine and docking port (2-5). Under it is the lander
by its own docking port (6), its ascent stage (7, 8), a decoupler, and its
descent stage with legs (9-12). Then come an adapter and the transfer stage (13-15).

### method `ReDefinition.Tests.PlannerTests.SatelliteRocket`

[line 551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L551)

An uncrewed satellite on a two-stage rocket: the probe core as root with an
antenna (0, 1), a decoupler, the upper stage (3, 4), a decoupler, the booster
(6, 7), which fires first.

### method `ReDefinition.Tests.PlannerTests.ACrewedVesselsCapsuleIsItsPod`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L566)

A crewed vessel's capsule is its pod with the parachute, the decoupler under it going with the stage below.

### method `ReDefinition.Tests.PlannerTests.APodWithoutParachutesIsStillTheCapsule`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L580)

A pod without parachutes is still the capsule, marked as lacking them.

### method `ReDefinition.Tests.PlannerTests.TheLanderIsWhatItsDockingPortSeparatesWithoutTheStagesDroppedBeforeIt`

[line 593](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L593)

The lander is what its docking port separates, without the transfer stage dropped before it; the capsule
is the lightest crewed part and belongs to the rest.

### method `ReDefinition.Tests.PlannerTests.TheKerbalXsUpperStageWithItsLegsCanBeTheLander`

[line 611](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L611)

With legs on the Kerbal X's upper stage, the pod and the upper stage together can be the lander, the
capsule part of it.

### method `ReDefinition.Tests.PlannerTests.AnUncrewedVesselsOneSatelliteIsFoundByItself`

[line 627](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L627)

An uncrewed vessel's one satellite, the probe core and its antenna, is found by itself.

### method `ReDefinition.Tests.PlannerTests.TwoSatellitesAreLeftToThePlayer`

[line 640](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L640)

Two probe cores, two satellites: the planner leaves the choice to the player.

### method `ReDefinition.Tests.PlannerTests.ALanderThatFliesOnAloneClimbsToTheDestinationNotToTheRest`

[line 652](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L652)

A lander that flies on alone climbs to the next destination's orbit, not to the orbit the rest waits in.

### method `ReDefinition.Tests.PlannerTests.ALanderThatFliesOnAloneGoesHomeByItself`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L664)

A Kerbal X lander that flies on alone lands, climbs and goes home without docking, the capsule landing
on its parachutes; one that docks comes back to the rest.

### method `ReDefinition.Tests.PlannerTests.LanderOnTop(bool)`

[line 682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L682)

The pod on top with its parachute (0), a decoupler (1), the lander with a
probe core, an engine and legs (2-4), a decoupler (5), the transfer stage (6),
and a launch clamp on it (7).

### method `ReDefinition.Tests.PlannerTests.ALanderLeavesOutTheLaunchClampsAndWhatIsNoLongerJoinedToIt`

[line 696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L696)

The lander leaves out the launch clamps, known as such or not, and what is no longer joined to it.

### method `ReDefinition.Tests.PlannerTests.ADockingPortWithNothingBeyondItCutsNothingOff`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L710)

A docking port on the nose with nothing beyond it cuts nothing off; the decoupler separates the lander.

### method `ReDefinition.Tests.PlannerTests.TwoDockingPortsJoinedInTheEditorGiveTheLanderOnce`

[line 724](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L724)

Two docking ports joined in the editor give the lander once, cut at the lower port.

### method `ReDefinition.Tests.PlannerTests.ALandersDropTanksStayWithIt`

[line 734](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L734)

A lander's radial drop tanks, decoupled a stage before its legs, stay with it; the transfer stage does not.

### method `ReDefinition.Tests.PlannerTests.Step(double,int[])`

[line 749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L749)

A step of `need` flown by the groups given.

### method `ReDefinition.Tests.PlannerTests.Groups(double[],int[])`

[line 757](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L757)

A split with the groups' masses and stage number i owned by owners[i], its fuel and its drop that group's.

### method `ReDefinition.Tests.PlannerTests.AnApolloLanderFliesBetweenTheRestsStages`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L772)

The Apollo lander flies between the rest's stages: the whole vessel burns the service module, the
lander its own descent and ascent alone, then the rest takes the service module up again for home.

### method `ReDefinition.Tests.PlannerTests.EachStepSaysWhatWhatFlewItHasLeft`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L803)

Each step says what the stages that flew it have left after it.

### method `ReDefinition.Tests.PlannerTests.ARefillComesFromTheStageThePlayerNamesFirst`

[line 816](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L816)

A refill comes from the stage the player names first rather than from the one KSP would fire first.

### method `ReDefinition.Tests.PlannerTests.ASatelliteFlyingItselfKeepsWhatItHoldsAsItStays`

[line 845](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L845)

A satellite that flies its own step and stays keeps the delta-v it has left.

### method `ReDefinition.Tests.PlannerTests.TwoLandersEachBurnTheirOwnStages`

[line 863](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L863)

Two landers flying alone each burn their own stage and push only themselves.

### method `ReDefinition.Tests.PlannerTests.ADeployedSatelliteNoLongerWeighsOnWhatFliesOn`

[line 883](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L883)

A satellite deployed after a step stays with what it weighs, and the next step pushes that much less.

### method `ReDefinition.Tests.PlannerTests.APlaneChangeToAPlanetsOwnMoonIsTheMoonsTilt`

[line 900](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L900)

A plane change to Minmus, Kerbin's own tilted moon, is its tilt at the transfer's far end: a few m/s.

### method `ReDefinition.Tests.PlannerTests.AerobrakingDownToALowerOrbitCostsLessThanBurning`

[line 911](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L911)

Aerobraking from a 500 km orbit down to 80 km is a deorbit burn where it starts and a circularisation
where it ends, cheaper than burning down.

### method `ReDefinition.Tests.PlannerTests.RefuellingFillsTheLanderFromTheRestAfterItDocks`

[line 926](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L926)

A refill after the lander docks fills it back to what it held at the start, from the rest's tanks.

### method `ReDefinition.Tests.PlannerTests.Choose(RouteStop,StepRole,Flyer)`

[line 947](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L947)

The stop with the flyer the player clicked for one of its step roles.

### field `ReDefinition.Tests.PlannerTests.LanderFlies`

[line 954](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L954)

The lander as section 1, the capsule as section 2.

### field `ReDefinition.Tests.PlannerTests.CapsuleFlies`

[line 955](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L955)

(with the comment of the run above)

### field `ReDefinition.Tests.PlannerTests.WithoutLander`

[line 956](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L956)

(with the comment of the run above)

### method `ReDefinition.Tests.PlannerTests.Route(IList<PlannerBody>,IList<RouteStop>,bool,bool,bool,bool,bool)`

[line 961](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L961)

The route with a lander (section 1, docking again or flying on alone) and a
capsule (section 2, part of the lander or of the rest), as the planner hands
them to RouteSteps.

### method `ReDefinition.Tests.PlannerTests.Letter(Flyer)`

[line 975](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L975)

S the whole vessel, L section 1, C section 2, R without section 1.

### method `ReDefinition.Tests.PlannerTests.Shape(IEnumerable<RouteStep>)`

[line 984](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L984)

The steps written short, one word each: the goal's number, the role's initial, the flyer's letter, and
&lt; where the step separates, &gt; where it docks.

### constant `ReDefinition.Tests.PlannerTests.JKerbin, Jool, JLaythe, Vall, JTylo`

[line 992](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L992)

The bodies' indices in JoolSystem().

### method `ReDefinition.Tests.PlannerTests.JoolSystem`

[line 995](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L995)

The Jool system, as KSP 1.12.5 defines it.

### method `ReDefinition.Tests.PlannerTests.OneVesselToMinmusAndHomeOnItsParachutes`

[line 1027](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1027)

One vessel without a lander flies to Minmus and home, straight into Kerbin's air and down on its
parachutes.

### method `ReDefinition.Tests.PlannerTests.ASatelliteStaysInItsOrbitAndTheCapsuleComesHome`

[line 1041](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1041)

A satellite stays in its orbit while the capsule, marked as the lander, comes home alone.

### method `ReDefinition.Tests.PlannerTests.TheDunaLanderFliesHomeByItselfAndLeavesTheTransferStage`

[line 1058](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1058)

The Duna lander flies home by itself where clicked, leaving the transfer stage in orbit; without the
click it docks and the whole vessel flies home.

### method `ReDefinition.Tests.PlannerTests.FromAMunBaseALanderHopsOnMinmusAndComesBack`

[line 1080](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1080)

From a Mun base a lander hops on Minmus, docks again and the whole vessel comes back.

### method `ReDefinition.Tests.PlannerTests.AroundJoolTheLanderLandsTwiceIsRefilledAndTheCapsuleLandsAtHome`

[line 1098](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1098)

Around Jool the lander lands on Laythe and Vall, docks and is refilled after Laythe, and lands at home
with the capsule.

### method `ReDefinition.Tests.PlannerTests.ALanderThatWasLeftBehindCannotFlyOn`

[line 1128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1128)

A lander left behind cannot fly a later step: the step is reported and not flown.

### method `ReDefinition.Tests.PlannerTests.TheWholeVesselCannotGoOnWhereTheLanderIsNotWithTheRest`

[line 1145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1145)

A step clicked to the whole vessel is reported where the lander is not with the rest.

### method `ReDefinition.Tests.PlannerTests.ALandingOnParachutesFromAnOrbitGoesDownIntoTheAir`

[line 1159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1159)

A landing on parachutes from an orbit is a deorbit burn into the air: about 450 m/s from the synchronous
orbit, 40 from a low one.

### method `ReDefinition.Tests.PlannerTests.TheRestLeftBehindByTheLanderHasItsOwnMassLeft`

[line 1171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1171)

The rest the lander left behind has the delta-v of its own mass and fuel left.

### method `ReDefinition.Tests.PlannerTests.TheJoolTourWithEveryOrbitAsADestinationGivesTheSameSteps`

[line 1184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1184)

The Jool tour with every orbit between the landings listed as a destination gives the same steps.

### method `ReDefinition.Tests.PlannerTests.TheCapsuleLandsAtHomeOnItsParachutesByItself`

[line 1208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1208)

With a capsule marked and nothing clicked, the capsule leaves the vessel in Kerbin's air and lands on
its parachutes.

### method `ReDefinition.Tests.PlannerTests.NothingButTheCapsuleFliesOnceItHasLeft`

[line 1222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1222)

Once the capsule has left, a later step clicked to the whole vessel is reported.

### method `ReDefinition.Tests.PlannerTests.TheCapsuleLeavesEverythingElseWithWhatItHolds`

[line 1234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1234)

The capsule leaving everything else leaves the other stages with what they hold, landing on its
parachutes with no burn.

### method `ReDefinition.Tests.PlannerTests.FromAnOrbitTheVesselBringsTheCapsuleDownRatherThanTheCapsuleItself`

[line 1250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1250)

From a high orbit the whole vessel brings the capsule down rather than the capsule deorbiting on its own.

### method `ReDefinition.Tests.PlannerTests.TheCapsuleBurnsItsOwnStagesPushingOnlyItself`

[line 1260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1260)

The capsule burns its own stage pushing only itself, the rest left with what it holds.

### method `ReDefinition.Tests.PlannerTests.FromThePartsTheTransferStageDroppedBeforeTheLanderIsGoneForTheRest`

[line 1276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1276)

The stages of the rest dropped before the lander are gone for the rest when it flies on without the
lander.

### method `ReDefinition.Tests.PlannerTests.ASplitTransferIsTheBurnThatLeavesAndTheOneThatArrives`

[line 1294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1294)

A split transfer is two steps, the burn that leaves and the one that arrives, with the same delta-v as
the transfer in one.

### method `ReDefinition.Tests.PlannerTests.TheSatelliteCircularisesByItselfAfterTheUpperStage`

[line 1314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1314)

A satellite marked as the capsule flies the arrival of a split transfer alone, leaving the upper stage
on the way up.

### method `ReDefinition.Tests.PlannerTests.AWayStraightIntoTheAirCannotBeSplit`

[line 1331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1331)

A way straight into a planet's air cannot be split into two burns; one between orbits can.

### method `ReDefinition.Tests.PlannerTests.TheApolloCapsuleComesHomeFromTheRestAfterTheLanderIsLeft`

[line 1340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1340)

Apollo: the lander docks after the Mun, the rest leaves it for home, and the capsule leaves the rest in
Kerbin's air.

### method `ReDefinition.Tests.PlannerTests.AroundJoolTheLanderIsUsedTwiceAndLeftBeforeTheCapsuleComesHome`

[line 1361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1361)

The Jool tour with a capsule in the mothership: the lander used twice, refilled after Laythe, left
before home, and the capsule landing at home by itself.

### method `ReDefinition.Tests.PlannerTests.ASatelliteStaysAtItsDestinationAndTheRestFliesOnWithoutIt`

[line 1385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1385)

A satellite is carried to its destination, deployed there and not carried on with the rest.

### method `ReDefinition.Tests.PlannerTests.ASatelliteLeftWithTheRestIsNotCarriedToItsDestination`

[line 1406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1406)

A satellite set to stay where only the lander goes, while the rest carrying it waits in orbit, is
reported as not reaching its destination.

### method `ReDefinition.Tests.PlannerTests.ASatelliteFlyingItsOwnLastStepStaysThere`

[line 1425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1425)

A satellite that flies its own last step, the arrival of a split transfer, stays there and is not
carried home.

### method `ReDefinition.Tests.PlannerTests.ALanderInsideASatelliteLeavesItWhereTheSatelliteStays`

[line 1445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1445)

A lander carried by a satellite leaves it where the satellite stays and lands from there.

### method `ReDefinition.Tests.PlannerTests.TwoLandersLandWhereEachIsPicked`

[line 1465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1465)

Two landers each land where the player picks them, the first waiting with the rest while the second flies.

### method `ReDefinition.Tests.PlannerTests.TheStepAfterALandersClimbSaysWhetherItDocks`

[line 1490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1490)

After a lander's climb it docks where the whole vessel flies on, climbing to the rest; where it flies on
itself it climbs to its own low orbit.

### method `ReDefinition.Tests.PlannerTests.TwoLandersOneAfterTheOtherBothDockAsTheVesselFliesOn`

[line 1511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1511)

Two landers sent down one after the other both climb back to the rest and dock, and both are carried home.

### method `ReDefinition.Tests.PlannerTests.ALandingShortOfTheEndIsTheLandersByItself`

[line 1537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1537)

With a lander marked and nothing clicked, the Mun landing short of the end is the lander's, which docks
again before the whole vessel comes home.

### method `ReDefinition.Tests.PlannerTests.TheLanderIsFoundByItself`

[line 1549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1549)

The planner finds the lander by itself: Apollo's under its port, able to dock, and the Kerbal X's upper
stage with legs, which cannot.

### method `ReDefinition.Tests.PlannerTests.NoLanderWithoutLegsOrOnABooster`

[line 1572](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1572)

No lander without landing legs, nor on a radial booster that lands itself, nor with the launch stage's
engine.

### method `ReDefinition.Tests.PlannerTests.AProbeLanderUnderARelayIsTheLanderNotTheRelay`

[line 1598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1598)

A probe lander under a relay is found as the lander, the relay's core staying as the satellite.

### method `ReDefinition.Tests.PlannerTests.Firing(List<PartFacts>,int)`

[line 1623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1623)

The parts with the engine at `launch` firing first, the others after it.

### method `ReDefinition.Tests.PlannerTests.TheBurnsOfAWayToTheMunKnowTheOrbitTheyBurnIn`

[line 1632](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1632)

The burns of a way to the Mun know the orbit they burn in: the leaving burn at low Kerbin orbit, the
capture at low Mun orbit.

### method `ReDefinition.Tests.PlannerTests.ABurnTakesAsLongAsItsPropellantFlows`

[line 1647](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1647)

A burn takes as long as its propellant flows at the stage's thrust; a plane change on the way is no burn
in orbit, and a burn the propellant does not last for is short.

### method `ReDefinition.Tests.PlannerTests.ALongBurnLosesWhatPointsAwayOverItsArc`

[line 1670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1670)

A long burn loses what points away from the burn's direction over its arc. That is nothing for none, 1 - 2/pi
over half an orbit, and all past a whole one. Up to a tenth of an orbit stays under the warning.

### method `ReDefinition.Tests.PlannerTests.ALanderWithoutADockingPortCannotDock`

[line 1680](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1680)

A lander set to dock with the rest but without a docking port is reported.

### method `ReDefinition.Tests.PlannerTests.PadRows`

[line 1699](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1699)

The stock Learstar A1 as KSP's delta-v simulation gives it (Ships/VAB/Learstar
A1.craft). S4 lights the Rhino core and two Thuds on the pad (2,240 kN, Isp
336 s, 180 t of fuel). S3 fires four Kickbacks (2,680 kN, Isp 220 s, 75 t of
solid fuel) and releases the clamps. S2 drops the boosters (18.3 t).

### method `ReDefinition.Tests.PlannerTests.PadParts`

[line 1712](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1712)

The Learstar's pad as parts: the core engine lit at S4, a booster fired at S3, and a launch clamp
released at S3.

### method `ReDefinition.Tests.PlannerTests.EnginesLitOnThePadBurnWithTheBoostersThatReleaseTheClamps`

[line 1726](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1726)

The engines lit on the pad burn together with the boosters whose stage releases the clamps: one lift-off
row at both thrusts until the boosters are empty, then the core alone, labelled by the stages they join.

### method `ReDefinition.Tests.PlannerTests.AStageOnThePadThatBurnsNothingDropsNothing`

[line 1749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1749)

A stage on the pad between the core's and the boosters' that burns nothing drops out of the rows.

### method `ReDefinition.Tests.PlannerTests.ClampsStagedAfterADropLeaveTheStagesAlone`

[line 1765](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1765)

Where something is dropped between the core's stage and the clamps' release it is no lift-off, and the
stages stay as KSP gives them.

### method `ReDefinition.Tests.PlannerTests.WithoutClampsACoreTooWeakToLiftOffBurnsWithTheNextStage`

[line 1778](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1778)

Without clamps a core too weak to lift off alone burns with the next stage, as the player would fire it
at once.

### method `ReDefinition.Tests.PlannerTests.WithoutClampsACoreThatLiftsOffBurnsAlone`

[line 1790](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1790)

Without clamps a core strong enough to lift off alone burns alone: the stages stay as KSP gives them.

### method `ReDefinition.Tests.PlannerTests.SplitDropsWithTheStageBeforeTheDecoupling`

[line 1803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1803)

A stage's drop is what goes as the next stage fires: a booster decoupled at
stage 1 that burnt dry in stage 2 drops with stage 2, at its dry mass.

### method `ReDefinition.Tests.PlannerTests.TheCrewsMassStaysInTheirPod`

[line 1827](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L1827)

KSP's 6.27 t hold three kerbals' 0.27 t over the parts' 6 t: in the pod they
sit in, which comes to 1.27 t; the booster keeps its 5 t. Scaled over both,
the pod came to 1.045 t and the booster to 5.225 t.

## enum `ReDefinition.Tests.PlannerTests.LegMode`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/PlannerTests.cs#L206)

Who flies a step on the stage-number model: the whole vessel, the lander (group
1) alone, the rest without it, or the capsule (group 2) alone.

