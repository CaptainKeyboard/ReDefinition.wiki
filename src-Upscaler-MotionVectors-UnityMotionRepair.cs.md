# src/Upscaler/MotionVectors/UnityMotionRepair.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs)

## class `ReDefinition.Upscaler.UnityMotionRepair`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L28)

Unity's motion vectors of the flight camera, repaired where Unity has not written
them. The readers are the upscalers and frame generation, and with
ReDefinition's upscaler off Scatterer's TAA, TUFX's effects and Deferred's
reflections.

In KSP, Camera 00's motion vector buffer is at times not written for many frames:
the ground then carries the same vectors frame after frame, whatever the camera
does. Measured in the recordings' frame generation inputs after zooming out to the
farthest and back, and from the start of other flights at 97 to 100% of the
pixels. What stops Unity is not known (docs/development/flow-frame.md).

At the end of the camera's frame the buffer is cleared to Missing. At
BeforeImageEffectsOpaque of the next, after Unity writes its motion vectors and
before anything reads them, a copy is taken. Pass 3 of the cloud motion shader
writes it back with the camera's own move where it still holds Missing: against
the main body where something is drawn (SceneMotion), the camera's turn alone where
nothing is. Both matrices are set here as the camera culls; pass 2 uses the first
for far ground as well (ScaledSpaceMotion). Only while something reads them (Wanted).

### constant `ReDefinition.Upscaler.UnityMotionRepair.RepairPass`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L34)

The cloud motion shader's repair pass; the frames between two readbacks of the copy; the seconds between two
reports of unwritten pixels. With the diagnostic measurements on, a row of the copy is read back every
CheckEvery frames, and the share of unwritten pixels logged every ten seconds while there are any.

### constant `ReDefinition.Upscaler.UnityMotionRepair.CheckEvery`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UnityMotionRepair.ReportSeconds`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UnityMotionRepair.PreciseFrom`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L47)

From this view depth on, pass 2 replaces the scene camera's own motion vectors
by those of points fixed to the main body, while the camera is beyond
FarFromOrigin from the origin. Nearer the
camera, other vessels, kerbals and debris keep Unity's, which moves them as
objects. The active vessel is repaired after this in any case
(VesselMotionVectors). Nearer to the origin, Unity's are precise and stay
everywhere: a vessel in orbit a kilometre from the active one would otherwise
move by the camera's travel against the body. Beyond it, such a vessel is at
least that far from the camera and a few pixels large.

### constant `ReDefinition.Upscaler.UnityMotionRepair.FarFromOrigin`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L50)

Unity's motion vectors are noise farther from the world's origin than this, worked out in single
precision from world positions that far out.

### field `ReDefinition.Upscaler.UnityMotionRepair.Missing`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L54)

Far outside the range of a motion vector in viewport units; half precision
holds it exactly. The shader tests for below -50.

### field `ReDefinition.Upscaler.UnityMotionRepair.SceneClipToPrevClipId`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L58)

The shader globals: the scene's and the sky's clip-to-previous-clip matrices, the view range with PreciseFrom
and whether the matrices hold, and the repair pass's copies of motion and depth with their texel size.

### field `ReDefinition.Upscaler.UnityMotionRepair.SkyClipToPrevClipId`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.SceneRangeId`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.RepairMotionId`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.RepairDepthId`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.RepairTexelId`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.Enabled`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L66)

The Debug switch; on at every start.

### field `ReDefinition.Upscaler.UnityMotionRepair.attached`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L69)

The camera the repair and mark buffers are on.

### field `ReDefinition.Upscaler.UnityMotionRepair.unavailable`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L71)

Set once the shader cannot be had: not tried again in this scene.

### field `ReDefinition.Upscaler.UnityMotionRepair.retireAfter`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L74)

Taken off: the mark is gone, the repair runs once more to take its value out
of the buffer, and is removed after that frame.

### field `ReDefinition.Upscaler.UnityMotionRepair.repair`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.mark`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.material`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.state`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.motionCopy`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.depthCopy`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.size`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.preparedFrame`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.previousProjection`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L86)

The camera's projection, position and turn against the main body, and turn in the world, of the frame before,
with the body and frame they belong to, for UpdateMatrices.

### field `ReDefinition.Upscaler.UnityMotionRepair.previousPosition`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.previousRotation`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.previousWorldRotation`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.previousBody`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.previousFrame`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.havePrevious`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UnityMotionRepair.checkedFrames, missingFrames`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L95)

Readbacks in the current report window, and those of them with unwritten pixels.

### field `ReDefinition.Upscaler.UnityMotionRepair.missingShare`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L97)

The sum of each readback's share of unwritten pixels in the window.

### field `ReDefinition.Upscaler.UnityMotionRepair.windowStart`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L99)

When the current report window began, in unscaled time; negative before the first.

### method `ReDefinition.Upscaler.UnityMotionRepair.Start`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L102)

Hooks every camera's pre-cull, where the flight camera is found.

### method `ReDefinition.Upscaler.UnityMotionRepair.OnDestroy`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L108)

Takes the buffers off the camera and clears the scene range, so pass 2 does no far-ground replacement.

### method `ReDefinition.Upscaler.UnityMotionRepair.OnAnyPreCull(Camera)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L119)

For the flight camera, once per frame: the matrices updated, the buffers attached, kept, retired or taken off,
and this frame's repair recorded.

### method `ReDefinition.Upscaler.UnityMotionRepair.Wanted(Camera)`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L170)

While the rig hands frames to an upscaler or to frame generation, and while
another mod has the camera draw motion vectors -- Scatterer's TAA, TUFX's
effects, Deferred's reflections. Without either nothing reads them.

### method `ReDefinition.Upscaler.UnityMotionRepair.Attach(Camera)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L177)

Makes the material once and attaches the repair at BeforeImageEffectsOpaque and the mark at AfterEverything.

### method `ReDefinition.Upscaler.UnityMotionRepair.Retire`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L207)

Switched off: the mark comes off at once, and the repair takes this frame's
mark out of the buffer before it goes, so what reads the buffer next sees
Unity's own motion vectors, or none, never the mark.

### method `ReDefinition.Upscaler.UnityMotionRepair.Detach`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L215)

Takes both buffers off the camera, releases them and the copies.

### method `ReDefinition.Upscaler.UnityMotionRepair.RecordRepair`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L234)

This frame's: Unity's motion vectors and depth copied, and written back with the
camera's move where Unity left them.

### method `ReDefinition.Upscaler.UnityMotionRepair.UpdateMatrices(Camera)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L250)

The camera's move against the main body, and its turn, from this frame's clip
space into the previous frame's (SceneMotion). The projection is built from
the camera's planes and field of view, free of any jitter a mod has put on
it; KSP's flight camera keeps Unity's own.

### method `ReDefinition.Upscaler.UnityMotionRepair.CheckMissing`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L295)

A row across the middle of the copy: the share of pixels Unity left unwritten.

### field `ReDefinition.Upscaler.UnityMotionRepair.missingRead`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L303)

Made once: the method group passed as is would be a new delegate at every check.

### method `ReDefinition.Upscaler.UnityMotionRepair.MissingRead(AsyncGPUReadbackRequest)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L306)

Counts the pixels of the read-back row that still hold the mark.

### method `ReDefinition.Upscaler.UnityMotionRepair.ReportMissing`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L319)

Logs the share of unwritten pixels every ReportSeconds, where there were any, and starts a new window.

### method `ReDefinition.Upscaler.UnityMotionRepair.SetState(string)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L337)

Each change once.
Logs the repair's state: on the flight camera, or why it is left out.

