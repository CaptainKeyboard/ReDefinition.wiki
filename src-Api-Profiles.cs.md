# src/Api/Profiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Profiles.cs)

## class `ReDefinition.Api.Profiles`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Profiles.cs#L9)

&lt;summary&gt;
The graphics profile the player chose in ReDefinition's window.
&lt;/summary&gt;

### property `ReDefinition.Api.Profiles.Current`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Profiles.cs#L16)

&lt;summary&gt;
The profile's name as its &lt;c&gt;GRAPHICS\_PROFILE&lt;/c&gt; node gives it: &lt;c&gt;low&lt;/c&gt;,
&lt;c&gt;medium&lt;/c&gt;, &lt;c&gt;high&lt;/c&gt;, &lt;c&gt;ultra&lt;/c&gt; or &lt;c&gt;max&lt;/c&gt;. It is null while none is chosen,
when ReDefinition's upscaler and frame generation are off.
&lt;/summary&gt;

### method `ReDefinition.Api.Profiles.RegisterChanged(Action<string>)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Profiles.cs#L25)

&lt;summary&gt;
Calls &lt;paramref name="handler"/&gt; with the new name, or null, whenever the profile changes.
&lt;/summary&gt;
&lt;param name="handler"&gt;Called on the main thread; removed if it throws.&lt;/param&gt;

### method `ReDefinition.Api.Profiles.UnregisterChanged(Action<string>)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Profiles.cs#L34)

&lt;summary&gt;
Removes a handler registered with &lt;see cref="RegisterChanged"/&gt;.
&lt;/summary&gt;
&lt;param name="handler"&gt;The handler registered.&lt;/param&gt;

