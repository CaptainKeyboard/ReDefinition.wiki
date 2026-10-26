# src/Dashboard/Json.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs)

## class `ReDefinition.Dashboard.Json`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L13)

&lt;summary&gt;
The little JSON this mod needs: values out, objects and arrays among them, and flat objects of
strings, numbers and arrays of strings in. KSP's Mono has no JSON library worth depending on.
&lt;/summary&gt;

### method `ReDefinition.Dashboard.Json.Encode(IDictionary<string,object>)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L16)

An object as JSON text, its values written as WriteValue does.

### field `ReDefinition.Dashboard.Json.Raw.Text`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L37)

The JSON text itself.

### constructor `ReDefinition.Dashboard.Json.Raw.Raw(string)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L39)

Wraps JSON text written before, for instance a value cached between updates.

### method `ReDefinition.Dashboard.Json.Value(object)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L43)

One value as JSON text; the dashboard's server compares these to send only what changed.

### method `ReDefinition.Dashboard.Json.WriteValue(StringBuilder,object)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L52)

Writes null, Raw, bools, strings, doubles, floats, ints, longs, string-keyed dictionaries as objects and any
other enumerable as an array; anything else, other number types included, as its ToString in quotes.

### method `ReDefinition.Dashboard.Json.WriteNumber(StringBuilder,double)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L81)

NaN and Infinity are not JSON; KSP produces them (e.g. an orbit without an encounter).

### method `ReDefinition.Dashboard.Json.WriteString(StringBuilder,string)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L88)

A string in quotes, with quotes, backslashes and control characters escaped.

### method `ReDefinition.Dashboard.Json.DecodeObject(string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L110)

&lt;summary&gt;Parses {"key": value, ...} where a value is a string, a number or an array of those.&lt;/summary&gt;

### method `ReDefinition.Dashboard.Json.ReadValue(string,int)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L135)

A string, a number (as double), an array of values, or true, false and null, which come back as
those words in strings.

### method `ReDefinition.Dashboard.Json.ReadString(string,int)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L168)

A quoted string at i with its escapes resolved; i ends past the closing quote.

### method `ReDefinition.Dashboard.Json.Peek(string,int)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L191)

The character at i, or a zero character past the end.

### method `ReDefinition.Dashboard.Json.SkipWs(string,int)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L193)

Moves i past any white space.

### method `ReDefinition.Dashboard.Json.Expect(string,int,char)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L195)

Steps past c at i, or throws where another character stands there.

## class `ReDefinition.Dashboard.Json.Raw`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Json.cs#L34)

&lt;summary&gt;JSON already written, put in as it is.&lt;/summary&gt;

