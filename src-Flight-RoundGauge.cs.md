# src/Flight/RoundGauge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs)

### enum `ReDefinition.Flight.GaugeMode`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L19)

What the round gauge shows (docs/player/navball.md). Auto takes the one for
the situation the flight panel works out (FlightProfiles.Held).

### enum member `ReDefinition.Flight.GaugeMode.Auto`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L23)

Auto: the situation's figure; the stage's burn time; the manoeuvre's burn; the time to impact; the closing speed
to the target; the angle of attack.

### enum member `ReDefinition.Flight.GaugeMode.Stage`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L24)

(with the comment of the run above)

### enum member `ReDefinition.Flight.GaugeMode.Burn`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L25)

(with the comment of the run above)

### enum member `ReDefinition.Flight.GaugeMode.Impact`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L26)

(with the comment of the run above)

### enum member `ReDefinition.Flight.GaugeMode.Closing`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L27)

(with the comment of the run above)

### enum member `ReDefinition.Flight.GaugeMode.Attack`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L28)

(with the comment of the run above)

### class `ReDefinition.Flight.RoundGauge`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L69)

KSP's vertical speed gauge made a digital gauge: the vertical speed stands
at the navball (NavballSpeeds). The gauge (GaugeVerticalSpeed under the top
frame's altimeter, 83 by 85: its picture with the dial's face, scale and
bezel, a needle, a knob, the label "VERT SPD" and the sink rate light;
sharedassets7) keeps its bezel and its light. Its picture is read as it
stands, the theme's where one replaces it, and its face painted over in the
face's own colour up to the bezel; needle, knob and label are switched off.
On the face: a lit arc of three quarters of a circle, open at the bottom,
filled from its left end as far as the value goes, with a dot at its tip,
over a dim track; the mode's name, the value, and "AUTO" while the gauge
follows the situation.

As FAA AC 23.1311-1C has an electronic dial (9.4, 17.6, 22.7): the digits
and the arc give the same value, the arc on a scale fixed for the mode, so
that the margin to a limit shows at a glance; the limits as marks on the
scale, amber for caution and red for warning, and a limit that moves with
the flight (the moment to brake, a safe closing speed) as a tick on it; the
arc white while the value is fine, amber or red inside those bands. Where
the values span a wide range, the scale is logarithmic, as a vertical speed
indicator's is: fine near zero, compressed high up. The arc moves to a new
value within a fraction of a second.

A click on the gauge goes to the next mode, a right-click to the one
before; the face lights up under the mouse. The mode is kept
(PluginData/gauge.cfg). The gauge is a Button, as the altimeter's mode
switch beside it is (AltitudeModeButton: a clear Image with a Button;
sharedassets7): the frame both stand in (SlideFrameParent) has an
XSelectable, which takes a pointer's press from any child that has no
handler for it, and Unity sends a click only to the object that took the
press (StandaloneInputModule: pointerPress == the click's handler;
decompiled). A Button takes the press itself. Its colour tint lights the
track, as it lights any button.

The figures are worked out from plain numbers in GaugeReadings, which is
tested; here they are read from the game. The gauge watches itself in
flight (Watch): every ten seconds and at each change of figure it writes
what it shows into the log, and once per stage a warning where the stage's
arc leaves the digits.

### constant `ReDefinition.Flight.RoundGauge.Interval`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L73)

How often, in seconds, the figure is read again; the arc moves every frame.

### constant `ReDefinition.Flight.RoundGauge.Face`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L77)

How far out the face reaches, as a share of the bezel's outer radius:
ZTheme's bezel starts just beyond, KSP's a little further out (read
from both pictures).

### constant `ReDefinition.Flight.RoundGauge.Sweep`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L79)

The arc: three quarters of a circle, 3 wide, 1.5 inside the face's edge.

### constant `ReDefinition.Flight.RoundGauge.ArcWidth`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L80)

(with the comment of the run above)

### constant `ReDefinition.Flight.RoundGauge.ArcInset`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.Fine`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L84)

The arc's colours: fine, close to a limit (amber), past it (red).

### field `ReDefinition.Flight.RoundGauge.Close`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.Past`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L86)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.Track`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L89)

The track at its brightest, pressed; the Button's tint shows a third of
it at rest and two thirds under the mouse.

### field `ReDefinition.Flight.RoundGauge.CautionBand`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.WarningBand`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.title`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L96)

On the face: the mode's name, the value and AUTO; the track, the caution and warning bands and the arc; the limit's
tick and the arc's tip; the arc's radius and the dial's middle on the gauge; the label's dim colour; when the
figure is read next; the arc's fill as shown and as wanted, and its colour.

