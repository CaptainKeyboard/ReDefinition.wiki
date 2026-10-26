# src/Upscaler/Rig/UpscalerRig.HudLess.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L12)

The rig's part for frame generation's HUD-less copy: the backbuffer taken
after the last camera that draws the scene, before the UI.

### field `ReDefinition.Upscaler.UpscalerRig.hudLessBuffer`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L16)

Frame generation's HUD-less capture into UpscalerTextures.HudLess. See
AttachHudLessCapture.

### field `ReDefinition.Upscaler.UpscalerRig.hudLessCameras`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.hudLessRecheckTime`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.hudLessComposed`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.hudLessCopyLogged`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.EffectCameras`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L27)

Cameras that draw onto the backbuffer after the presenter and are still
scene, not UI. They are not redirected (UpscalerCameras.SceneCameras), and
frame generation's HUD-less snapshot is taken after them: effects they
draw are scene and are interpolated; if they draw nothing, a copy after
them changes nothing.

### method `ReDefinition.Upscaler.UpscalerRig.AttachHudLessCapture(Camera,bool)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L38)

The HUD-less image for frame generation.

FSR keeps the UI out of interpolation by comparing the presented frame
with a copy of it that has no UI; whatever differs is UI. AMD documents
three ways of handling UI, and this is the one it added "for
compatibility with engines that can not apply either of the other two
options". The other two are a callback that draws the UI a second time, or the UI in a
texture of its own. KSP is such an engine: its UI and every mod's OnGUI
window go straight onto the backbuffer.

### method `ReDefinition.Upscaler.UpscalerRig.RecordHudLessCopy`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L68)

The frame with the active vessel's shadow taken out where frame generation
would drag it along with the ground (VesselShadowLayer), or the frame as it is.
Recorded again into the same buffer, still on its carriers, where the vessel
shadow's textures were made anew (RefreshHudLessComposition). The copy is a Blit recorded in the
CommandBuffer, so Unity orders it with the rest of the frame's drawing. The proxy copies this texture at
Present, once all of it is submitted (FrameGeneration::RegisterInputs).

### method `ReDefinition.Upscaler.UpscalerRig.RefreshHudLessComposition`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L85)

Before the HUD-less buffer runs this frame: recorded again where the textures
it was recorded with are no longer the vessel shadow's.

### method `ReDefinition.Upscaler.UpscalerRig.HudLessCarriers(Camera)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L97)

The presenter, and every effect camera drawing onto the backbuffer after
it. The upscaler's output would differ from the backbuffer everywhere: half float against 8 bit, and
without what the effect cameras draw after the presenter. So the rig copies the backbuffer itself, at the
end of every camera that draws scene content. Camera.allCameras lists only enabled cameras; one switched off
later keeps the capture and simply does not render, and the copy taken
after the presenter then stands.

### method `ReDefinition.Upscaler.UpscalerRig.RecheckHudLessCapture`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L112)

The one look a few seconds after attaching: the capture moved to the carriers there are now, or the
same ones logged again, and the camera survey written.

### method `ReDefinition.Upscaler.UpscalerRig.DetachHudLessCapture`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L134)

Takes the HUD-less buffer off its carriers and frees it: frame generation off, or the rig torn down.

### method `ReDefinition.Upscaler.UpscalerRig.LogHudLessCapture`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L157)

Which cameras the snapshot follows, and what is drawn onto the
backbuffer after the last of them. The last of them to render leaves the finished scene. Whatever is
drawn after that is UI to FSR, and is logged by name. The proxy's "HUD-less check" measures the result. A post-processing layer there would
change every pixel after the snapshot; FSR would take the whole image
for UI and interpolation would quietly do nothing -- so that case is
called out by name.

### method `ReDefinition.Upscaler.UpscalerRig.DescribeHudLessCarriers`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L193)

The carriers of the HUD-less copy with their depths, for "Write diagnostics to log".

### method `ReDefinition.Upscaler.UpscalerRig.HasComponentNamed(Component,string)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.HudLess.cs#L208)

Whether host carries a component of that type name, for types of mods that may not be installed.

