# src/Api/Keys.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs)

## class `ReDefinition.Api.Keys`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L15)

&lt;summary&gt;
The key bindings ReDefinition holds, so that a mod does not have to keep one of its
own. A binding is declared in the mod's registration (a &lt;c&gt;KEY&lt;/c&gt; block in
&lt;c&gt;MOD\_SETTINGS&lt;/c&gt;) and shows in the settings window's &lt;i&gt;Keys&lt;/i&gt; tab, where the
player sets it. Reference: docs/modders/registering-a-mod.md, "A key binding".
&lt;/summary&gt;

### method `ReDefinition.Api.Keys.Binding(string)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L23)

&lt;summary&gt;
A binding as text, as a config file writes it: &lt;c&gt;LeftAlt+F10&lt;/c&gt;, &lt;c&gt;F11&lt;/c&gt;, or
&lt;c&gt;None&lt;/c&gt; where it is not bound. Null where no binding of that key is there --
the mod is not registered, or the name is another.
&lt;/summary&gt;
&lt;param name="key"&gt;The binding's key: the mod's id, a dot, and the block's name.&lt;/param&gt;

### method `ReDefinition.Api.Keys.Pressed(string)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L39)

&lt;summary&gt;
Whether the binding's key went down this frame, with exactly its modifiers held:
&lt;c&gt;F10&lt;/c&gt; does not answer while &lt;c&gt;Alt+F10&lt;/c&gt; is pressed. It is false while the player
is setting a binding in the window. It is also false while a text field has the keyboard:
KSP's, the settings window's, and the search field of the diagnostics window.
&lt;/summary&gt;
&lt;param name="key"&gt;As for &lt;see cref="Binding"/&gt;.&lt;/param&gt;

### method `ReDefinition.Api.Keys.Held(string)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L48)

&lt;summary&gt;
Whether the binding's key is held, with exactly its modifiers.
&lt;/summary&gt;
&lt;param name="key"&gt;As for &lt;see cref="Binding"/&gt;.&lt;/param&gt;

### method `ReDefinition.Api.Keys.Released(string)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L57)

&lt;summary&gt;
Whether the binding's key went up this frame, with exactly its modifiers.
&lt;/summary&gt;
&lt;param name="key"&gt;As for &lt;see cref="Binding"/&gt;.&lt;/param&gt;

### field `ReDefinition.Api.Keys.DiagnosticsTyping`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L65)

Whether the diagnostics window's search field has the keyboard. UiHygiene.Typing
leaves an IMGUI field out on purpose (it keeps the keyboard control long after the
typing), so the window says it itself; a test sets this.

### property `ReDefinition.Api.Keys.Blocked`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L69)

Whether a key typed is text or a binding being set, not a key press for a mod.

### field `ReDefinition.Api.Keys.texts`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L76)

The parsed binding, kept while its text stands: asked every frame, and
parsing allocates.

### field `ReDefinition.Api.Keys.parsed`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L77)

(with the comment of the run above)

### method `ReDefinition.Api.Keys.Combination(string)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L80)

The key combination bound to a setting, parsed once per binding text; None when no binding is set.

### method `ReDefinition.Api.Keys.Find(string)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Keys.cs#L97)

Through the store's own index, which it keeps by key: these are asked
every frame, and walking every mod's settings for each call is work per
frame a mod should not pay for.

