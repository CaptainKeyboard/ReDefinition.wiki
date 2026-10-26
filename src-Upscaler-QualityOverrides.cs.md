# src/Upscaler/QualityOverrides.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs)

### class `ReDefinition.Upscaler.QualityOverrides`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L16)

Game-wide quality settings for the time the upscaler runs.

Each is remembered before it is changed and put back afterwards, and each is
switched separately, so the effect of one can be judged without the others.

Put back only where the value is still the one written here: a value the
player or another mod set in the meantime stands.

Shadow distance and cascades stay Scatterer's; V-Sync, frame rate limit and
texture quality stay the player's.

### field `ReDefinition.Upscaler.QualityOverrides.lodApplied`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L19)

Whether the LOD bias is ReDefinition's now, the bias it replaced, and the factor it multiplies that by.

### field `ReDefinition.Upscaler.QualityOverrides.previousLodBias`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.lodRatio`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.msaaApplied`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L24)

Whether MSAA is held off now, the sample count it replaced, and the count written (0).

### field `ReDefinition.Upscaler.QualityOverrides.previousAntiAliasing`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.appliedAntiAliasing`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.anisoApplied`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L29)

Whether anisotropic filtering is forced now, the setting it replaced, and the setting written.

### field `ReDefinition.Upscaler.QualityOverrides.previousAnisotropic`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Upscaler.QualityOverrides.appliedAnisotropic`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L31)

(with the comment of the run above)

### property `ReDefinition.Upscaler.QualityOverrides.AppliedLodBias`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L34)

The LOD bias written into QualitySettings; 0 while the bias is not ReDefinition's.

### method `ReDefinition.Upscaler.QualityOverrides.SetLodBias(bool,float)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L50)

Unity picks LOD levels from how many pixels an object covers on screen.
At a lower render resolution the same object covers fewer pixels, so
Unity switches to coarser meshes earlier -- as with the mipmap levels.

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

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L76)

MSAA resolves before the rig's capture and removes the aliasing a
temporal upscaler reconstructs from. The shared RenderTexture of the 3D
stack has no MSAA; QualitySettings.antiAliasing is set off as well.

### method `ReDefinition.Upscaler.QualityOverrides.SetAnisotropic(bool)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L103)

The negative mipmap bias pulls in finer mip levels. Without anisotropic
filtering those shimmer on surfaces seen at a grazing angle -- the
runway, terrain towards the horizon -- where the bias applies. It costs
almost nothing.

### method `ReDefinition.Upscaler.QualityOverrides.Reassert`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L138)

After KSP applied its own settings -- Apply or Accept in the settings
dialog, the main menu's settings screen. KSP sets the quality level
there and then MSAA, every time (GameSettings.ApplySettings:
SetQualityLevel, then antiAliasing = ANTI\_ALIASING, decompiled).

MSAA: a value in Unity other than ReDefinition's is what KSP has just
written. ReDefinition's value there is the player's choice only where KSP
keeps it as theirs too, GameSettings.ANTI\_ALIASING -- a player who switched
MSAA off while ReDefinition had it off too chose off. Otherwise nothing
wrote it: the event also comes from
ReDefinition's own follow-up of a change that leaves MSAA alone
(KspBehaviour.FollowUp), and a rig set up between KSP's write and the
event has saved what KSP wrote already. LOD bias and anisotropic filtering KSP never
writes; they come with the quality level, and whether Unity's level
still carries ReDefinition's is not known here. They are taken over only
where they differ from ReDefinition's: a bias taken over while it is
ReDefinition's would be multiplied again at every Apply, and restored to.

### method `ReDefinition.Upscaler.QualityOverrides.RestoreAll`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L163)

Puts all three back (and Parallax's tessellation), as when the upscaler stops.

### method `ReDefinition.Upscaler.QualityOverrides.Describe`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/QualityOverrides.cs#L171)

A part of the rig's diagnostics line: each setting's value now, and what it replaced where it is ReDefinition's.

