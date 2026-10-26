# src/Upscaler/Compatibility/HostStack.ScattererTaa.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs)

## class `ReDefinition.Upscaler.HostStack`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L12)

Scatterer's TAA and what it leaves behind (HostStack).

### field `ReDefinition.Upscaler.HostStack.taaHookTried`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L18)

Scatterer adds its TAA to the cameras in Init at every scene change
(Scatterer.cs, AddComponent&lt;TemporalAntiAliasing&gt;, decompiled): a postfix on its
Awake switches each one off as it comes while the upscaler runs, rather than up
to ReassertInterval later. Reassert stays as the net under it.

### method `ReDefinition.Upscaler.HostStack.HookScattererTaa(Type)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L21)

Hooks the TAA's Awake and RegisterVesselRenderers, once, each on its own.

### method `ReDefinition.Upscaler.HostStack.ScattererTaaRegisterPostfix(Vessel)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L66)

The TAA's GameEvents registration outlives its disable
(TemporalAntiAliasing.Awake: onVesselLoaded, onVesselWasModified,
onVesselPartCountChanged). Each vessel loaded or changed (at staging the
vessel and what it drops) has every renderer of its parts set to
ForceNoMotion (RegisterVesselRenderers, Part.FindModelComponents), which the
disabled TAA never corrects. Taken off again as it is set while the upscaler
runs, rather than up to ReassertInterval later and for the active vessel only.
Also from the TAA's own Awake, for the vessels loaded then, just before its
postfix above switches it off.

### method `ReDefinition.Upscaler.HostStack.ScattererTaaAwakePostfix(object)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L82)

A new TAA component switched off as it wakes while the upscaler runs, with the shader and globals its Awake set.

### field `ReDefinition.Upscaler.HostStack.savedUseFloatingOrigin`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L99)

The floating origin switch as the first neutralising found it, null while none is saved.
Undone, the switch goes back to it; a TAA switched on
again sets it itself as it renders (TemporalAntiAliasing.OnPreCull, decompiled).

### method `ReDefinition.Upscaler.HostStack.NeutraliseFloatingOrigin(bool)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L106)

Sets Scatterer's floating origin globals to no correction, saving the switch the first time; false puts the
saved switch back. Switching the TAA component off is not enough on its own: the component is what feeds
the replacement motion vector shader TAA\_UseFloatingOriginCameraMotion and TAA\_PreviousFrameTransform every
frame. Disabled, those globals freeze at their last value. From then on the shader folds a stale floating
origin correction into every motion vector, every frame, at every mode, AA only included.

### method `ReDefinition.Upscaler.HostStack.RestoreBuiltinMotionVectorShader(bool)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L129)

Neutralising the globals is not enough either -- the replacement shader
itself has to go.

Scatterer installs it globally for BuiltinShaderType.MotionVectors via
GraphicsSettings.SetCustomShader at initialisation and never takes it back, but
only inside its "if (useTemporalAntiAliasing)" block. Switching its TAA
off in the config therefore never installs it at all, which is why that
route behaves differently from disabling the component at runtime.
Putting the built-in shader back reproduces the config route exactly.

### method `ReDefinition.Upscaler.HostStack.ReleaseMotionVectorModes(bool)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L182)

And the per-renderer modes have to be handed back to Unity.

Scatterer's TAA sets every vessel renderer to ForceNoMotion on load and
corrects that to Object each frame in OnPreCull once the model matrix
changes (RegisterVesselRenderers, UpdateVesselRendererMotionModes,
decompiled). Disable the component and they freeze on ForceNoMotion: they
stop writing object motion while still moving in the image, and smear.
Its GameEvents registration survives the disable too, so newly loaded
vessels keep arriving on ForceNoMotion: freed as they come
(ScattererTaaRegisterPostfix), and the sweep repeats. Only the
renderers of vessels, the ones Scatterer sets: ForceNoMotion elsewhere is
another mod's choice and stands.

### method `ReDefinition.Upscaler.HostStack.VesselRenderers(Vessel)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L215)

A vessel's renderers. In flight its parts are not children of its
transform: GetComponentsInChildren on the vessel finds the root part's
alone (17 of 382 renderers on a Kerbal X).

### field `ReDefinition.Upscaler.HostStack.builtinMotionVectorShader`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L224)

BuiltinMotionVectorShader's cache, null until first asked.

### method `ReDefinition.Upscaler.HostStack.BuiltinMotionVectorShader`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L227)

Unity's own motion vector shader (Hidden/Internal-MotionVectors), looked up once.

### method `ReDefinition.Upscaler.HostStack.IsEnabled(Component)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L235)

Whether a component is on; one that is no Behaviour has no switch and counts as on.

### method `ReDefinition.Upscaler.HostStack.Disable(Component)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L242)

Switches a Behaviour off; anything else is left alone.

### method `ReDefinition.Upscaler.HostStack.HasBackup(Component)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L249)

Whether taaBackups already holds the component.

### method `ReDefinition.Upscaler.HostStack.ScattererTaaComponents`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.ScattererTaa.cs#L257)

Scatterer's TAA components on the cameras (OnCameras); none without Scatterer.

