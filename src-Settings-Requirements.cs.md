# src/Settings/Requirements.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs)

## class `ReDefinition.Settings.Requirements`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L23)

What a mod needs of a setting, enforced whatever profile is chosen
(docs/reference/requirements.md): the last layer over the defaults, a
profile and the window alike. Each rule is a mod's REQUIRES
(docs/modders/registering-a-mod.md), in force while that mod and the one its
`whenInstalled` names are loaded.
The mod errors or warns about the setting whether or not ReDefinition bundles it.
A rule is enforced only with the bundling on.
The exception is a rule whose check holds only while something runs
(ModBehaviour.HeldAtRunTime). It holds what runs and leaves the
setting's own value as the player set it, with the bundling on or off.
A mod that enforces a setting itself, such as Firefly, Deferred or Kopernicus, is left to it.
Its registration or behaviour leaves out or limits the row.
Several mods may require the same setting: a value passes only what all of them allow.

### field `ReDefinition.Settings.Requirements.Rule.Id`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L29)

"&lt;mod&gt;: &lt;setting&gt;": for the log, and the message once per run.

### field `ReDefinition.Settings.Requirements.Rule.Owner`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L31)

The mod whose registration requires it.

### field `ReDefinition.Settings.Requirements.Rule.Key`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.Rule.Locks`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.Rule.Reason`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.Rule.Registration`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.None`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L39)

No rules, while the mods are not built yet: nothing is kept of that.

### field `ReDefinition.Settings.Requirements.held`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L43)

The rules held at run time, by key, beside `active`; and the value each
setting is held at now, for the log.

### field `ReDefinition.Settings.Requirements.heldAt`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.told`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L47)

Rules one message was shown for this run.

### field `ReDefinition.Settings.Requirements.enforcing`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L52)

Enforce runs when KSP's settings are applied, and its corrections to
KSP's settings fire that event again (KspBehaviour) -- at once, where no
add-on waits for the end of the frame.

### field `ReDefinition.Settings.Requirements.active`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L61)

The rules in force, by key: worked out once the mods are built -- neither
the mods nor their builds change in a run, and the window asks in every
frame.
Whether the bundling is on is asked where it matters.
Enforce acts only with it on, while a profile's values and a row's lock are worked out
as with it on: the window switches it on in the same Apply as it
sets them.

### method `ReDefinition.Settings.Requirements.RulesOf(IEnumerable<IBundledMod>,bool)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L66)

The rules of the registered mods among `mods`; `inForce`: only those whose
mod, and the one their `whenInstalled` names, are loaded. The check
outside the game asks the same of the mods it builds.

### method `ReDefinition.Settings.Requirements.Adjust(BundledSetting,string)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L101)

The value the setting takes: `value` where it passes, else a fix that
passes every rule, where one is found.

### method `ReDefinition.Settings.Requirements.Allows(BundledSetting,string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L110)

Whether a value passes what the mods require of its setting -- asked of
the rules themselves: a rule with no fix here still forbids.

### method `ReDefinition.Settings.Requirements.Tell(BundledSetting,string)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L118)

The reasons of the rules a value refused outside Enforce fails, on screen,
once per run each.

### method `ReDefinition.Settings.Requirements.Locked(BundledSetting)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L127)

Asked by the rows in every frame.

### method `ReDefinition.Settings.Requirements.Locks(List<Rule>)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L133)

Whether any of the rules locks its setting's row.

### method `ReDefinition.Settings.Requirements.Note(BundledSetting)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L142)

For a row's tooltip: why it is locked, limited or held, or nothing.

### method `ReDefinition.Settings.Requirements.Limit(BundledSetting,string[],string[])`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L157)

A choice row offers only the values the rules allow -- all of them where
they would allow none.

### method `ReDefinition.Settings.Requirements.Enforce(string)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L186)

At every scene load and when KSP's own settings are applied, with the
bundling on.
A value set outside this mod, in KSP's settings screen or a
mod's own window, that a rule forbids is put right, saved as any
change is, and said once per run.
A per-save value is put right in the save loaded now only, unless a choice for every save is kept
(BundledSettings.Correct).

### method `ReDefinition.Settings.Requirements.Hold(string)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L236)

The rules held at run time: what runs of each setting held at the fix
where the setting's own value fails them, and let go where it passes.

### method `ReDefinition.Settings.Requirements.Passes(Rule,BundledSetting,string)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L280)

Whether `value` passes the rule; a value that cannot be judged here -- a
name among choices not known yet, a check its mod cannot answer now --
passes.

### method `ReDefinition.Settings.Requirements.FixOf(Rule,BundledSetting)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L314)

A value that passes the rule; null where none can be found here.

### method `ReDefinition.Settings.Requirements.Active`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L339)

The rules in force by key, worked out once the mods are built, and those held at run time beside them.

### method `ReDefinition.Settings.Requirements.HeldAtRunTime(Rule)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L364)

A check the behaviour of the setting's mod holds at run time.

### method `ReDefinition.Settings.Requirements.RulesFor(BundledSetting)`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L373)

The rules in force on the setting, not those held at run time; null where there are none.

### method `ReDefinition.Settings.Requirements.HeldFor(BundledSetting)`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L381)

The rules held at run time on the setting; null where there are none.

### method `ReDefinition.Settings.Requirements.PassesAll(List<Rule>,BundledSetting,string)`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L390)

Whether the value passes every one of the rules.

### method `ReDefinition.Settings.Requirements.FixFor(List<Rule>,BundledSetting,string)`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L399)

The fix of a rule `value` fails that every rule allows; null where there
is none.

### method `ReDefinition.Settings.Requirements.Check(Rule,BundledSetting,string)`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L412)

A check a REQUIRES names, answered by the behaviour of the setting's mod;
null where it cannot be told.

### method `ReDefinition.Settings.Requirements.SayUnknownCheck(Rule)`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L420)

A check the setting's mod does not provide passes every value: said once.

### method `ReDefinition.Settings.Requirements.Say(Rule)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L431)

The rule's reason on screen, once per run.

### method `ReDefinition.Settings.Requirements.Reasons(List<Rule>)`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L437)

The rules' reasons, one after the other.

### method `ReDefinition.Settings.Requirements.IndexOf(string[],string)`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L445)

Where the value stands among the choices, as SettingValues compares them; -1 where it is not among them.

### method `ReDefinition.Settings.Requirements.Number(string,double)`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L453)

The value as a number, read invariantly.

### method `ReDefinition.Settings.Requirements.Bound(RequirementRegistration)`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L459)

The reader has made sure it is a number.

## class `ReDefinition.Settings.Requirements.Rule`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L26)

One REQUIRES of a registration, on the setting of Key.

