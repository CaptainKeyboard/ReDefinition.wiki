# src/Flight/StageGroupFields.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs)

### class `ReDefinition.Flight.StageGroupFields`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L13)

KSP's private fields of a stage in the staging list (StageGroup), read and
written without a FieldInfo's boxing: several are read for every stage in
every frame. Null where KSP has no such field.

### field `ReDefinition.Flight.StageGroupFields.Infos`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L17)

The stage's info rows; its info panel's width, whether it is shown and whether it slides, and its layout; the
stage's add and delete buttons in the editor; and its delta-v heading.

### field `ReDefinition.Flight.StageGroupFields.PanelWidth`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Flight.StageGroupFields.PanelShown`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Flight.StageGroupFields.PanelSliding`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Flight.StageGroupFields.Panel`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Flight.StageGroupFields.AddButton`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Flight.StageGroupFields.DeleteButton`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Flight.StageGroupFields.DeltaVHeading`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L25)

(with the comment of the run above)

### method `ReDefinition.Flight.StageGroupFields.Ref(string)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageGroupFields.cs#L28)

A ref to KSP's private field of that name; null where StageGroup has none such or it cannot be reached.

