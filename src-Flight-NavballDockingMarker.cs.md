# src/Flight/NavballDockingMarker.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs)

### class `ReDefinition.Flight.NavballDockingMarker`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L19)

Where to point the nose to dock: while a docking port is the target, a marker
on the navball stands in the direction into that port, the opposite of the
way it faces (ModuleDockingNode.nodeTransform.forward). With the vessel's
nose (its control point's up) on it, the two ports face each other. KSP's
markers are pictures on quads under the navball's vector pivot, placed at
attitudeGymbal times their direction times VectorUnitScale, shown while in
front (z at least VectorUnitCutoff) and faded towards the ball's edge and top
and bottom through their material's \_Opacity (NavBall.SetVectorAlphaTint;
decompiled). This one is a copy of the target's marker (progradeWaypoint) with
a picture of its own (Icons/Navball\_Docking.png, tools/make\_icon.py), placed
and faded the same way.

### field `ReDefinition.Flight.NavballDockingMarker.OpacityId`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L23)

The markers' material property that fades them.

### field `ReDefinition.Flight.NavballDockingMarker.navBall`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L26)

The navball; the marker, once made; its own material with the picture.

### field `ReDefinition.Flight.NavballDockingMarker.marker`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Flight.NavballDockingMarker.material`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L28)

(with the comment of the run above)

### method `ReDefinition.Flight.NavballDockingMarker.Start`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L31)

Waits for the navball, then makes the marker as a hidden copy of the target's, with the docking picture.

### method `ReDefinition.Flight.NavballDockingMarker.LateUpdate`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L55)

While a docking port is the target: the marker placed and faded in the direction into the port; hidden otherwise.

### method `ReDefinition.Flight.NavballDockingMarker.Opacity(Vector3)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L74)

As KSP fades its markers: by how far they face out of the ball, and more
near its top and bottom.

### method `ReDefinition.Flight.NavballDockingMarker.OnDestroy`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballDockingMarker.cs#L85)

The marker's own material goes with the scene.

