# src/Settings/FrameGenerationTechniqueSetting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs)

## class `ReDefinition.Settings.FrameGenerationTechniqueSetting`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L9)

The frame generation row's technique: Off, or the technique the proxy makes its swapchain for --
Auto (DLSS where it runs, XeSS on an Intel GPU where its files are, FSR 3 otherwise), DLSS, FSR 3
or XeSS. The proxy takes it when the swapchain is made (ReDefinitionProxy.ini's
frameGenerationTechnique), so a change applies after a restart of KSP.

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Off`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L12)

The row's values as the settings file holds them, Off besides the techniques.

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Auto`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L13)

(with the comment of the run above)

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Dlss`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L14)

(with the comment of the run above)

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Fsr`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L15)

(with the comment of the run above)

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Xess`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Settings.FrameGenerationTechniqueSetting.Techniques`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L19)

What the settings file holds: the technique; Off is the frame generation switch's.

### field `ReDefinition.Settings.FrameGenerationTechniqueSetting.All`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L22)

The row's buttons, in the order they stand.

### method `ReDefinition.Settings.FrameGenerationTechniqueSetting.Valid(string)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L25)

Whether the text is one of the techniques the settings file may hold.

### method `ReDefinition.Settings.FrameGenerationTechniqueSetting.Label(string)`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L31)

The button's text and the value column's.

### method `ReDefinition.Settings.FrameGenerationTechniqueSetting.Write(string)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L43)

The proxy's ini value: auto, dlss, fsr or xess.

