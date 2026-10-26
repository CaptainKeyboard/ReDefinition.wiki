# tools/craft_stages.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py)

### module `tools/craft_stages.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L1)

Stages of stock crafts, worked out offline from their files.

Reads a craft file (Ships/VAB/\*.craft) and the parts as the game loads them
(GameData/ModuleManager.ConfigCache), or with --stock Squad's own part files, which
give the same on every installation of the same KSP version. It burns the stages one
after the other: a part drops when the first decoupler between it and the
root fires; liquid fuel flows through crossfeeding parts and fuel lines, the tanks
dropped soonest first; solid fuel stays in its part; a stage ends when its engines
are dry, or when the engines the next stage drops are. Air-breathing engines are
left out, as KSP gives them no thrust in vacuum; a RAPIER counts in its
air-breathing mode, KSP's default, so not at all. Writes each craft's stage rows,
part facts and the parts as the planner's own simulation takes them (StageSim) as
C# for the planner's tests (tests/ReDefinition.Tests/StockCrafts.cs). Crafts are
looked for in Ships/VAB, then Ships/SPH.

Usage: python tools/craft\_stages.py [--stock] &lt;KSP folder&gt; &lt;output .cs&gt; &lt;craft name&gt;...

### function `parse_nodes`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L29)

A ConfigNode text as (values, nodes): values a list of (key, value), nodes a
    list of (name, (values, nodes)).

### function `value`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L71)

The first value of the key in the node, or the default.

### function `values`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L79)

Every value of the key in the node, in order.

### function `children`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L84)

The node's child nodes of that name.

### function `number`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L89)

The text as a float, or the default where it is missing or no number.

### class `Game`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L102)

The installed game's part configs by name and its resources' density and flow mode.

### function `Game.__init__`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L104)

The parts and resources as the game loads them (ModuleManager.ConfigCache),
        or with stock, from Squad's own files alone, as KSP without mods has them.

### function `Game.part`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L133)

A part by the name a craft gives it; KSP loads crafts with old names under
        the name of the part that replaced them (such as RCSBlock as RCSBlock.v2).

### class `Engine`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L158)

One engine module of a part: thrust, Isp, propellants and their flow, from its config and the craft.

### function `Engine.__init__`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L160)

From the part config's engine module, the thrust limited by the craft's thrustPercentage; Isp in vacuum
        and at 1 atm from the atmosphereCurve, solid where the throttle is locked or it cannot shut down.

### function `Engine.mach_limit`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L184)

Where the thrust over Mach falls to half its peak, past the peak; no more
        than Mach 1 for an engine whose peak lies below Mach 1.5 (StageSim's
        AirLaunch.MachLimit, on the keys joined by straight lines).

### class `Part`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L203)

One part of a craft; load\_craft sets its attributes: tree, mass, resources, engines, kind and decouple stage.

### function `load_craft`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L208)

The craft file's parts with their tree, fuel lines, resources and engines, and per part the stage at which
    the first decoupler between it and the root fires (decouple).

### function `mass_of`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L315)

The part's mass now: dry mass and the mass of the resources it holds, in tonnes.

### function `reachable`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L320)

The parts fuel can flow from to the start part: through crossfeeding parts and fuel lines, never a clamp.

### function `simulate`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L337)

Burn the stages from the highest down; the rows (masses, delta-v, thrust, burn time, solid) and, per part and
    stage that burnt from it, its resource mass at the start and the end.

### function `sources`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L391)

The attached parts the engine draws the resource from now, by its flow mode: of those holding some, the ones
    dropped soonest.

### function `feeds`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L408)

Whether every propellant of the part's engines still has a source.

### function `draw`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L413)

Take the units of the resource evenly from the engine's sources, moving on as they run dry; the mass burnt.

### function `cs_number`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L433)

A number as a C# literal: floats rounded to four places.

### function `sim_engine`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L442)

The engine as the planner's simulation takes it: a Rocket(...) or AirEngine(...) expression with its
    propellants, the ignored ones and those without mass left out.

### function `emit_sim`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L461)

The C# lines of the craft's Sim list: one SimPartOf(...) per part.

### function `emit`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L477)

The C# block of one StockCraft: its stage rows, its part facts and its Sim list.

### function `main`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py#L508)

Simulate every craft named, print its burning stages and write StockCrafts.cs with all of them.

