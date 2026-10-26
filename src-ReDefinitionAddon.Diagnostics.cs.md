# src/ReDefinitionAddon.Diagnostics.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs)

### class `ReDefinition.ReDefinitionAddon`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L16)

The add-on's part for its diagnostics window (IMGUI), the shell: a live strip at
the top (ReDefinitionAddon.DiagnosticsLiveStrip), the pages' list on the left, the
selected page on the right (DiagnosticsPages, DiagnosticsMods), the pinned options
at the foot. The window's options are data (DiagnosticsOptions); their rows are
drawn by DiagnosticsRows.

### field `ReDefinition.ReDefinitionAddon.windowVisible`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L19)

Whether the diagnostics window is open.

### constant `ReDefinition.ReDefinitionAddon.ContextFailedText`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L22)

The note where frame generation is on but the proxy could not make its context.

### method `ReDefinition.ReDefinitionAddon.ContextFailedNote`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L26)

ContextFailedText, with the way out once the proxy no longer tries.

### constant `ReDefinition.ReDefinitionAddon.WindowWidth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L34)

The window's size as made, and the width of the pages' list on its left.

### constant `ReDefinition.ReDefinitionAddon.WindowHeight`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.CategoryWidth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L36)

(with the comment of the run above)

### property `ReDefinition.ReDefinitionAddon.ShownHeight`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L39)

As tall as it is made, but within the screen (at 1080p 600 fits).

### constant `ReDefinition.ReDefinitionAddon.SearchControl`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L44)

The search field's IMGUI control name, and the name of the keyboard lock it holds while typed into.

### constant `ReDefinition.ReDefinitionAddon.TypingLock`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L45)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.category`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L50)

The page shown; changed at the next layout pass (ApplyPendingChanges), as
everything that changes which controls the window holds: IMGUI needs the same
controls in the layout and in the event that follows it.

### field `ReDefinition.ReDefinitionAddon.paneScroll`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L51)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.previewMode`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L54)

Closed by default: the motion and depth previews read the image back from the GPU and
cost frame rate while they are shown -- which is while their page is.

### field `ReDefinition.ReDefinitionAddon.hostStackMessage`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L55)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.typedQuery`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L58)

The search and the "Changed" filter: what is typed, and what the pages show.

### field `ReDefinition.ReDefinitionAddon.query`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L59)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.changedOnly`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L60)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.searchTyping`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L61)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.searchRect`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L62)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pendingCategory`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L66)

The changes the events ask for, made at the next layout pass (ApplyPendingChanges): the page to show, the
option to pin or unpin, the "Changed" filter to flip, and the reset of every switch.

### field `ReDefinition.ReDefinitionAddon.pendingPin`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L67)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pendingChangedToggle`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L68)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pendingReset`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L69)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.window`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L72)

The window's place and size, its IMGUI id, the styles made from KSP's skin, and the tooltip under the pointer.

### field `ReDefinition.ReDefinitionAddon.windowId`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L73)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.styles`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L74)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.tooltipNow`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L75)

(with the comment of the run above)

### property `ReDefinition.ReDefinitionAddon.FilterActive`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L78)

Whether a search or the "Changed" filter narrows what the pages show.

### field `ReDefinition.ReDefinitionAddon.pageLists`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L86)

The lists the pages draw, made when first asked in a layout pass and kept for the
events of that pass: the layout and the repaint must see the same rows, and the
lists are not built again for each. Dropped at the start of every layout pass.

### field `ReDefinition.ReDefinitionAddon.resultLists`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L87)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.passCounts`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L88)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.foundList`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L89)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.pinnedList`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L90)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.contextFailing`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L93)

Frame generation's context failure, as the layout pass found it: a call into the
proxy per event, and the note is a control, so the repaint must not ask again.

### field `ReDefinition.ReDefinitionAddon.contextFailingAny`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L94)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.ForgetLists`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L97)

Drops the lists kept for the last layout pass, and asks the proxy afresh whether the context failed.

### method `ReDefinition.ReDefinitionAddon.OptionsOf(DebugCategory)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L109)

The options a page shows.

### method `ReDefinition.ReDefinitionAddon.Found`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L117)

The options that pass the search and the "Changed" filter, from every page.

