# src/Api/Internal/CameraCuts.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs)

## class `ReDefinition.Api.Internal.CameraCuts`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L21)

Jump cuts of KSP's flight camera, found by comparing the camera's state with
the previous look. AMD: set reset "to true for the first frame of the
discontinuous camera transformation". Otherwise FSR blends the old view into
the new one. Frame generation gets the same flag in the frame packet, and
otherwise interpolates between two unrelated images. SharedFrame looks when a
frame begins and again when the rig presents it.

Not on a floating origin shift: above a speed threshold KSP shifts it every
frame (FloatingOrigin, "continuous"), and a reset every frame is an upscaler
without any history. What a shift does to Unity's motion vectors:
docs/development/flow-mod-interface.md, "The floating origin".

Not detected are cuts that keep target and parent: Hullcam between two cameras
on one part without transforms of their own (hc\_booster, RoverCam), CameraTools
switching its mode or its vessel while active, and jumps inside a CameraTools
mode. Such a mod can report them (ReDefinition.Api.Frame.RequestHistoryReset).

### field `ReDefinition.Api.Internal.CameraCuts.lastTarget`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L27)

The flight camera's target at the last look. Camera mods that take the view clear the target first
with SetTargetNone: Hullcam VDS when a part camera takes over, CameraTools in SetCameraParent and
SetDeathCam. SetTargetNone is SetTarget(null, None) and leaves the camera's own pivot as its target.
The mods give the view back with SetTarget on the vessel. Both are changes of target.

### field `ReDefinition.Api.Internal.CameraCuts.lastParent`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L35)

The flight camera's parent at the last look. A new parent is a cut as well: Hullcam from one part to
the next, CameraTools switching to its death camera or stealing the camera back after KSP reverted it.
KSP sets that parent itself in FlightCamera.Start and OnVesselChange (its pivot), on every scene change
(PSystemSetup.OnSceneChange, ResetTransforms) and in the space centre (SpaceCenterCamera2). That is
before the rig exists, with a change of target, or at a scene change, where a reset belongs anyway
(all decompiled; the mods' sources).

### field `ReDefinition.Api.Internal.CameraCuts.lastIvaKerbal`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L38)

The kerbal whose IVA view the camera showed at the last look, or null outside the IVA mode.

### field `ReDefinition.Api.Internal.CameraCuts.stateKnown`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L41)

False until the first look, which finds no cut.

### property `ReDefinition.Api.Internal.CameraCuts.Target`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L45)

The flight camera's target at the last look, for the rig's camera
instrument.

### method `ReDefinition.Api.Internal.CameraCuts.Detect`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs#L55)

What changed since the last look, or null. The state is compared rather than subscribed to. KSP's
events arrive after the rig's Update, twice for one cut, when nothing cut, or not at all. The IVA
portrait buttons move the view to another kerbal without one (CameraManager.SetCameraIVA fires
OnCameraChange only when the mode changes; decompiled). A change of camera mode is handled by the
add-on, which rebuilds the rig for the new set of cameras.

