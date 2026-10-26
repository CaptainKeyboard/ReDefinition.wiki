# src/Upscaler/Rig/QualityOverrides.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs)

## class `ReDefinition.Upscaler.QualityOverrides`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L16)

Game-wide quality settings for the time the upscaler runs.

Each is remembered before it is changed and put back afterwards, and each is
switched separately, so the effect of one can be judged without the others.

Put back only where the value is still the one written here: a value the
player or another mod set in the meantime stands.

Shadow distance and cascades stay Scatterer's; V-Sync, frame rate limit and
texture quality stay the player's.

### field `ReDefinition.Upscaler.QualityOverrides.lodApplied`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L22)

Whether the LOD bias is ReDefinition's now, the bias it replaced, and the factor it multiplies that by.
KSP never writes the LOD bias. It comes with the quality level, and whether Unity's level still carries
ReDefinition's is not known here. Reassert takes it over only where it differs from ReDefinition's: a bias
taken over while it is ReDefinition's would be multiplied again at every Apply, and restored to.

### field `ReDefinition.Upscaler.QualityOverrides.previousLodBias`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.lodRatio`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.msaaApplied`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L27)

Whether MSAA is held off now, the sample count it replaced, and the count written (0).

### field `ReDefinition.Upscaler.QualityOverrides.previousAntiAliasing`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.appliedAntiAliasing`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.anisoApplied`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L34)

Whether anisotropic filtering is forced now, the setting it replaced, and the setting written.
KSP never writes it either. It comes with the quality level, and Reassert takes it over only where it
differs from ReDefinition's.

### field `ReDefinition.Upscaler.QualityOverrides.previousAnisotropic`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.appliedAnisotropic`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L36)

(with the comment of the run above)

### property `ReDefinition.Upscaler.QualityOverrides.AppliedLodBias`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L42)

The LOD bias written into QualitySettings; 0 while the bias is not ReDefinition's.
Unity picks LOD levels from how many pixels an object covers on screen.
At a lower render resolution the same object covers fewer pixels, so
Unity switches to coarser meshes earlier, as with the mipmap levels.

### method `ReDefinition.Upscaler.QualityOverrides.SetLodBias(bool,float)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L54)

Multiplies the LOD bias by Max(1, ratio) while wanted, and restores it otherwise.
At NativeAA the ratio is 1, so Max(1, ratio) is 1 and the bias is
multiplied by one: the switch changes nothing at AA only.
The factor is display height over render height. The mipmap bias is a
different quantity: FSR's own log2(render / display) - 1.
Affects everything with a LODGroup, so Parallax' scatter objects and
part of the part models. Not KSP's terrain, which subdivides its quads
by distance rather than by screen size. Parallax's tessellation, which
subdivides by pixels of the render target, goes with it
(ParallaxTessellation).

### method `ReDefinition.Upscaler.QualityOverrides.SetAntiAliasing(bool)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L82)

MSAA resolves before the rig's capture and removes the aliasing a
temporal upscaler reconstructs from. The shared RenderTexture of the 3D
stack has no MSAA; QualitySettings.antiAliasing is set off as well. KSP sets the quality level and then
MSAA, every time it applies its settings (GameSettings.ApplySettings: SetQualityLevel, then
antiAliasing = ANTI\_ALIASING, decompiled).

### method `ReDefinition.Upscaler.QualityOverrides.SetAnisotropic(bool)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L109)

The negative mipmap bias pulls in finer mip levels. Without anisotropic
filtering those shimmer on surfaces seen at a grazing angle -- the
runway, terrain towards the horizon -- where the bias applies. It costs
almost nothing.

### method `ReDefinition.Upscaler.QualityOverrides.Reassert`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L138)

After KSP applied its own settings: Apply or Accept in the settings
dialog, the main menu's settings screen.

MSAA: a value in Unity other than ReDefinition's is what KSP has just
written. ReDefinition's value there is the player's choice only where KSP
keeps it as theirs too, GameSettings.ANTI\_ALIASING: a player who switched
MSAA off while ReDefinition had it off too chose off. Otherwise nothing
wrote it. The event also comes from
ReDefinition's own follow-up of a change that leaves MSAA alone
(KspBehaviour.FollowUp), and a rig set up between KSP's write and the
event has saved what KSP wrote already.

### method `ReDefinition.Upscaler.QualityOverrides.RestoreAll`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L163)

Puts all three back (and Parallax's tessellation), as when the upscaler stops.

### method `ReDefinition.Upscaler.QualityOverrides.Describe`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs#L171)

A part of the rig's diagnostics line: each setting's value now, and what it replaced where it is ReDefinition's.

