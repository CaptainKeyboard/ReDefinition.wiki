# src/Window/TabScrollList.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs)

### class `ReDefinition.Window.TabScrollList`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L22)

The settings window's scroll list, which every tab's page shares.

KSP's DialogGUIScrollList (decompiled) puts its content into a ScrollRect
and sets the scroll position to the top only as it is made and resized.
KSP's DialogGUIContentSizer, which would size that content, turns its
ContentSizeFitter on only while the page is taller than the view and off
again once one fits, leaving the content at the height it last had: a
shorter page after a taller one slides down, and at first rows of more than
one line are squeezed onto each other. Here a
fitter of the list's own keeps the content at its page's height, always,
and the content hangs from the top -- Unity's ScrollRect places content
smaller than its view by the content's pivot (ScrollRect.AdjustBounds). A
new tab starts at the top once its page has been laid out (a few frames:
the page switches in DialogGUIBase.Update, its size follows in the layout
pass after).

### constant `ReDefinition.Window.TabScrollList.TopFrames`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L25)

For how many frames a new tab is put back to the top, and how many of them are left.

### field `ReDefinition.Window.TabScrollList.toTop`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Window.TabScrollList.ProbePosition`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L30)

The probe's shot of a page's lower part (-redefinitionProbeSettingsWindowScroll): the
normalized position to hold for the first frames, 1 the top and 0 the bottom; null for none.

### field `ReDefinition.Window.TabScrollList.probeFrames`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L31)

(with the comment of the run above)

### constructor `ReDefinition.Window.TabScrollList.TabScrollList(Vector2,DialogGUILayoutBase)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L34)

A vertical scroll list of that size over the pages' layout.

### method `ReDefinition.Window.TabScrollList.Create(Stack<Transform>,UISkinDef)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L40)

Makes the list as KSP does, then hangs its content from the top with a fitter that keeps it at the page's height.

### method `ReDefinition.Window.TabScrollList.ToTop`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L61)

From the tab's toggle, as another tab is chosen.

### method `ReDefinition.Window.TabScrollList.Update`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/TabScrollList.cs#L67)

Holds the probe's position for its first frames, else puts a new tab back to the top while its frames last.

