# src/Dashboard/KscTelemetry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs)

### class `ReDefinition.Dashboard.KscTelemetry`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L14)

What the dashboard's Space Center page shows and does: the buildings, the vessels to fly, the
alarms, the active contracts and the crew; entering a building, flying a vessel and warping to an
alarm, each as KSP's own button there does it. The lists are read at most once a second, and only
at the Space Center; times go out as UT, for the page to count down from g.ut.

### constant `ReDefinition.Dashboard.KscTelemetry.ListsEvery`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L17)

The lists are read again after this many seconds.

### constant `ReDefinition.Dashboard.KscTelemetry.AlarmsShown`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L19)

The alarms shown: the next ones.

### field `ReDefinition.Dashboard.KscTelemetry.listsRead`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L22)

When the lists were last read (Time.realtimeSinceStartup), and each list as JSON then.

### field `ReDefinition.Dashboard.KscTelemetry.buildings, vessels, alarms, contracts, crew`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L23)

(with the comment of the run above)

### property `ReDefinition.Dashboard.KscTelemetry.AtSpaceCenter`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L26)

Whether the Space Center scene of a game is open: the lists and actions work there only.

### method `ReDefinition.Dashboard.KscTelemetry.Buildings`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L32)

k.buildings: the buildings (ReadBuildings), at the Space Center only.

### method `ReDefinition.Dashboard.KscTelemetry.Vessels`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L34)

k.vessels: the vessels to fly (ReadVessels), at the Space Center only.

### method `ReDefinition.Dashboard.KscTelemetry.Alarms`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L36)

k.alarms: the next alarms (ReadAlarms), at the Space Center only.

### method `ReDefinition.Dashboard.KscTelemetry.Contracts`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L38)

k.contracts: the active contracts (ReadContracts), at the Space Center only.

### method `ReDefinition.Dashboard.KscTelemetry.Crew`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L40)

k.crew: the crew counted by status (ReadCrew), at the Space Center only.

### method `ReDefinition.Dashboard.KscTelemetry.Lists`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L43)

Reads all lists again where ListsEvery has passed; false away from the Space Center.

### method `ReDefinition.Dashboard.KscTelemetry.Raw(object)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L58)

A list written as JSON once, so that every client's update between two readings reuses the text.

### method `ReDefinition.Dashboard.KscTelemetry.ReadBuildings`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L65)

Each building by its facility (SpaceCenterFacility's names: VehicleAssemblyBuilding, LaunchPad,
...), its level and its last, and whether it stands; the flag pole is no building to enter.

### method `ReDefinition.Dashboard.KscTelemetry.FacilityName(string,string)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L84)

"SpaceCenter/LaunchPad" is the launch pad's facility; a building without one goes by its own name.

### method `ReDefinition.Dashboard.KscTelemetry.Flyable(VesselType)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L92)

The vessels listed: no debris, flags or space objects.

### method `ReDefinition.Dashboard.KscTelemetry.Flyable(Vessel)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L99)

And of those what the Tracking Station lets fly: the program's own (DiscoveryInfo Owned).

### method `ReDefinition.Dashboard.KscTelemetry.ReadVessels`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L106)

The vessels that can be flown, by name: id (for k.fly), name, type, situation, body and launch time.

### method `ReDefinition.Dashboard.KscTelemetry.ReadAlarms`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L128)

The next AlarmsShown alarms of KSP's alarm clock still to come, the soonest first: id (for k.warpTo),
title, vessel and UT.

### method `ReDefinition.Dashboard.KscTelemetry.ReadContracts`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L152)

The active contracts, the nearest deadline first, those without one last: title, deadline (UT) and
the funds, science and reputation their completion pays.

### method `ReDefinition.Dashboard.KscTelemetry.ReadCrew`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L174)

The roster's kerbals counted as available, assigned, and lost (every other status: dead, missing).

### method `ReDefinition.Dashboard.KscTelemetry.Enter(string[])`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L191)

k.enter[facility]: as a click on the building, with KSP's own word where it is closed or
locked; not while one of KSP's dialogs at the Space Center holds the buildings.

### method `ReDefinition.Dashboard.KscTelemetry.Fly(string[])`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L213)

k.fly[id]: as the Tracking Station's Fly, the game saved and the vessel's flight started. Saving
builds the saved vessels afresh from FlightGlobals (Game.Updated), so the vessel's place among
them is looked up after it.

### method `ReDefinition.Dashboard.KscTelemetry.WarpTo(string[])`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L234)

k.warpTo[alarm]: time warp to the alarm, as KSP warps to a maneuver node.

### method `ReDefinition.Dashboard.KscTelemetry.LogLine(string)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/KscTelemetry.cs#L244)

A line in KSP.log under the dashboard's tag.

