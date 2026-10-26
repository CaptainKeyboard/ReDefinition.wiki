# src/Upscaler/Compatibility/HostStack.Tufx.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs)

## class `ReDefinition.Upscaler.HostStack`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L13)

TUFX's antialiasing (HostStack).

### method `ReDefinition.Upscaler.HostStack.ApplyTufx(StringBuilder)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L16)

report may be null -- when reasserting, nobody reads the text.

### field `ReDefinition.Upscaler.HostStack.tufxSaveHookTried`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L77)

TUFX's own save (TUFXProfile.SaveToDisk -- its window's Save Selected and
Save All) writes the profile's antialiasing into its file (SaveToNode). It
writes the player's modes: the profile holds them for the call, and None
again after. A profile changed in TUFX's window since it was set here holds
the player's mode already and is saved as it is.

### method `ReDefinition.Upscaler.HostStack.HookTufxSave(Type)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L80)

Installs the save hook on TUFX's profile type, once; without it a save while the upscaler runs writes None.

### method `ReDefinition.Upscaler.HostStack.TufxSaveBefore(object,int)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L103)

Which of the two modes were swapped for the save: 1 the primary, 2 the
secondary.

### method `ReDefinition.Upscaler.HostStack.TufxSaveAfter(object,int,Exception)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L120)

After the save: None again on the modes TufxSaveBefore swapped, where the profile still holds the player's.

### method `ReDefinition.Upscaler.HostStack.SwapAaMode(object,Type,string,object,object)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L136)

`to` where the profile still holds `from`.

### method `ReDefinition.Upscaler.HostStack.RefreshTufxCameras`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L156)

TUFX's own pass over its cameras and the settings its profile implies
(TexturesUnlimitedFXLoader.RefreshCameras). Nothing where TUFX or the
method is not there: the layers have their own back already
(RestoreLiveAntialiasing).

Not in a flight being torn down: TUFX takes its scene from
CameraManager.Instance there (Utils.GetCurrentScene,
GetTUFXSceneForCameraMode), which is gone by then. TUFX applies its
profile to the next scene's cameras as that scene loads
(TexturesUnlimitedFXLoader.onLevelLoaded).

### method `ReDefinition.Upscaler.HostStack.SetLiveAntialiasingNone(object)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L179)

Sets None on every PostProcessLayer of the enabled cameras and keeps what each held before, for
RestoreLiveAntialiasing. Returns how many layers were set.

### method `ReDefinition.Upscaler.HostStack.ForgetDestroyedLayers`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L209)

Drops the layers destroyed since from liveAntialiasing.

### method `ReDefinition.Upscaler.HostStack.RestoreLiveAntialiasing`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L218)

What still has None, of the layers that are still there.

### method `ReDefinition.Upscaler.HostStack.TufxProfile(Type)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L234)

TUFX's current profile and its type, through TexturesUnlimitedFXLoader.INSTANCE; null without TUFX.

### method `ReDefinition.Upscaler.HostStack.TryGetAaMode(object,Type,string,object,Type)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L252)

Antialiasing is a struct field on the profile. A write goes through the
box and back again; otherwise only a copy changes.

### method `ReDefinition.Upscaler.HostStack.TrySetAaMode(object,Type,string,object)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Tufx.cs#L269)

Writes a mode into one of a profile's antialiasing struct fields (see TryGetAaMode).