### field `ReDefinition.Flight.RoundGauge.value`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.auto`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.track`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.caution`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.warning`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.arc`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.mark`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.markImage`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.tip`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.tipImage`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.radius`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.middle`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.dim`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.next`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.shownFill, wantedFill`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.wantedColour`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.mode`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L115)

What the gauge shows, kept across flights in gauge.cfg.

### method `ReDefinition.Flight.RoundGauge.Start`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L119)

Waits for KSP's vertical speed gauge, paints its face over and builds the digital gauge on it; KSP's gauge stays
as it is where its label or picture is not found, or the navball does not show the vertical speed.

### field `ReDefinition.Flight.RoundGauge.blankFrom`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L222)

The painted picture, kept for the next flight scene: the gauge's own
picture is the same there.

### field `ReDefinition.Flight.RoundGauge.blankSprite`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L223)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.blankCentre`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L224)

(with the comment of the run above)

### field `ReDefinition.Flight.RoundGauge.blankReach`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L225)

(with the comment of the run above)

### method `ReDefinition.Flight.RoundGauge.BlankKnown(Sprite)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L229)

Whether the painted picture is at hand for this sprite: the gauge's own
picture it was painted from, or the painted one already on the gauge.

### method `ReDefinition.Flight.RoundGauge.Blank(Image,Color32[],int,int,Vector2,float)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L238)

The gauge's picture with its face painted over, where the dial's middle
lies off the picture's, as a share of its size, and how far the face
reaches, as a share of its width; false where the picture cannot be
read. The dial is the picture's opaque part: its middle is that part's.

### method `ReDefinition.Flight.RoundGauge.Ring(Transform,string,Vector2)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L295)

A ring on the face, filled clockwise from its lower left (Image's radial
fill starts at the bottom; the ring is turned by an eighth).

### method `ReDefinition.Flight.RoundGauge.Band(Image,double[])`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L315)

A band of the scale on the track, from one share of it to another; none
for null.

### method `ReDefinition.Flight.RoundGauge.Tick(Transform)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L328)

A limit's tick across the arc.

### method `ReDefinition.Flight.RoundGauge.On(float,float)`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L342)

Where a share of the scale lies on the arc's middle line, and at which
angle, clockwise from the top.

### method `ReDefinition.Flight.RoundGauge.Dot(Transform)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L350)

The dot at the arc's tip.

### field `ReDefinition.Flight.RoundGauge.annuli`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L363)

The rings made, by their inner edge.

### method `ReDefinition.Flight.RoundGauge.Annulus(float)`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L367)

A white ring, its inner edge at `inner` of its radius (0 for a disc),
its edges smoothed over a texel; made once per `inner`.

### method `ReDefinition.Flight.RoundGauge.MakeAnnulus(float)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L377)

Draws the ring into a texture of 128 texels square.

### method `ReDefinition.Flight.RoundGauge.Copy(TextMeshProUGUI,string,Vector2,float,float,Color)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L398)

A copy of the gauge's label, `width` wide, centred on `at` from the
gauge's middle.

### method `ReDefinition.Flight.RoundGauge.Step(int)`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L422)

To the mode `by` steps on, round the list, kept at once.

### method `ReDefinition.Flight.RoundGauge.Update`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L433)

Every frame the arc moves towards the value; every Interval the figure is read again for the mode shown, with its
bands, tick, colour and texts.

### field `ReDefinition.Flight.RoundGauge.tooltip`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L482)

The tooltip over the gauge, naming what it shows.

### method `ReDefinition.Flight.RoundGauge.Name(GaugeMode)`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L485)

The figure's name for the tooltip.

### method `ReDefinition.Flight.RoundGauge.Title(GaugeMode)`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L499)

The mode's name on the face, in capitals.

### property `ReDefinition.Flight.RoundGauge.Path`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L515)

Where the mode is kept.

### method `ReDefinition.Flight.RoundGauge.Load`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L521)

The mode kept; Auto where none is, or it cannot be read.

### method `ReDefinition.Flight.RoundGauge.Save`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L536)

Keeps the mode in the file.

### class `ReDefinition.Flight.GaugeRightClick`

[line 548](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L548)

The right mouse button on the round gauge's Button, which itself answers
the left one only.

### field `ReDefinition.Flight.GaugeRightClick.Pressed`

[line 551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L551)

Told on a right-click.

### method `ReDefinition.Flight.GaugeRightClick.OnPointerClick(PointerEventData)`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/RoundGauge.cs#L554)

A right-click on the gauge tells Pressed.

