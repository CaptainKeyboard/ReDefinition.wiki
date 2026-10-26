# src/Settings/FrameGenerationTechniqueSetting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs)

### class `ReDefinition.Settings.FrameGenerationTechniqueSetting`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L7)

The frame generation row's technique: Off, or the technique the proxy makes its swapchain for --
Auto (DLSS where it runs, XeSS on an Intel GPU where its files are, FSR 3 otherwise), DLSS, FSR 3
or XeSS. The proxy takes it when the swapchain is made (ReDefinitionProxy.ini's
frameGenerationTechnique), so a change applies after a restart of KSP.

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Off`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L10)

The row's values as the settings file holds them, Off besides the techniques.

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Auto`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L11)

(with the comment of the run above)

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Dlss`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L12)

(with the comment of the run above)

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Fsr`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L13)

(with the comment of the run above)

### constant `ReDefinition.Settings.FrameGenerationTechniqueSetting.Xess`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Settings.FrameGenerationTechniqueSetting.Techniques`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L17)

What the settings file holds: the technique; Off is the frame generation switch's.

### field `ReDefinition.Settings.FrameGenerationTechniqueSetting.All`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L20)

The row's buttons, in the order they stand.

### method `ReDefinition.Settings.FrameGenerationTechniqueSetting.Valid(string)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L23)

Whether the text is one of the techniques the settings file may hold.

### method `ReDefinition.Settings.FrameGenerationTechniqueSetting.Label(string)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L29)

The button's text and the value column's.

### method `ReDefinition.Settings.FrameGenerationTechniqueSetting.Write(string)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/FrameGenerationTechniqueSetting.cs#L41)

The proxy's ini value: auto, dlss, fsr or xess.

