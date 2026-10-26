# src/Settings/ProfileValue.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs)

### class `ReDefinition.Settings.ProfileValue`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L15)

A value in a profile's MODULE node that differs by the graphics card:

dlssModel = K (Rtx20 Rtx30), Default

The alternatives stand in order, each with the classes it is for in
brackets (GpuClass, by name, case aside); one without a list is for every
other card and stands last. A card that none is for gets no value, and the
setting stays as it is.

### class `ReDefinition.Settings.ProfileValue.Alternative`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L18)

One alternative: its value and the classes of card it is for.

### field `ReDefinition.Settings.ProfileValue.Alternative.Value`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L21)

The value the setting takes on such a card.

### field `ReDefinition.Settings.ProfileValue.Alternative.Classes`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L23)

The classes of card it is for; empty: every card.

### method `ReDefinition.Settings.ProfileValue.Alternative.Takes(GpuClass)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L26)

Whether the alternative is for the card: listed, or for every card.

### method `ReDefinition.Settings.ProfileValue.Parse(string,string)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L33)

The alternatives of a value; null with the reason in `problem` where it is no such list.

### method `ReDefinition.Settings.ProfileValue.Resolve(List<Alternative>,GpuClass)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileValue.cs#L94)

The value for a card, or null where none of the alternatives is for it.

