# src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L12)

The diagnostics window's pages.

### method `ReDefinition.ReDefinitionAddon.PageHeading(string)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L15)

A page's heading, with a little space under it.

### method `ReDefinition.ReDefinitionAddon.DrawResults`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L23)

The options that pass the search and the "Changed" filter, whatever page they are on,
under the heading of their page.

### method `ReDefinition.ReDefinitionAddon.DrawOverview`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L51)

The verdict, the main switches, the technique, mode and sharpness, the fallback
with its retry, the other mods' verdict and the frame rate with the upscaler on
against off.

### method `ReDefinition.ReDefinitionAddon.DrawTechniqueRows`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L92)

Every mode, as in KSP's settings dialog: the same names, and the same
direction -- AA only at the right end, smaller render sizes to its left.
A mode set in either view shows in the other.

### field `ReDefinition.ReDefinitionAddon.previewTexture`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L174)

The preview's texture, taken at the layout pass; the number of upscaler modes; the techniques the overview offers
and their names; and every technique there is.

### constant `ReDefinition.ReDefinitionAddon.ModeCount`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L175)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.offeredBackends`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L176)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.offeredTechniqueNames`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L177)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.AllBackends`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L178)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.modeNames`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L181)

The modes, smaller render sizes to the left and AA at the right end; made when first drawn.

### method `ReDefinition.ReDefinitionAddon.MakeModeNames`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L184)

The mode names from Ultra Performance on the left to native AA on the right.

### method `ReDefinition.ReDefinitionAddon.RefreshOfferedBackends`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L194)

At the start of a layout pass: the techniques that can run here, and their names
(made again only when the techniques are others).

### method `ReDefinition.ReDefinitionAddon.DrawHostStackSummary`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L213)

Other visual mods run temporal filters of their own, which conflict with
the upscaler (HostStack). The overview shows the verdict; Other mods the lines
behind it. With the upscaler off their antialiasing is theirs
(SyncHostStack), and there is nothing to judge.

### method `ReDefinition.ReDefinitionAddon.DrawUpscalerInputs`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L234)

The page of the upscaler's inputs: its options.

### method `ReDefinition.ReDefinitionAddon.DrawFrameGeneration`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L241)

The frame generation page: its options, then what runs now and a failed context's note.

### method `ReDefinition.ReDefinitionAddon.DrawGameSettings`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L254)

The page of the game settings the upscaler changes: its options.

### method `ReDefinition.ReDefinitionAddon.DrawCapture`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L261)

The capture page: its options, and the state of the last screen recording.

### method `ReDefinition.ReDefinitionAddon.DrawPreview`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L270)

A preview of what the upscaler receives and what it returns.

### method `ReDefinition.ReDefinitionAddon.Mode(string,UpscalerRig.PreviewMode)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsPages.cs#L324)

The active choice stays pressed, so it is visible what is shown.

