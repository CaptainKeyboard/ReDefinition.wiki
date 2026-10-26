# src/Flight/SpaceCentreButtons.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs)

### class `ReDefinition.Flight.SpaceCentreButtons`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L24)

Buttons over the space centre's other buildings while the vessel stands on its
launch site and has not moved yet (Vessel.Situations.PRELAUNCH), beside the
assembly building's (AssemblyReturn), each where that one stands: the middle
of the building's hall, before its front (FacilitySpot). A click, after a
question, leaves the flight as KSP's pause menu does -- the game saved, the
vessel left where it stands (PauseMenu.saveAndExit, decompiled) -- for the
tracking station, or for the space centre with that building opened, as a
click on it there opens it (SpaceCenterBuilding.OnLeftClick, which shows a
damaged building's menu instead). Only where the game allows it
(GameParameters.Flight.CanLeaveToTrackingStation and CanLeaveToSpaceCenter,
SpaceCenter.CanGoInTrackingStation) and the game can be saved now
(FlightGlobals.ClearToSave). In flight view only: not on the map, nor from
inside the vessel (WorldButton.FromInside).

### constant `ReDefinition.Flight.SpaceCentreButtons.Range`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L28)

How near a building the vessel has to stand, in metres.

### class `ReDefinition.Flight.SpaceCentreButtons.Facility`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L31)

One of the space centre's other buildings and its button.

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.Name`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L35)

As in Wanted: its name, what the button says, the space centre's button it looks like, and its short name;
whether it is the tracking station; where it stands; its button.

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.Title`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.Look`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.Short`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.TrackingStation`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.Spot`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Flight.SpaceCentreButtons.Facility.Button`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Flight.SpaceCentreButtons.Wanted`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L46)

PSystemSetup's names for them, what the button says, the space centre's
button for it (KscButtons), and its short name where that is not loaded.

### field `ReDefinition.Flight.SpaceCentreButtons.facilities`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L56)

The buildings the space centre has, with their buttons; the body the space centre is on.

### field `ReDefinition.Flight.SpaceCentreButtons.home`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L57)

(with the comment of the run above)

### method `ReDefinition.Flight.SpaceCentreButtons.Start`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L60)

Waits for KSP's interface and the space centre's facilities, then makes a button for each building found.

### method `ReDefinition.Flight.SpaceCentreButtons.OnDestroy`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L87)

The buttons go with the flight scene.

### method `ReDefinition.Flight.SpaceCentreButtons.LateUpdate`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L94)

Each building's button before its front while the vessel waits on its launch site near it, and hidden otherwise.

### method `ReDefinition.Flight.SpaceCentreButtons.Allowed(Facility)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L117)

Whether the game lets the flight be left for that building.

### method `ReDefinition.Flight.SpaceCentreButtons.Ask(Facility)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L128)

Asks first: the flight is left, the game saved.

### method `ReDefinition.Flight.SpaceCentreButtons.Go(Facility)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L137)

As the pause menu leaves the flight where the game can be saved
(PauseMenu.saveAndExit).

### class `ReDefinition.Flight.SpaceCentreEntry`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L156)

After a button over a building of the space centre: in the space centre, the
building opened as a click on it there opens it.

### field `ReDefinition.Flight.SpaceCentreEntry.planned`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L160)

The facility to open once the space centre stands; null for none.

### method `ReDefinition.Flight.SpaceCentreEntry.Plan(string)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L163)

Plans the facility to open in the space centre.

### method `ReDefinition.Flight.SpaceCentreEntry.Start`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L169)

Waits for the planned building and the scene's interface, then opens the building as a click on it would.

### method `ReDefinition.Flight.SpaceCentreEntry.Find(string)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/SpaceCentreButtons.cs#L194)

The space centre's building for the facility; null where there is none.

