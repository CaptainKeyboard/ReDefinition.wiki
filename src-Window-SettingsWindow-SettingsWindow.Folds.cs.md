# src/Window/SettingsWindow/SettingsWindow.Folds.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L12)

Groups that open and fold, for the long tabs -- Gameplay, Axes, Devices --
as the Keys tab's sections do: a header button with the group's name, and
the rows shown only while it is open. The first
group of a tab is open at first, the others folded; kept as the player
left them for the run.

### field `ReDefinition.Window.SettingsWindow.openFolds`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L15)

The folds open now, and those built once already, by tab and title: kept for the run.

### field `ReDefinition.Window.SettingsWindow.knownFolds`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L16)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.Folding(SettingCategory)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L19)

Whether the tab's groups fold: the long ones.

### field `ReDefinition.Window.SettingsWindow.RowMatchesCall`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L27)

Asked for every header in every frame while searching: made once, where the
method group would be a new delegate each time.

### method `ReDefinition.Window.SettingsWindow.FoldOpen(string)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L30)

Whether the fold is open.

### method `ReDefinition.Window.SettingsWindow.AddFold(List<DialogGUIBase>,SettingCategory,string,List<DialogGUIBase>,bool)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Folds.cs#L36)

A group's rows under its header: each row shown only while the group is open.

