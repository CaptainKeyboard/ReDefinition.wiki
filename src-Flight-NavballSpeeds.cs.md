# src/Flight/NavballSpeeds.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs)

### class `ReDefinition.Flight.NavballSpeeds`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L21)

The vessel's vertical and horizontal speed under the navball's SAS modes, on
its left: two fields as wide as the modes' block and a little more, one
under the other, each a dark rounded plate of our own with a label, V or H,
and the value in metres per second -- copies of the heading field's two
texts (HeadingFrame: Label\_HDG and TextHeading; sharedassets7), so that they
have the navball's font and colours. The heading field's own picture is
not used: a theme draws its plate into the navball's frame. The values are
the surface speed's parts, as KSP's vessel gives them (Vessel.verticalSpeed,
Vessel.horizontalSrfSpeed). The fields hang where the heading field does,
so they move and hide with the navball.

### field `ReDefinition.Flight.NavballSpeeds.vertical`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L25)

The values of the two fields, V and H; null until they are made.

### field `ReDefinition.Flight.NavballSpeeds.horizontal`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L26)

(with the comment of the run above)

### method `ReDefinition.Flight.NavballSpeeds.Start`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L30)

Waits for the navball and its SAS modes' layout, then puts the two fields under the modes, made from the heading
field's texts.

### method `ReDefinition.Flight.NavballSpeeds.OnScreen(TextMeshProUGUI,Camera)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L88)

A field's plate on the screen: x from-to, y from-to.

### constant `ReDefinition.Flight.NavballSpeeds.Height`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L101)

A field's height, the gap over it, and how far it reaches beyond the SAS
buttons on either side.

### constant `ReDefinition.Flight.NavballSpeeds.Gap`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L102)

(with the comment of the run above)

### constant `ReDefinition.Flight.NavballSpeeds.Overhang`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Flight.NavballSpeeds.Plate`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L104)

(with the comment of the run above)

### method `ReDefinition.Flight.NavballSpeeds.Field(Transform,string,RectTransform,Vector3,float)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L108)

A field centred at `at` in the frame's units: the plate, the label at its
left and the value filling the rest, right-aligned.

### field `ReDefinition.Flight.NavballSpeeds.rounded`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L163)

A white plate with corners rounded by 5 texels, to be sliced.

### method `ReDefinition.Flight.NavballSpeeds.Rounded`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L166)

The plate, made once.

### constant `ReDefinition.Flight.NavballSpeeds.Interval`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L194)

The speeds as last written, rounded as shown: the text is made anew only when
one of them changes, and at most every Interval seconds. Climbing or
falling at 20 m/s^2, the tenths change by 0.33 m/s from frame to frame at
60 fps, which would make it anew in every frame, faster than digits read.

### field `ReDefinition.Flight.NavballSpeeds.verticalShown`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L195)

(with the comment of the run above)

### field `ReDefinition.Flight.NavballSpeeds.horizontalShown`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L196)

(with the comment of the run above)

### field `ReDefinition.Flight.NavballSpeeds.next`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L197)

(with the comment of the run above)

### method `ReDefinition.Flight.NavballSpeeds.LateUpdate`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L200)

Every Interval: both fields written again where their shown value changed.

### method `ReDefinition.Flight.NavballSpeeds.Show(TextMeshProUGUI,double,double)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L210)

Writes the speed into the field where it reads differently from `before`, which it then holds.

### method `ReDefinition.Flight.NavballSpeeds.Speed(double)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/NavballSpeeds.cs#L219)

"12.3m/s" below 100, "123m/s" above, as KSP's speed display writes it.

