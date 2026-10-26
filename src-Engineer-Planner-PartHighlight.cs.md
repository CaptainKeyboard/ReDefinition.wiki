# src/Engineer/Planner/PartHighlight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs)

### class `ReDefinition.Engineer.PartHighlight`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L13)

Marks parts on the vessel in the editor, each in its own colour, with
KSP's own part highlighter: always on in that colour while marked, back to
KSP's default (on mouse-over) after. Part.SetHighlightType,
SetHighlightColor and SetHighlightDefault, decompiled. One marker at a time:
whichever marks parts last takes the other's marks away. While the pointer
is on a part of the vessel (Mouse.HoveredPart), nothing is marked, and KSP
highlights as it does without the mod. A marker whose marks are taken away is told (Lost).

### field `ReDefinition.Engineer.PartHighlight.current`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L16)

The marker whose marks show now; whether the pointer taking them away went to the log; this marker's parts and colours.

### field `ReDefinition.Engineer.PartHighlight.pointerLogged`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartHighlight.marked`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Engineer.PartHighlight.Lost`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L22)

Told when the marks are taken away: by the pointer on a part, or by
another marker.

### method `ReDefinition.Engineer.PartHighlight.Show(IDictionary<Part,Color>)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L25)

Marks these parts in their colours, in place of whatever was marked; none, or the pointer on a part, clears the marks.

### method `ReDefinition.Engineer.PartHighlight.Refresh`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L53)

Every frame: in the game the mark went when the pointer passed over a
marked part, so whatever turns a part's highlight off or recolours
it, the mark is put back at once.

### method `ReDefinition.Engineer.PartHighlight.Apply(Part,Color)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L71)

The part's highlight always on, in the colour.

### method `ReDefinition.Engineer.PartHighlight.Holds(Part,Color)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L79)

Whether the part still shows the mark in that colour.

### method `ReDefinition.Engineer.PartHighlight.PointerOnPart`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L85)

The pointer on a part of the vessel, not on a window or list over it.

### method `ReDefinition.Engineer.PartHighlight.Lose`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L93)

The marks go, and the marker is told.

### method `ReDefinition.Engineer.PartHighlight.Clear`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L101)

The marked parts' highlights back to KSP's default.

### method `ReDefinition.Engineer.PartHighlight.Same(IDictionary<Part,Color>)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PartHighlight.cs#L113)

The same parts in the same colours, each still marked: KSP's editor
puts a part's highlight back to its default when it is attached or
re-rooted (EditorLogic.highlightSelected, decompiled), and the mark is
set again.

