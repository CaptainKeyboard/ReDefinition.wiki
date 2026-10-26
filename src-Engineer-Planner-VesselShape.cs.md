# src/Engineer/Planner/VesselShape.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs)

## enum `ReDefinition.Engineer.Separation`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L11)

How a part separates the vessel: a decoupler stays with the side it is
attached to; a radial decoupler and a docking port go with the side under
them in the part tree.

### enum member `ReDefinition.Engineer.Separation.None`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L14)

None: no separator; Decoupler: ModuleDecouple; Anchored: a radial decoupler (ModuleAnchoredDecoupler); DockingPort.

### enum member `ReDefinition.Engineer.Separation.Decoupler`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L15)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.Separation.Anchored`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L16)

(with the comment of the run above)

### enum member `ReDefinition.Engineer.Separation.DockingPort`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L17)

(with the comment of the run above)

## class `ReDefinition.Engineer.PartFacts`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L24)

What the planner needs to know of one part (EditorReadout). That is where it hangs in
the part tree, the stage KSP decouples it at (DeltaVPartInfo.decoupleStage, -1
for never; AttachedIn) and the one it is fired in (Part.inverseStage), what it
is, and its masses.

### field `ReDefinition.Engineer.PartFacts.Parent`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L27)

Its parent's index in the list, -1 for the root.

### field `ReDefinition.Engineer.PartFacts.DecoupleStage`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.ActivatesAt`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Command`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Engine`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Legs`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Parachute`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.HeatShield`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Lift`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L39)

A wing: a lifting surface (ModuleLiftingSurface) that is no pod or heat
shield, which carry one for their body's lift. Wheels: landing gear, not a
landing leg. With both the vessel can take off along a runway, below a TWR
of 1.

### field `ReDefinition.Engineer.PartFacts.Wheels`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Crew`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L42)

Seats for crew (Part.CrewCapacity).

### field `ReDefinition.Engineer.PartFacts.Aboard`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L44)

Kerbals in those seats as the vessel starts (ShipConstruction.ShipManifest).

### field `ReDefinition.Engineer.PartFacts.Clamp`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L46)

A launch clamp: it stays on the ground, part of nothing that flies.

### field `ReDefinition.Engineer.PartFacts.Separator`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Id`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Title`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Mass`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L51)

In tonnes: with its resources as the vessel starts, and without.

### field `ReDefinition.Engineer.PartFacts.DryMass`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.RcsThrust`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L59)

Its RCS thrusters, in four fields. RcsThrust is their thrust in vacuum in kN at their
thrust limit. RcsThrustOverIsp is that thrust over their vacuum Isp (so that thrusters
combine). RcsMix holds, per mix of propellants they burn (its names joined), per
propellant that flow's share of it by mass (StageTable.UsablePropellant). RcsResources
holds the mass of each resource that an RCS thruster switched on draws from the part, in
tonnes. Thrusters switched off count for nothing.

### field `ReDefinition.Engineer.PartFacts.RcsThrustOverIsp`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.RcsMix`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.RcsResources`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.Position`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L66)

Where it sits and how large it is, for how the vessel turns (Turning). Position is its
centre of mass, in metres in the vessel's frame (the root part's: x pitch,
y roll, z yaw). Size is the size of the box round its colliders there.

### field `ReDefinition.Engineer.PartFacts.Size`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartFacts.WheelTorque`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L70)

Its reaction wheels' torque at their authority limiter, in kN m: pitch,
roll, yaw.

### field `ReDefinition.Engineer.PartFacts.Nozzles`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L72)

Its RCS thrusters' nozzles.

### field `ReDefinition.Engineer.PartFacts.GimbalSide`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L76)

Its gimballing engines' thrust in vacuum at their thrust limit times the
sine of their gimbal range at its limiter, in kN: the side force they can
turn the vessel with while they burn.

### field `ReDefinition.Engineer.PartFacts.Fin`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L79)

A control surface (ModuleControlSurface): it steers in the air, by as much
as the air allows, which Turning does not count.

### field `ReDefinition.Engineer.PartFacts.StageFuel`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L81)

By stage number: its resources' mass as the stage starts and as it ends.

### field `ReDefinition.Engineer.PartFacts.Tag`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L83)

The part itself, for the colours on the vessel.

### method `ReDefinition.Engineer.PartFacts.AttachedIn(int)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L89)

Whether the part is on the vessel as stage `stage` burns; -1: as the vessel
starts. As KSP's DeltaVStageInfo.GetStageMass counts a stage: of the parts
decoupled at its number or never, less those it drops as it fires
(decoupleStage equal to its number).

### method `ReDefinition.Engineer.PartFacts.AttachedIn(int,int)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L95)

As above, from the stage it decouples at: on until the stage that drops it fires.

## class `ReDefinition.Engineer.PartGroupChoice`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L103)

A part of the vessel that can fly apart from the rest: the parts on one side of a
decoupler or docking port that are still attached when it separates.

### field `ReDefinition.Engineer.PartGroupChoice.Key`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L106)

The separator's id and the side, kept in the plan.

### field `ReDefinition.Engineer.PartGroupChoice.Name`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.Members`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.Mass`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.Engine`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.Legs`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.Command`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.Crewed`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L114)

A command part with seats for crew.

