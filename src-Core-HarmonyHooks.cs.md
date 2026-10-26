# src/Core/HarmonyHooks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs)

## struct `ReDefinition.Core.HarmonyHook`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L13)

One Harmony patch of a bundled mod. It holds the method patched and the names of
the static hooks on the class that installs it, null where it has none of
that kind. Where the order among other patches of the same method
matters, it holds the priority of its prefix and of its postfix (Harmony's Priority:
First 800, Normal 400, Last 0; -1 for Harmony's own).

### field `ReDefinition.Core.HarmonyHook.Target`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L17)

The method patched, then the names of the prefix, postfix, finalizer and transpiler on the installing class,
and the two priorities (-1: Harmony's own).

### field `ReDefinition.Core.HarmonyHook.Prefix`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Core.HarmonyHook.Postfix`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Core.HarmonyHook.Finalizer`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Core.HarmonyHook.PrefixPriority`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Core.HarmonyHook.PostfixPriority`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Core.HarmonyHook.Transpiler`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L23)

(with the comment of the run above)

### constructor `ReDefinition.Core.HarmonyHook.HarmonyHook(MethodBase,string,string,string)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L26)

A hook whose order among other patches does not matter: both priorities Harmony's own, no transpiler.

### constructor `ReDefinition.Core.HarmonyHook.HarmonyHook(MethodBase,string,string,string,int,int,string)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L32)

A hook with its priorities given, and optionally a transpiler.

## class `ReDefinition.Core.HarmonyHooks`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L46)

The Harmony plumbing every hook into KSP or another mod goes through.

### method `ReDefinition.Core.HarmonyHooks.Install(string,Type,IEnumerable<HarmonyHook>)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L51)

All or none: one that cannot be installed takes the ones before it
back out. Harmony is named only here; NoInlining keeps it out of the
callers' compilation, which also runs outside the game.

### method `ReDefinition.Core.HarmonyHooks.Method(Type,string,int)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L76)

The installing class's private static method of that name as a Harmony patch, with the priority set where one
is given; null where the hook has none of that kind, and an exception where the method is missing.

### method `ReDefinition.Core.HarmonyHooks.Safely(string,string,Action)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/HarmonyHooks.cs#L89)

A hook's body: its failure is a warning, never an exception thrown
into the other mod's own code.

