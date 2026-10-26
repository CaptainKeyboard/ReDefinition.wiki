# src/Diagnostics/ReDefinitionAddon.Diagnostics.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L17)

The add-on's part for its diagnostics window (IMGUI), the shell: a live strip at
the top (ReDefinitionAddon.DiagnosticsLiveStrip), the pages' list on the left, the
selected page on the right (DiagnosticsPages, DiagnosticsMods), the pinned options
at the foot. The window's options are data (DiagnosticsOptions); their rows are
drawn by DiagnosticsRows.

### field `ReDefinition.ReDefinitionAddon.windowVisible`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L20)

Whether the diagnostics window is open.

### constant `ReDefinition.ReDefinitionAddon.ContextFailedText`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L23)

The note where frame generation is on but the proxy could not make its context.

### method `ReDefinition.ReDefinitionAddon.ContextFailedNote`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L27)

ContextFailedText, with the way out once the proxy no longer tries.

### constant `ReDefinition.ReDefinitionAddon.WindowWidth`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L35)

The window's size as made, and the width of the pages' list on its left.

### constant `ReDefinition.ReDefinitionAddon.WindowHeight`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.CategoryWidth`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L37)

(with the comment of the run above)

### property `ReDefinition.ReDefinitionAddon.ShownHeight`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L40)

As tall as it is made, but within the screen (at 1080p 600 fits).

### constant `ReDefinition.ReDefinitionAddon.SearchControl`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L45)

The search field's IMGUI control name, and the name of the keyboard lock it holds while typed into.

### constant `ReDefinition.ReDefinitionAddon.TypingLock`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L46)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.category`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L51)

The page shown; changed at the next layout pass (ApplyPendingChanges), as
everything that changes which controls the window holds: IMGUI needs the same
controls in the layout and in the event that follows it.

### field `ReDefinition.ReDefinitionAddon.paneScroll`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L52)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.previewMode`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L55)

Closed by default: the motion and depth previews read the image back from the GPU and
cost frame rate while they are shown -- which is while their page is.

### field `ReDefinition.ReDefinitionAddon.hostStackMessage`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L56)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.typedQuery`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L59)

The search and the "Changed" filter: what is typed, and what the pages show.

### field `ReDefinition.ReDefinitionAddon.query`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L60)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.changedOnly`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L61)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.searchTyping`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L62)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.searchRect`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L63)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pendingCategory`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L67)

The changes the events ask for, made at the next layout pass (ApplyPendingChanges): the page to show, the
option to pin or unpin, the "Changed" filter to flip, and the reset of every switch.

### field `ReDefinition.ReDefinitionAddon.pendingPin`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L68)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pendingChangedToggle`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L69)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pendingReset`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L70)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.window`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L73)

The window's place and size, its IMGUI id, the styles made from KSP's skin, and the tooltip under the pointer.

### field `ReDefinition.ReDefinitionAddon.windowId`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L74)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.styles`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L75)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.tooltipNow`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L76)

(with the comment of the run above)

### property `ReDefinition.ReDefinitionAddon.FilterActive`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L79)

Whether a search or the "Changed" filter narrows what the pages show.

### field `ReDefinition.ReDefinitionAddon.pageLists`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L87)

The lists the pages draw, made when first asked in a layout pass and kept for the
events of that pass: the layout and the repaint must see the same rows, and the
lists are not built again for each. Dropped at the start of every layout pass.

### field `ReDefinition.ReDefinitionAddon.resultLists`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L88)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.passCounts`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L89)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.foundList`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L90)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pinnedList`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L91)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.contextFailing`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L94)

Frame generation's context failure, as the layout pass found it: a call into the
proxy per event, and the note is a control, so the repaint must not ask again.

### field `ReDefinition.ReDefinitionAddon.contextFailingAny`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L95)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.ForgetLists`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L98)

Drops the lists kept for the last layout pass, and asks the proxy afresh whether the context failed.

### method `ReDefinition.ReDefinitionAddon.OptionsOf(DebugCategory)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L110)

The options a page shows.

### method `ReDefinition.ReDefinitionAddon.Found`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L118)

The options that pass the search and the "Changed" filter, from every page.

