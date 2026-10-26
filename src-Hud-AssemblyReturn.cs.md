# src/Hud/AssemblyReturn.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs)

## class `ReDefinition.Hud.AssemblyReturn`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L27)

A button on the space centre's assembly building while the vessel stands on
the ground near it (docs/player/flight-panel.md): a click, after a question,
goes back to that building. It stands on the middle of what the building
draws, and looks like the space centre's own button for it (WorldButton,
KscButtons).

Where KSP's pause menu offers a revert to the editor (CanRevert), the symbol
stands over the building the ship was built in (ShipConstruction.ShipType).
It reverts to it, in KSP's words ("Revert to Vehicle Assembly", "Revert to
Spaceplane Hangar"). Otherwise it stands over the building for where the vessel
stands, the runway's hangar, else the assembly building. It recovers the vessel
as KSP's recover button does (OnVesselRecoveryRequested: saved, the space centre
loaded, the vessel recovered there; VesselRetrieval), then opens that
editor with the vessel (AssemblyAfterRecovery). The editor gets the ship as it
was launched where that is the same ship, else its craft file by its name, else
it is empty. The symbol shows only where one of the two can be done (Wanted).

### constant `ReDefinition.Hud.AssemblyReturn.Range`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L31)

How near the building the vessel has to stand, in metres.

### field `ReDefinition.Hud.AssemblyReturn.Building.Facility`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L37)

The editor the building opens, and the building's place in the world.

### field `ReDefinition.Hud.AssemblyReturn.Building.Spot`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Hud.AssemblyReturn.vab, sph`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L42)

The two buildings, null where the space centre lacks one; the body the space centre is on; the button.

### field `ReDefinition.Hud.AssemblyReturn.home`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Hud.AssemblyReturn.marker`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L44)

(with the comment of the run above)

### method `ReDefinition.Hud.AssemblyReturn.Start`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L47)

Waits for KSP's interface and the space centre's facilities, then finds both buildings and makes the button.

### method `ReDefinition.Hud.AssemblyReturn.Find(SpaceCenterFacility,EditorFacility)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L78)

The building of that name and where it stands; null where the space centre has none such.

### method `ReDefinition.Hud.AssemblyReturn.Where(Building)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L88)

Where the building stands, for the log.

### method `ReDefinition.Hud.AssemblyReturn.OnDestroy`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L94)

The button goes with the flight scene: KSP's main canvas stays.

### method `ReDefinition.Hud.AssemblyReturn.LateUpdate`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L101)

Places the button before the building while a revert or a recovery can be done there, and hides it otherwise.

### method `ReDefinition.Hud.AssemblyReturn.Wanted(Building,bool)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L132)

Where the symbol stands now, and whether it reverts; false where it is
not to be shown. It shows only where one of the two can be done: the vessel
landed, within 3 km of the building, in flight view, on the body the space
centre is on.

### field `ReDefinition.Hud.AssemblyReturn.noted`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L154)

Why the symbol stands or not, into the log as it changes. A distance and
where it stands count as one reason each, whatever their figures.

### constant `ReDefinition.Hud.AssemblyReturn.Far`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L155)

(with the comment of the run above)

### constant `ReDefinition.Hud.AssemblyReturn.Shown`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L156)

(with the comment of the run above)

### method `ReDefinition.Hud.AssemblyReturn.Note(string)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L159)

Writes the reason to the log where it changed; false, so that Wanted can return it.

### method `ReDefinition.Hud.AssemblyReturn.CanRevert`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L173)

Whether KSP's pause menu would offer a revert to the editor the ship was built in.
That is so when the game allows it (Flight.CanLeaveToEditor), the state before the
launch is still kept (FlightDriver.CanRevertToPrelaunch) and the ship came from an
editor (ShipConstruction.ShipConfig).

### method `ReDefinition.Hud.AssemblyReturn.CanRecover(Vessel)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L181)

Whether KSP would let the vessel be recovered.

### method `ReDefinition.Hud.AssemblyReturn.Title(EditorFacility,bool)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L188)

Whole strings: the tooltip is set every frame.

### method `ReDefinition.Hud.AssemblyReturn.Ask`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L197)

Asks first: a revert loses the flight, a recovery ends it.

### method `ReDefinition.Hud.AssemblyReturn.Go(EditorFacility,bool)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L212)

Reverts to the editor, or recovers the vessel and has the editor open with it once the space centre has it.

### method `ReDefinition.Hud.AssemblyReturn.Craft(Vessel,EditorFacility)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L232)

The vessel as a craft file for the editor: the ship as it was launched,
where it is this ship, else its craft file by its name, in either
building; null for none.

## class `ReDefinition.Hud.AssemblyReturn.Building`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L34)

One assembly building: the editor it opens, and where it stands.

## class `ReDefinition.Hud.AssemblyAfterRecovery`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L264)

After a recovery from the assembly building's symbol: in the space centre,
once KSP has recovered the vessel and its report is closed
(MissionRecoveryDialog), the editor opens, with the vessel where its craft
was found.

### field `ReDefinition.Hud.AssemblyAfterRecovery.planned`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L268)

Whether a recovery from the symbol is under way, the craft file to open (null for none), and the editor to open.

### field `ReDefinition.Hud.AssemblyAfterRecovery.craft`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L269)

(with the comment of the run above)

### field `ReDefinition.Hud.AssemblyAfterRecovery.facility`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L270)

(with the comment of the run above)

### method `ReDefinition.Hud.AssemblyAfterRecovery.Plan(string,EditorFacility)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L273)

Plans the editor to open in the space centre after the recovery.

### method `ReDefinition.Hud.AssemblyAfterRecovery.Start`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L281)

Once KSP's recovery report is closed, opens the planned editor with the craft, or empty.

