# src/Hud/SpaceCentreButtons.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs)

## class `ReDefinition.Hud.SpaceCentreButtons`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L23)

Buttons over the space centre's other buildings while the vessel stands on its
launch site and has not moved yet (Vessel.Situations.PRELAUNCH), beside the
assembly building's (AssemblyReturn). Each stands where that one stands: the middle
of the building's hall, before its front (FacilitySpot). A click, after a
question, leaves the flight as KSP's pause menu does: the game saved, the
vessel left where it stands (PauseMenu.saveAndExit, decompiled). It goes to the
tracking station, or to the space centre with that building opened, as a
click on it there opens it (SpaceCenterBuilding.OnLeftClick, which shows a
damaged building's menu instead). The buttons show only where the game allows it
(GameParameters.Flight.CanLeaveToTrackingStation and CanLeaveToSpaceCenter,
SpaceCenter.CanGoInTrackingStation) and the game can be saved now
(FlightGlobals.ClearToSave). They show in flight view only: not on the map, nor from
inside the vessel (WorldButton.FromInside).

### constant `ReDefinition.Hud.SpaceCentreButtons.Range`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L27)

How near a building the vessel has to stand, in metres.

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.Name`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L34)

As in Wanted: its name, what the button says, the space centre's button it looks like, and its short name;
whether it is the tracking station; where it stands; its button.

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.Title`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.Look`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.Short`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.TrackingStation`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.Spot`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Hud.SpaceCentreButtons.Facility.Button`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Hud.SpaceCentreButtons.Wanted`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L45)

PSystemSetup's names for them, what the button says, the space centre's
button for it (KscButtons), and its short name where that is not loaded.

### field `ReDefinition.Hud.SpaceCentreButtons.facilities`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L55)

The buildings the space centre has, with their buttons; the body the space centre is on.

### field `ReDefinition.Hud.SpaceCentreButtons.home`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L56)

(with the comment of the run above)

### method `ReDefinition.Hud.SpaceCentreButtons.Start`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L59)

Waits for KSP's interface and the space centre's facilities, then makes a button for each building found.

### method `ReDefinition.Hud.SpaceCentreButtons.OnDestroy`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L86)

The buttons go with the flight scene.

### method `ReDefinition.Hud.SpaceCentreButtons.LateUpdate`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L93)

Each building's button before its front while the vessel waits on its launch site near it, and hidden otherwise.

### method `ReDefinition.Hud.SpaceCentreButtons.Allowed(Facility)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L116)

Whether the game lets the flight be left for that building.

### method `ReDefinition.Hud.SpaceCentreButtons.Ask(Facility)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L127)

Asks first: the flight is left, the game saved.

### method `ReDefinition.Hud.SpaceCentreButtons.Go(Facility)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L136)

As the pause menu leaves the flight where the game can be saved
(PauseMenu.saveAndExit).

## class `ReDefinition.Hud.SpaceCentreButtons.Facility`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L30)

One of the space centre's other buildings and its button.

## class `ReDefinition.Hud.SpaceCentreEntry`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L155)

After a button over a building of the space centre: in the space centre, the
building opened as a click on it there opens it.

### field `ReDefinition.Hud.SpaceCentreEntry.planned`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L159)

The facility to open once the space centre stands; null for none.

### method `ReDefinition.Hud.SpaceCentreEntry.Plan(string)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L162)

Plans the facility to open in the space centre.

### method `ReDefinition.Hud.SpaceCentreEntry.Start`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L168)

Waits for the planned building and the scene's interface, then opens the building as a click on it would.

### method `ReDefinition.Hud.SpaceCentreEntry.Find(string)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L193)

The space centre's building for the facility; null where there is none.

