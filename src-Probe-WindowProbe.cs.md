# src/Probe/WindowProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs)

## class `ReDefinition.Probe.WindowProbe`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L25)

-redefinitionProbeWindow "step;step;...": the settings window as the player uses it, for shots of what it
shows. The tooltips are among them, which KSP shows where the pointer rests, so the pointer is moved there.
The step open=&lt;tab&gt;[@&lt;0..1&gt;] puts the window on that tab, scrolled (1 the top, 0 the bottom).
The step set=&lt;module&gt;.&lt;key&gt;:&lt;value&gt; sets a row as a click sets it (nothing applied yet).
The step accept presses Accept, as its button.
The step hover=&lt;text&gt;[#n] puts the pointer on the n-th button (from the top) whose text is that.
The step hoverrow=&lt;row title&gt; puts the pointer on the control of the row of that name.
The step click=&lt;text&gt; clicks a button of that text (a dialog's).
The step shot=&lt;name&gt; takes a shot, &lt;shot&gt;-win-&lt;name&gt;.png.

### method `ReDefinition.Probe.WindowProbe.SetCursorPos(int,int)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L28)

Puts the cursor onto a desktop point.

### method `ReDefinition.Probe.WindowProbe.Run(string,string,string)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L32)

Runs the steps in turn, each logged, with a pause after each for the window to follow.

### method `ReDefinition.Probe.WindowProbe.Buttons(string)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L96)

The buttons whose text is the one given, top first.

### method `ReDefinition.Probe.WindowProbe.Hover(string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L110)

The pointer onto the n-th button (#n, from 1, the first where none is given) whose text is the one given.

### method `ReDefinition.Probe.WindowProbe.HoverRow(string)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L121)

The slider or toggle beside a row's name.

### method `ReDefinition.Probe.WindowProbe.Click(string)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L137)

Clicks the topmost button of that text, or switches on a toggle button of it; false where there is none.

### method `ReDefinition.Probe.WindowProbe.ScreenOf(Transform)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L157)

Where a UI element stands on the screen, Unity's way (from the bottom left).

### method `ReDefinition.Probe.WindowProbe.PointAt(Transform)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L164)

The pointer onto a UI element's place on the screen.

### method `ReDefinition.Probe.WindowProbe.StripTags(string)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs#L172)

A label's text without its rich-text tags.