### method `ReDefinition.ReDefinitionAddon.FoundOn(DebugCategory)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L123)

Those of them that are on this page.

### method `ReDefinition.ReDefinitionAddon.PassCount(DebugCategory)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L135)

How many of the page's options pass the search and the filter, counted once per layout pass.

### method `ReDefinition.ReDefinitionAddon.Pinned`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L143)

The pinned options, for the window's foot, made once per layout pass.

### method `ReDefinition.ReDefinitionAddon.ToggleWindow`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L149)

Opens or closes the window; closing it gives the keyboard back.

### method `ReDefinition.ReDefinitionAddon.ShowDiagnostics`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L158)

From the settings window's Diagnostics button.
Opens on the page where the upscaler's options live; a window already open stays
on its page.

### method `ReDefinition.ReDefinitionAddon.OnGUI`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L173)

Drawn with KSP's own IMGUI skin, as RemoteTech, Parallax and TUFX draw
their windows. HUDReplacer patches that skin's getter and replaces its
textures by name -- window, button, toggle, label, slider, scrollbars
(Patches/HighLogic\_Skin.cs there) -- so a UI theme such as ZTheme reaches
this window for every texture it ships under those names. Unity resets
GUI.skin to its default before every OnGUI (GUIUtility.BeginGUI) and hands
the skin current at GUILayout.Window to the window function, so setting it
here is enough. The cached styles copy HighLogic.Skin, never Unity's
default.

### method `ReDefinition.ReDefinitionAddon.DrawWindow(int)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L208)

The window's content: the live strip, the pages' list beside the page, and the foot.

### method `ReDefinition.ReDefinitionAddon.ApplyPendingChanges`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L233)

The changes the last events asked for, made where the layout starts.

### method `ReDefinition.ReDefinitionAddon.DrawCategoryList`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L270)

The pages, as a list of toggle buttons; with a search or the "Changed" filter
each says how many of its options pass.

### field `ReDefinition.ReDefinitionAddon.Pages`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L288)

The pages in the order the list shows them.

### method `ReDefinition.ReDefinitionAddon.DrawPane`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L297)

The selected page, scrolling by itself; while a search or the "Changed" filter is on,
every option that passes, from all the pages (the page of other mods' lines
filters its own lines).

### method `ReDefinition.ReDefinitionAddon.DrawFoot`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L318)

The window's foot: the pinned options as compact toggles, and Close.

### method `ReDefinition.ReDefinitionAddon.EndOfWindow`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L333)

After the controls: the tooltip under the pointer, and the keyboard.

### method `ReDefinition.ReDefinitionAddon.EndTypingByEvent(Event)`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L349)

A click anywhere but in the search field, inside the window or outside it, ends
the typing; so do Escape and Return in it. Asked before the window function: the
controls of the window are FocusType.Passive and use the click, so IMGUI leaves
the keyboard control on the field (UiHygiene.Typing) and the field would be typed
into, with KSP's keys locked, until another text field is clicked.

### method `ReDefinition.ReDefinitionAddon.DrawTooltip`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L363)

The tooltip box beside the pointer, kept inside the window.

### method `ReDefinition.ReDefinitionAddon.SetTyping(bool)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L377)

The search field has the keyboard: KSP's own keys stay quiet, and the add-on's
hotkeys (HandleHotkeys) too.

### method `ReDefinition.ReDefinitionAddon.ReleaseTyping`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L385)

Takes the keyboard from the search field where it had it.

### property `ReDefinition.ReDefinitionAddon.DiagnosticsTyping`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L393)

Whether the diagnostics window's search field has the keyboard.

### method `ReDefinition.ReDefinitionAddon.ProbeDiagnostics(string)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.Diagnostics.cs#L403)

The scene probe's way in: the window opened on a page, with a search, the filter, a
pin or a switch set, so that a shot shows it (-redefinitionProbeDiagnostics). Commands
separated by commas: show, hide, category=&lt;page&gt;, list=&lt;state|registrations|code&gt;,
search=&lt;text&gt;, changed=&lt;1|0&gt;, pin=&lt;id&gt;, set=&lt;id&gt;:&lt;value&gt;, technique=&lt;name&gt;, reset.
Returns what it did, for the log.

