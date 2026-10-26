# src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L10)

How the diagnostics window draws an option by its kind (DebugOption). A switch or a
choice is drawn as segments, an action as a button, each with its persistence marker and its
star. A row that does not apply is greyed out with its reason beneath.

### constant `ReDefinition.ReDefinitionAddon.SegmentMinimum`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L13)

The narrowest a segment is drawn, in pixels.

### field `ReDefinition.ReDefinitionAddon.content`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L16)

What the rows draw with, made once (DiagnosticsContent).

### method `ReDefinition.ReDefinitionAddon.DrawOptions(List<DebugOption>,bool)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L19)

The options as rows, a heading where their group changes.

### method `ReDefinition.ReDefinitionAddon.Heading(string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L34)

A group's heading among the rows, with space above it.

### method `ReDefinition.ReDefinitionAddon.DrawOptionRow(DebugOption)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L43)

One option's row: its label, its control (greyed where it does not apply), its star and its marker, the reason
beneath where it does not apply.

### method `ReDefinition.ReDefinitionAddon.DrawMarker(DebugOption)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L64)

Whether the setting is kept, with a tooltip saying so.

### method `ReDefinition.ReDefinitionAddon.DrawControl(DebugOption)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L75)

A button for an action; segments for a switch or a choice, a click setting the value.

### method `ReDefinition.ReDefinitionAddon.DrawStar(DebugOption)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L88)

The pin star, the glyph where the skin's font has it; a click pins or unpins at the next layout pass.

### method `ReDefinition.ReDefinitionAddon.SegmentWidth(string)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L98)

A segment as wide as its text and not under the minimum: fixed, so that the group is as
wide as its segments and no gap opens after it.

### method `ReDefinition.ReDefinitionAddon.Segments(string[],int)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L104)

A row of segments, the selected one pressed; the index clicked, or the selected one.

### method `ReDefinition.ReDefinitionAddon.DrawPinned(List<DebugOption>,float)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L117)

The pinned options as compact toggles at the window's foot, in rows that break where
the next one would not fit.

### method `ReDefinition.ReDefinitionAddon.ChipWidth(DebugOption)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L139)

How wide the option's chip is at the foot, measured once and kept with its row.

### method `ReDefinition.ReDefinitionAddon.DrawChip(DebugOption)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L156)

One pinned option at the foot: a button, a choice's label with its segments, or a toggle; greyed with its reason
where it does not apply.

### method `ReDefinition.ReDefinitionAddon.RowTail`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L191)

The room a row's star and marker take, for a row that has neither: its control ends where
the others' do.

### method `ReDefinition.ReDefinitionAddon.InfoRow(string,string)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L197)

A fact that is not a setting: its name and what it says now.

### method `ReDefinition.ReDefinitionAddon.WarningLabel(string)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs#L206)

A line in the warning colour.