### method `ReDefinition.ReDefinitionAddon.FoundOn(DebugCategory)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L124)

Those of them that are on this page.

### method `ReDefinition.ReDefinitionAddon.PassCount(DebugCategory)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L136)

How many of the page's options pass the search and the filter, counted once per layout pass.

### method `ReDefinition.ReDefinitionAddon.Pinned`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L144)

The pinned options, for the window's foot, made once per layout pass.

### method `ReDefinition.ReDefinitionAddon.ToggleWindow`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L150)

Opens or closes the window; closing it gives the keyboard back.

### method `ReDefinition.ReDefinitionAddon.ShowDiagnostics`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L159)

From the settings window's Diagnostics button.
Opens on the page where the upscaler's options live; a window already open stays
on its page.

### method `ReDefinition.ReDefinitionAddon.OnGUI`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L174)

Drawn with KSP's own IMGUI skin, as RemoteTech, Parallax and TUFX draw
their windows. HUDReplacer patches that skin's getter and replaces its
textures by name: window, button, toggle, label, slider, scrollbars
(Patches/HighLogic\_Skin.cs there). So a UI theme such as ZTheme reaches
this window for every texture it ships under those names. Unity resets
GUI.skin to its default before every OnGUI (GUIUtility.BeginGUI) and hands
the skin current at GUILayout.Window to the window function, so setting it
here is enough. The cached styles copy HighLogic.Skin, never Unity's
default.

### method `ReDefinition.ReDefinitionAddon.DrawWindow(int)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L209)

The window's content: the live strip, the pages' list beside the page, and the foot.

### method `ReDefinition.ReDefinitionAddon.ApplyPendingChanges`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L234)

The changes the last events asked for, made where the layout starts.

### method `ReDefinition.ReDefinitionAddon.DrawCategoryList`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L271)

The pages, as a list of toggle buttons; with a search or the "Changed" filter
each says how many of its options pass.

### field `ReDefinition.ReDefinitionAddon.Pages`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L289)

The pages in the order the list shows them.

### method `ReDefinition.ReDefinitionAddon.DrawPane`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L298)

The selected page, scrolling by itself; while a search or the "Changed" filter is on,
every option that passes, from all the pages (the page of other mods' lines
filters its own lines).

### method `ReDefinition.ReDefinitionAddon.DrawFoot`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L319)

The window's foot: the pinned options as compact toggles, and Close.

### method `ReDefinition.ReDefinitionAddon.EndOfWindow`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L334)

After the controls: the tooltip under the pointer, and the keyboard.

### method `ReDefinition.ReDefinitionAddon.EndTypingByEvent(Event)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L350)

A click anywhere but in the search field, inside the window or outside it, ends
the typing; so do Escape and Return in it. Asked before the window function. The
controls of the window are FocusType.Passive and use the click, so IMGUI leaves
the keyboard control on the field (UiHygiene.Typing). The field would then be typed
into, with KSP's keys locked, until another text field is clicked.

### method `ReDefinition.ReDefinitionAddon.DrawTooltip`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L364)

The tooltip box beside the pointer, kept inside the window.

### method `ReDefinition.ReDefinitionAddon.SetTyping(bool)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L378)

The search field has the keyboard: KSP's own keys stay quiet, and the add-on's
hotkeys (HandleHotkeys) too.

### method `ReDefinition.ReDefinitionAddon.ReleaseTyping`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L386)

Takes the keyboard from the search field where it had it.

### property `ReDefinition.ReDefinitionAddon.DiagnosticsTyping`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L394)

Whether the diagnostics window's search field has the keyboard.

### method `ReDefinition.ReDefinitionAddon.ProbeDiagnostics(string)`

[line 404](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs#L404)

The scene probe's way in: the window opened on a page, with a search, the filter, a
pin or a switch set, so that a shot shows it (-redefinitionProbeDiagnostics). Commands
separated by commas: show, hide, category=&lt;page&gt;, list=&lt;state|registrations|code&gt;,
search=&lt;text&gt;, changed=&lt;1|0&gt;, pin=&lt;id&gt;, set=&lt;id&gt;:&lt;value&gt;, technique=&lt;name&gt;, reset.
Returns what it did, for the log.