### field `ReDefinition.Engineer.PartGroupChoice.Parachute`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartGroupChoice.DockingPort`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L116)

(with the comment of the run above)

## class `ReDefinition.Engineer.VesselShape`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L127)

The sections of the vessel as parts of it (src/Engineer/README.md). Each
decoupler and docking port cuts the part tree in two, and each side is a choice. A choice
leaves out the launch clamps and the parts KSP stages away before its command part, its legs
and its parachutes (unless its own engines still carry them). Of what is left it keeps
only the parts still joined to its command part. The planner finds a crewed
vessel's capsule, an uncrewed vessel's one satellite and a lander by itself;
the rest is the player's pick. Sections lie inside one another or apart, and the vessel
falls into the rest and the sections by them (Split). Free of Unity, tested.

### method `ReDefinition.Engineer.VesselShape.Candidates(IList<PartFacts>)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L130)

Every side of every decoupler and docking port the player can pick as a section, trimmed as above, each side once.

### method `ReDefinition.Engineer.VesselShape.Runway(IList<PartFacts>)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L156)

Wings and landing gear: the vessel takes off along a runway.

### method `ReDefinition.Engineer.VesselShape.Crewed(IList<PartFacts>)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L168)

The vessel has seats for crew in a command part.

### method `ReDefinition.Engineer.VesselShape.AutoCapsule(IList<PartGroupChoice>)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L178)

A crewed vessel's capsule: the lightest choice with a crewed command part and
parachutes, else the lightest crewed one, so that a crewed lander without them
is not taken for it.

### method `ReDefinition.Engineer.VesselShape.AutoSatellite(IList<PartFacts>,IList<PartGroupChoice>)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L190)

An uncrewed vessel's satellite: of the choices with a command part and no
landing legs that leave the launch stage's engines behind, the one inside
no other, where there is exactly one such.

### method `ReDefinition.Engineer.VesselShape.AutoLander(IList<PartFacts>,IList<PartGroupChoice>,PartGroupChoice,PartGroupChoice)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L205)

Finds the lander: the lightest choice with a command part, an engine and landing
legs. Its engines do not fire with the launch stage, so that no booster with
legs that lands by itself is taken for it. It lies inside the capsule or the
satellite or apart from them, and is not one of them.

### method `ReDefinition.Engineer.VesselShape.CanDock(IList<PartFacts>,PartGroupChoice)`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L218)

A lander can dock again: a docking port among its parts, and one among the
vessel's others.

### method `ReDefinition.Engineer.VesselShape.FirstFiring(IList<PartFacts>)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L232)

The stage KSP fires the first engines in.

### method `ReDefinition.Engineer.VesselShape.Launches(IList<PartFacts>,PartGroupChoice,int)`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L241)

An engine of the choice fires with the launch stage.

### method `ReDefinition.Engineer.VesselShape.Fits(PartGroupChoice,PartGroupChoice)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L249)

Two sections inside one another or apart; not overlapping.

### method `ReDefinition.Engineer.VesselShape.Parent(IList<PartGroupChoice>,int)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L258)

The section a section is part of: the smallest other one holding all its
parts; -1 for the rest.

### method `ReDefinition.Engineer.VesselShape.Split(IList<BudgetStage>,IList<PartFacts>,IList<PartGroupChoice>)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L279)

Shares the vessel's stages out over the rest (group 0) and the sections
(group i + 1 for sections[i]). Each part goes in the smallest section holding it,
and a stage goes by the parts it fires, burns and drops. The groups'
masses are scaled to KSP's own mass of the whole vessel, launch clamps left out as KSP
leaves them. KSP's mass holds more than the parts': the crew's, with what they carry
(ShipConstruct.GetShipMass: the crew's count times
PhysicsGlobals.KerbalCrewMass, their inventory and its resources;
decompiled). It goes to the parts they sit in, by head, not over
every group with the scale.

### method `ReDefinition.Engineer.VesselShape.Largest(double[])`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L350)

The group with the most, or null where every group has none.

### method `ReDefinition.Engineer.VesselShape.Trim(IList<PartFacts>,HashSet<int>)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L361)

A side less its launch clamps and the parts KSP stages away before the ones
that make it what it is: its command parts, landing legs and parachutes. What
its own engines still carry when they fire stays: a lander's drop tanks.

### method `ReDefinition.Engineer.VesselShape.Joined(IList<PartFacts>,List<int>[],HashSet<int>)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L377)

Of a trimmed side, the parts still joined in the part tree to its heaviest
command part, or else to its heaviest part: what is cut off by the parts
taken out does not fly with it.

### method `ReDefinition.Engineer.VesselShape.Add(List<PartGroupChoice>,Dictionary<string,PartGroupChoice>,IList<PartFacts>,HashSet<int>,PartFacts,string)`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L396)

The same parts cut off by several separators are one choice; a docking port
among them lets it come back, whatever the parts' order.

### method `ReDefinition.Engineer.VesselShape.Rank(PartFacts)`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L427)

What names a group: a command part before an engine before anything else.

### method `ReDefinition.Engineer.VesselShape.Children(IList<PartFacts>)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L433)

Per part, the indices of its children in the part tree.

### method `ReDefinition.Engineer.VesselShape.Subtree(List<int>[],int)`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/VesselShape.cs#L443)

The part and every part under it in the tree.

