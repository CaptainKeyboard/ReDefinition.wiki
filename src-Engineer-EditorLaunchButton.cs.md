# src/Engineer/EditorLaunchButton.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs)

## class `ReDefinition.Engineer.EditorLaunchButton`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L18)

A launch button over the launch pad seen through the VAB's door, and over
the runway seen from the SPH (docs/player/planner.md). The editors' scenery
holds the space centre's pad and runway outside (VABscenery/Background/
LaunchPadMedium, the pad's model; SPHscenery/SpaceCenter/Runway; level10 and
level11, read with UnityPy). Over the pad it stands on the launch pad itself
(ksp\_pad\_launchPad, where a vessel stands at the model's origin), not on the
middle of the whole complex with its tanks, ramps and flag pole. It looks like the
space centre's own button for the pad or the runway (WorldButton, KscButtons).
It launches there as KSP's launch button does (EditorLogic.launchVessel with the
site's name), while KSP's own launch button can be pressed.

### field `ReDefinition.Engineer.EditorLaunchButton.marker`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L25)

The button in the world. The fields after it hold the pad or the runway it stands over,
the launch site's name KSP takes, and the space centre button it looks like. They hold
its place on top of what the pad or runway draws, in their own space, and how far it is
brought towards the camera. They also hold whether that place was measured from something drawn.

### field `ReDefinition.Engineer.EditorLaunchButton.place`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.site`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.look`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.middle`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.reach`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorLaunchButton.measured`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L31)

(with the comment of the run above)

### method `ReDefinition.Engineer.EditorLaunchButton.Start`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L34)

Waits for the editor and KSP's interface, then looks for the pad or the runway in the scenery for up to 15 seconds.

### method `ReDefinition.Engineer.EditorLaunchButton.Find(string,string)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L61)

The transform of that name somewhere under the scenery of that name.

### method `ReDefinition.Engineer.EditorLaunchButton.OnDestroy`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L73)

The button goes with the editor.

### method `ReDefinition.Engineer.EditorLaunchButton.LateUpdate`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L80)

Shows the button over the pad or the runway while KSP's own launch button can be pressed, and hides it otherwise.

### method `ReDefinition.Engineer.EditorLaunchButton.Over(Transform)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L105)

On the top of what the place draws: over the launch pad above the model's
origin, which is where a vessel stands; over the runway on its middle.

### method `ReDefinition.Engineer.EditorLaunchButton.Launch`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L116)

Launches as KSP's launch button does, from the site the button stands over.

