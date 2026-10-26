# src/Flight/AssemblyReturn.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs)

### class `ReDefinition.Flight.AssemblyReturn`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L34)

A button on the space centre's assembly building while the vessel stands on
the ground near it (docs/player/flight-panel.md): a click, after a question,
goes back to that building. It stands on the middle of what the building
draws, and looks like the space centre's own button for it (WorldButton,
KscButtons).

Where KSP's pause menu offers a revert to the editor -- the game allows it
(Flight.CanLeaveToEditor), the state before the launch is still kept
(FlightDriver.CanRevertToPrelaunch) and the ship came from an editor
(ShipConstruction.ShipConfig) -- the symbol stands over the building it was
built in (ShipConstruction.ShipType) and reverts to it, in KSP's words
("Revert to Vehicle Assembly", "Revert to Spaceplane Hangar"). Otherwise it
stands over the building for where the vessel stands -- the runway's
hangar, else the assembly building -- and recovers the vessel as KSP's
recover button does (OnVesselRecoveryRequested: saved, the space centre
loaded, the vessel recovered there; VesselRetrieval), then opens that
editor with the vessel (AssemblyAfterRecovery): the ship as it was launched
where that is the same ship, else its craft file by its name, else an empty
editor. It shows only where one of the two can be done: the vessel landed,
within 3 km of the building, in flight view, on the body the space centre is
on.

### constant `ReDefinition.Flight.AssemblyReturn.Range`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L38)

How near the building the vessel has to stand, in metres.

### class `ReDefinition.Flight.AssemblyReturn.Building`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L41)

One assembly building: the editor it opens, and where it stands.

### field `ReDefinition.Flight.AssemblyReturn.Building.Facility`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L44)

The editor the building opens, and the building's place in the world.

### field `ReDefinition.Flight.AssemblyReturn.Building.Spot`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Flight.AssemblyReturn.vab, sph`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L49)

The two buildings, null where the space centre lacks one; the body the space centre is on; the button.

### field `ReDefinition.Flight.AssemblyReturn.home`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Flight.AssemblyReturn.marker`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L51)

(with the comment of the run above)

### method `ReDefinition.Flight.AssemblyReturn.Start`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L54)

Waits for KSP's interface and the space centre's facilities, then finds both buildings and makes the button.

### method `ReDefinition.Flight.AssemblyReturn.Find(SpaceCenterFacility,EditorFacility)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L85)

The building of that name and where it stands; null where the space centre has none such.

### method `ReDefinition.Flight.AssemblyReturn.Where(Building)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L95)

Where the building stands, for the log.

### method `ReDefinition.Flight.AssemblyReturn.OnDestroy`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L101)

The button goes with the flight scene: KSP's main canvas stays.

### method `ReDefinition.Flight.AssemblyReturn.LateUpdate`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L108)

Places the button before the building while a revert or a recovery can be done there, and hides it otherwise.

### method `ReDefinition.Flight.AssemblyReturn.Wanted(Building,bool)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L137)

Where the symbol stands now, and whether it reverts; false where it is
not to be shown.

### field `ReDefinition.Flight.AssemblyReturn.noted`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L159)

Why the symbol stands or not, into the log as it changes. A distance and
where it stands count as one reason each, whatever their figures.

### constant `ReDefinition.Flight.AssemblyReturn.Far`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L160)

(with the comment of the run above)

### constant `ReDefinition.Flight.AssemblyReturn.Shown`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L161)

(with the comment of the run above)

### method `ReDefinition.Flight.AssemblyReturn.Note(string)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L164)

Writes the reason to the log where it changed; false, so that Wanted can return it.

### method `ReDefinition.Flight.AssemblyReturn.CanRevert`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L175)

Whether KSP's pause menu would offer a revert to the editor the ship was built in.

### method `ReDefinition.Flight.AssemblyReturn.CanRecover(Vessel)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L183)

Whether KSP would let the vessel be recovered.

### method `ReDefinition.Flight.AssemblyReturn.Title(EditorFacility,bool)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L190)

Whole strings: the tooltip is set every frame.

### method `ReDefinition.Flight.AssemblyReturn.Ask`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L199)

Asks first: a revert loses the flight, a recovery ends it.

### method `ReDefinition.Flight.AssemblyReturn.Go(EditorFacility,bool)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L214)

Reverts to the editor, or recovers the vessel and has the editor open with it once the space centre has it.

### method `ReDefinition.Flight.AssemblyReturn.Craft(Vessel,EditorFacility)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L234)

The vessel as a craft file for the editor: the ship as it was launched,
where it is this ship, else its craft file by its name, in either
building; null for none.

### class `ReDefinition.Flight.AssemblyAfterRecovery`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L266)

After a recovery from the assembly building's symbol: in the space centre,
once KSP has recovered the vessel and its report is closed
(MissionRecoveryDialog), the editor opens, with the vessel where its craft
was found.

### field `ReDefinition.Flight.AssemblyAfterRecovery.planned`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L270)

Whether a recovery from the symbol is under way, the craft file to open (null for none), and the editor to open.

### field `ReDefinition.Flight.AssemblyAfterRecovery.craft`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L271)

(with the comment of the run above)

### field `ReDefinition.Flight.AssemblyAfterRecovery.facility`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L272)

(with the comment of the run above)

### method `ReDefinition.Flight.AssemblyAfterRecovery.Plan(string,EditorFacility)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L275)

Plans the editor to open in the space centre after the recovery.

### method `ReDefinition.Flight.AssemblyAfterRecovery.Start`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/AssemblyReturn.cs#L283)

Once KSP's recovery report is closed, opens the planned editor with the craft, or empty.

