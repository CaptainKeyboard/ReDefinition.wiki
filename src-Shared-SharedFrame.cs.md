# src/Shared/SharedFrame.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs)

### class `ReDefinition.Shared.SharedFrame`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L17)

The frame's state every mod may read and add to (ReDefinition.Api), set once
per frame before its first scene camera culls: whether the upscaler and frame
generation run, the render and display size, the jitter, the history reset and
the floating origin's shifts, as properties and as shader globals. The hooks
other mods register live here too; the rig calls them.
docs/development/shared-foundation.md.

### constant `ReDefinition.Shared.SharedFrame.InterfaceVersion`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L20)

The version of the interface other mods read (ApiInfo.Version), also the fourth value of \_ReDefinition\_Frame.

### class `ReDefinition.Shared.SharedFrame.Ids`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L24)

In a class of their own, initialised when the first frame begins: the state's
properties are read outside Unity too (tests), where PropertyToID cannot run.

### field `ReDefinition.Shared.SharedFrame.Ids.Frame`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L27)

The shader globals Begin sets, as ReDefinition.cginc declares them.

### field `ReDefinition.Shared.SharedFrame.Ids.RenderSize`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.Ids.DisplaySize`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.Ids.Jitter`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.Ids.OriginShift`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.resets`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L35)

Which frames reset the history; whether the camera and shift events are subscribed; the frame Begin last ran in.

### field `ReDefinition.Shared.SharedFrame.installed`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.begunFrame`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.pendingOffset`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L40)

Summed from onFloatingOriginShift until the next frame begins.

### field `ReDefinition.Shared.SharedFrame.pendingBodyOffset`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.pendingShift`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.HistoryResetHandlers`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L46)

The hooks of ReDefinition.Api: told of history resets, drawing into the motion vectors, after upscaling and
over the image, and told of profile changes. A throwing handler is removed and logged as a warning.

### field `ReDefinition.Shared.SharedFrame.MotionVectorHooks`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.AfterUpscalingHooks`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.OverlayHooks`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Shared.SharedFrame.ProfileChangedHandlers`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L54)

(with the comment of the run above)

### property `ReDefinition.Shared.SharedFrame.UpscalerActive`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L58)

Whether the upscaler reconstructs this frame, in any mode.

### property `ReDefinition.Shared.SharedFrame.FrameGenerationActive`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L60)

Whether frame generation receives this frame's inputs.

### property `ReDefinition.Shared.SharedFrame.Technique`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L62)

The upscaler's display name while it is active (UpscalerBackends.Name); null otherwise.

### property `ReDefinition.Shared.SharedFrame.RenderSize`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L64)

The size the 3D cameras render at; the screen's without a rig.

### property `ReDefinition.Shared.SharedFrame.DisplaySize`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L66)

The size of the image shown; the screen's without a rig.

### property `ReDefinition.Shared.SharedFrame.Jitter`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L68)

The jitter of this frame in pixels at render size, as the upscaler is told; zero without it.

### property `ReDefinition.Shared.SharedFrame.JitterNdc`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L70)

The same jitter in normalized device coordinates, as CameraRedirect adds it to the projection.

### property `ReDefinition.Shared.SharedFrame.ResetReason`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L73)

Why this frame resets the history for the mods (HistoryResets); null where it does not.

### property `ReDefinition.Shared.SharedFrame.RigResetReason`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L75)

Why this frame resets the upscaler and frame generation when it begins; null where it does not.

### property `ReDefinition.Shared.SharedFrame.OriginShift`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L79)

The floating origin's shifts since the frame before, summed: what moved the active vessel, the camera and
nearby objects.

### property `ReDefinition.Shared.SharedFrame.BodyShift`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L81)

The same for the bodies (offset + nonFrame), which holds the Krakensbane step as well.

### property `ReDefinition.Shared.SharedFrame.Shifted`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L83)

Whether the floating origin shifted since the frame before.

### field `ReDefinition.Shared.SharedFrame.lastProfile`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L86)

The profile PollProfile saw last, null before one is chosen.

### class `ReDefinition.Shared.SharedFrame.ShiftReceiver`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L91)

The handler KSP's GameEvents gets: an instance method. EventData's EvtDelegate
reads the handler's Target, which a static method does not have, and throws
(NullReferenceException in EvtDelegate..ctor, measured in the game).

### method `ReDefinition.Shared.SharedFrame.ShiftReceiver.OnShift(Vector3d,Vector3d)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L94)

Hands the shift to OnFloatingOriginShift.

### field `ReDefinition.Shared.SharedFrame.shiftReceiver`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L101)

The receiver and the delegate subscribed to onFloatingOriginShift, kept to remove the same one.

### field `ReDefinition.Shared.SharedFrame.shiftHandler`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L102)

(with the comment of the run above)

### method `ReDefinition.Shared.SharedFrame.Install`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L105)

From the add-on's Awake, once per process.

### method `ReDefinition.Shared.SharedFrame.Uninstall`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L115)

Removes what Install subscribed; a second call does nothing.

### method `ReDefinition.Shared.SharedFrame.RequestHistoryReset(string)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L125)

A mod's cut (ReDefinition.Api.Frame.RequestHistoryReset), decided when the frame begins or at its end.

### method `ReDefinition.Shared.SharedFrame.EnsureBegun`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L132)

Where the frame's state is needed before a camera of the 3D stack culled: the
rig's scene camera culls, or the rig presents.

### method `ReDefinition.Shared.SharedFrame.LateReset`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L140)

At the rig's Present: a cut or request since the frame began, which resets
the upscaler and frame generation now and reaches the mods in the next
frame. Null where there is none.

### method `ReDefinition.Shared.SharedFrame.PollProfile`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L146)

From the add-on's Update.

### method `ReDefinition.Shared.SharedFrame.ProfileChanged(string)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L164)

In a method of its own: a lambda in PollProfile capturing its local would be
allocated in every call, the profile changed or not.

### property `ReDefinition.Shared.SharedFrame.Profile`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L170)

The chosen bundled profile's name as of the last poll; null before one is chosen.

### method `ReDefinition.Shared.SharedFrame.OnPreCull(Camera)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L176)

Begins the frame when the first of the 3D scene cameras culls in it (UpscalerRig.IsSceneCamera).

### method `ReDefinition.Shared.SharedFrame.OnFloatingOriginShift(Vector3d,Vector3d)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L185)

offset moves the active vessel, the camera and nearby objects;
offset + nonFrame moves the bodies (FloatingOrigin.setOffset, as
KSPCommunityFixes' FloatingOriginPerf reproduces it).

### method `ReDefinition.Shared.SharedFrame.Begin`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L194)

Decides the frame's state once: the history resets, the shifts summed since the last frame, the rig's state,
the shader globals; then tells the mods' handlers of a reset.

### method `ReDefinition.Shared.SharedFrame.SizeVector(Vector2Int)`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L241)

A size as a shader vector: width, height, and their reciprocals (zero for an empty size).

### method `ReDefinition.Shared.SharedFrame.Report(string)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/SharedFrame.cs#L247)

Logs a hook list's removal of a handler as a warning.

