# src/Diagnostics/DiagnosticsContent.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs)

## class `ReDefinition.Diagnostics.DiagnosticsContent`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L10)

The GUIContent, widths and layout options the diagnostics window draws with in every
event, made once. IMGUI asks for them in the layout pass and again in the repaint, a
row with its label, marker, star and segments each time. The window is open for
as long as the player watches it.

### field `ReDefinition.Diagnostics.DiagnosticsContent.Segment.Width`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L16)

The segment's width, and the layout option of that width.

### field `ReDefinition.Diagnostics.DiagnosticsContent.Segment.Option`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.Row.Label`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L24)

The label and the chip's text with their tooltips, and the chip's width once measured (-1 before).

### field `ReDefinition.Diagnostics.DiagnosticsContent.Row.Chip`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.Row.ChipWidth`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L26)

(with the comment of the run above)

### method `ReDefinition.Diagnostics.DiagnosticsContent.EndsTyping(KeyCode)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L30)

The keys that end the typing in the search field.

### field `ReDefinition.Diagnostics.DiagnosticsContent.Saved`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L37)

The persistence markers, the search's clear button, the reset button, the "Changed" chip, the pin star and the
tooltip box, each made once and given its text where it changes.

### field `ReDefinition.Diagnostics.DiagnosticsContent.Restart`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.Session`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.ClearSearch`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.ResetSwitches`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.Changed`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.Star`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.Tip`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.MarkerOption`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L47)

The room of a persistence marker, and of a row's star and marker together.

### field `ReDefinition.Diagnostics.DiagnosticsContent.TailOption`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L48)

(with the comment of the run above)

### constant `ReDefinition.Diagnostics.DiagnosticsContent.MarkerWidth`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L51)

The width of a persistence marker.

### field `ReDefinition.Diagnostics.DiagnosticsContent.changedCount`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L55)

The "Changed" chip's count shown; the segments by label, the rows by option id, and the pages' entries with the
count each shows.

### field `ReDefinition.Diagnostics.DiagnosticsContent.segments`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.rows`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.pages`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DiagnosticsContent.pageCounts`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L59)

(with the comment of the run above)

### method `ReDefinition.Diagnostics.DiagnosticsContent.ChangedChip(int)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L62)

"Changed (3)": the text is made when the count changes.

### method `ReDefinition.Diagnostics.DiagnosticsContent.StarFor(string,bool)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L73)

The star: the glyph and the tooltip of a pinned or an unpinned option.

### method `ReDefinition.Diagnostics.DiagnosticsContent.MarkerFor(DebugPersistence)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L81)

The marker of a persistence: saved, session or restart.

### method `ReDefinition.Diagnostics.DiagnosticsContent.PageEntry(DebugCategory,int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L93)

The page's entry in the list: its title, with the number of its options that pass
when a filter is on (count above 0). The text is made when that number changes.

### method `ReDefinition.Diagnostics.DiagnosticsContent.SegmentOf(GUIStyle,string,float)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L114)

A segment as wide as its label in the style, not under the minimum, measured once per label.

### method `ReDefinition.Diagnostics.DiagnosticsContent.RowOf(string)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L125)

The option's row contents, made on first use.

### method `ReDefinition.Diagnostics.DiagnosticsContent.Label(DebugOption)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L137)

The option's label as it reads now (a count-down changes it) and its tooltip.

### method `ReDefinition.Diagnostics.DiagnosticsContent.Chip(DebugOption,string)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L147)

The option's chip: its label, and under the pointer why it is greyed out or what it is.

## class `ReDefinition.Diagnostics.DiagnosticsContent.Segment`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L13)

A segment's text as wide as it needs and not under the minimum.

## class `ReDefinition.Diagnostics.DiagnosticsContent.Row`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs#L21)

What one option's row and chip draw with.

