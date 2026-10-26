# src/Shared/HookList.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs)

### class `ReDefinition.Shared.HookList`1`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L8)

Handlers other mods register with ReDefinition.Api. Each runs on its own: one
that throws is removed and reported once, and the others still run.

### field `ReDefinition.Shared.HookList.name`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L12)

The hook's name and the log the removal of a throwing handler goes to; the handlers in the order they
registered, the copy the outermost Invoke runs over, and how deep Invoke is nested.

### field `ReDefinition.Shared.HookList.report`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Shared.HookList.handlers`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Shared.HookList.snapshot`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Shared.HookList.invoking`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L16)

(with the comment of the run above)

### constructor `ReDefinition.Shared.HookList.HookList(string,Action<string>)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L19)

`name` is the hook as the log names it; `report` writes the line when a handler is removed.

### property `ReDefinition.Shared.HookList.Any`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L26)

Whether any handler is registered: callers skip work no one would see.

### property `ReDefinition.Shared.HookList.Count`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L32)

How many handlers are registered, for the log.

### method `ReDefinition.Shared.HookList.Add(T)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L38)

Registers a handler once; null and a second registration of the same one are ignored.

### method `ReDefinition.Shared.HookList.Remove(T)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L44)

Removes a handler; one that is not registered is ignored. An Invoke running still calls it this time.

### method `ReDefinition.Shared.HookList.Invoke(Action<T>)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L51)

Over a copy: a handler may register or remove handlers. A handler that
invokes the same list again gets a copy of its own.

### method `ReDefinition.Shared.HookList.Describe(T)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HookList.cs#L83)

The handler's method with its type and assembly, for the log; "unknown" for anything but a delegate.

