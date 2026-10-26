# src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L14)

The diagnostics window's page of other mods, three lists -- their state that decides the
image, the registrations, and the assumptions about their code -- as tables the search
filters by line. The lines are made at the layout pass and read by the event after it.

### enum member `ReDefinition.ReDefinitionAddon.ModsList.State`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L18)

(with the comment of the run above)

### enum member `ReDefinition.ReDefinitionAddon.ModsList.Registrations`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L18)

(with the comment of the run above)

### enum member `ReDefinition.ReDefinitionAddon.ModsList.Code`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L18)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.ModRow.Name`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L24)

The name column, the text beside it, and the line's colour.

### field `ReDefinition.ReDefinitionAddon.ModRow.Text`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L25)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.ModRow.Tint`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L26)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.modsList`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L30)

The list shown, the one picked for the next layout pass, its lines, and a note above them, or null.

### field `ReDefinition.ReDefinitionAddon.pendingModsList`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L31)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.modRows`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L32)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.modRowsNote`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L33)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.Caution`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L36)

The code list's colours: yellow for an assumption changed but kept, orange for one that does not hold.

### field `ReDefinition.ReDefinitionAddon.Orange`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L37)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.ModsListNames`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L39)

The list buttons' labels, in ModsList's order.

### method `ReDefinition.ReDefinitionAddon.DrawOtherMods`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L42)

The page: the list buttons, the note, and the lines of the list that contain the search.

### method `ReDefinition.ReDefinitionAddon.BuildModRows`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L79)

Makes the chosen list's lines afresh, at the layout pass; a list picked takes effect here.

### method `ReDefinition.ReDefinitionAddon.BuildStateRows`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L94)

The other mods' state that decides the image (HostStack), line by line.

### method `ReDefinition.ReDefinitionAddon.BuildRegistrationRows`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L117)

What the mod registrations built (docs/modders/registering-a-mod.md): the
mods bundled, each with how many settings; a mod that is loaded and not
bundled, with why; and every problem the registrations had.

### method `ReDefinition.ReDefinitionAddon.BuildCodeRows`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L150)

What came of the assumptions about other mods' code (ForeignAssumptions):
the installed mods' ones, those not verified first and coloured.

### method `ReDefinition.ReDefinitionAddon.NotBundledReason(IBundledMod)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L175)

Why a loaded mod is not bundled: what took the whole mod with it, where
that was said, otherwise the first thing it left out.

## enum `ReDefinition.ReDefinitionAddon.ModsList`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L18)

The page's three lists, picked by the buttons at its top: the mods' state, their registrations,
their code.

## struct `ReDefinition.ReDefinitionAddon.ModRow`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs#L21)

One line of a list: its name column, its text, and the colour it is drawn in.

