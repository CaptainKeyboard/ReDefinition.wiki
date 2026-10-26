# src/Settings/Requirements.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs)

### class `ReDefinition.Settings.Requirements`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L22)

What a mod needs of a setting, enforced whatever profile is chosen
(docs/reference/requirements.md): the last layer over the defaults, a
profile and the window alike. Each rule is a mod's REQUIRES
(docs/modders/registering-a-mod.md), in force while that mod -- and the one its
`whenInstalled` names -- is loaded: the mod errors or warns about the setting
whether or not ReDefinition bundles it. Enforced only with the bundling on --
but for a rule whose check holds only while something runs
(ModBehaviour.HeldAtRunTime), which holds what runs and leaves the
setting's own value as the player set it, with the bundling on or off. A mod
that enforces a setting itself -- Firefly, Deferred, Kopernicus -- is left to it;
its registration or behaviour leaves out or limits the row. Several mods may
require the same setting: a value passes only what all of them allow.

### class `ReDefinition.Settings.Requirements.Rule`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L25)

One REQUIRES of a registration, on the setting of Key.

### field `ReDefinition.Settings.Requirements.Rule.Id`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L28)

"&lt;mod&gt;: &lt;setting&gt;": for the log, and the message once per run.

### field `ReDefinition.Settings.Requirements.Rule.Owner`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L30)

The mod whose registration requires it.

### field `ReDefinition.Settings.Requirements.Rule.Key`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.Rule.Locks`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.Rule.Reason`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.Rule.Registration`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.None`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L38)

No rules, while the mods are not built yet: nothing is kept of that.

### field `ReDefinition.Settings.Requirements.held`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L42)

The rules held at run time, by key, beside `active`; and the value each
setting is held at now, for the log.

### field `ReDefinition.Settings.Requirements.heldAt`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Settings.Requirements.told`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L46)

Rules one message was shown for this run.

### field `ReDefinition.Settings.Requirements.enforcing`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L51)

Enforce runs when KSP's settings are applied, and its corrections to
KSP's settings fire that event again (KspBehaviour) -- at once, where no
add-on waits for the end of the frame.

### field `ReDefinition.Settings.Requirements.active`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L59)

The rules in force, by key: worked out once the mods are built -- neither
the mods nor their builds change in a run, and the window asks in every
frame. Whether the bundling is on is asked where it matters: Enforce acts
only with it on, while a profile's values and a row's lock are worked out
as with it on -- the window switches it on in the same Apply as it
sets them.

### method `ReDefinition.Settings.Requirements.RulesOf(IEnumerable<IBundledMod>,bool)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L64)

The rules of the registered mods among `mods`; `inForce`: only those whose
mod, and the one their `whenInstalled` names, are loaded. The check
outside the game asks the same of the mods it builds.

### method `ReDefinition.Settings.Requirements.Adjust(BundledSetting,string)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L99)

The value the setting takes: `value` where it passes, else a fix that
passes every rule, where one is found.

### method `ReDefinition.Settings.Requirements.Allows(BundledSetting,string)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L108)

Whether a value passes what the mods require of its setting -- asked of
the rules themselves: a rule with no fix here still forbids.

### method `ReDefinition.Settings.Requirements.Tell(BundledSetting,string)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L116)

The reasons of the rules a value refused outside Enforce fails, on screen,
once per run each.

### method `ReDefinition.Settings.Requirements.Locked(BundledSetting)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L125)

Asked by the rows in every frame.

### method `ReDefinition.Settings.Requirements.Locks(List<Rule>)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L131)

Whether any of the rules locks its setting's row.

### method `ReDefinition.Settings.Requirements.Note(BundledSetting)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L140)

For a row's tooltip: why it is locked, limited or held, or nothing.

### method `ReDefinition.Settings.Requirements.Limit(BundledSetting,string[],string[])`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L155)

A choice row offers only the values the rules allow -- all of them where
they would allow none.

### method `ReDefinition.Settings.Requirements.Enforce(string)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L183)

At every scene load and when KSP's own settings are applied, with the
bundling on: a value set outside this mod -- KSP's settings screen, a
mod's own window -- that a rule forbids is put right, saved as any
change is, and said once per run. A per-save value in the save loaded
now only, unless a choice for every save is kept (BundledSettings.
Correct).

### method `ReDefinition.Settings.Requirements.Hold(string)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L233)

The rules held at run time: what runs of each setting held at the fix
where the setting's own value fails them, and let go where it passes.

### method `ReDefinition.Settings.Requirements.Passes(Rule,BundledSetting,string)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L277)

Whether `value` passes the rule; a value that cannot be judged here -- a
name among choices not known yet, a check its mod cannot answer now --
passes.

### method `ReDefinition.Settings.Requirements.FixOf(Rule,BundledSetting)`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L311)

A value that passes the rule; null where none can be found here.

### method `ReDefinition.Settings.Requirements.Active`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L336)

The rules in force by key, worked out once the mods are built, and those held at run time beside them.

### method `ReDefinition.Settings.Requirements.HeldAtRunTime(Rule)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L361)

A check the behaviour of the setting's mod holds at run time.

### method `ReDefinition.Settings.Requirements.RulesFor(BundledSetting)`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L370)

The rules in force on the setting, not those held at run time; null where there are none.

### method `ReDefinition.Settings.Requirements.HeldFor(BundledSetting)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L378)

The rules held at run time on the setting; null where there are none.

### method `ReDefinition.Settings.Requirements.PassesAll(List<Rule>,BundledSetting,string)`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L387)

Whether the value passes every one of the rules.

### method `ReDefinition.Settings.Requirements.FixFor(List<Rule>,BundledSetting,string)`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L396)

The fix of a rule `value` fails that every rule allows; null where there
is none.

### method `ReDefinition.Settings.Requirements.Check(Rule,BundledSetting,string)`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L409)

A check a REQUIRES names, answered by the behaviour of the setting's mod;
null where it cannot be told.

### method `ReDefinition.Settings.Requirements.SayUnknownCheck(Rule)`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L417)

A check the setting's mod does not provide passes every value: said once.

### method `ReDefinition.Settings.Requirements.Say(Rule)`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L428)

The rule's reason on screen, once per run.

### method `ReDefinition.Settings.Requirements.Reasons(List<Rule>)`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L434)

The rules' reasons, one after the other.

### method `ReDefinition.Settings.Requirements.IndexOf(string[],string)`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L442)

Where the value stands among the choices, as SettingValues compares them; -1 where it is not among them.

### method `ReDefinition.Settings.Requirements.Number(string,double)`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L450)

The value as a number, read invariantly.

### method `ReDefinition.Settings.Requirements.Bound(RequirementRegistration)`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Requirements.cs#L456)

The reader has made sure it is a number.

