# src/Flight/ReDefinitionLegGrip.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs)

### class `ReDefinition.Flight.ReDefinitionLegGrip`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L17)

A landing leg's grip chosen as a grip pad's is (Breaking Ground's
ModulePhysicMaterial, docs/player/leg-grip.md). A pad sets a PhysicMaterial
on its collider; a leg stands on its wheel's collider, which does not take
one, and grips by its tyre friction (ModuleWheelBase: frictionAdherent,
frictionPeak and frictionLimit, each times frictionMultiplier, set every
physics frame while grounded; decompiled). KSP keeps the multiplier of the
stock legs at 1 (autoFrictionAvailable = False). Here the chosen grip sets
it to the grip's static friction over the default material's, as the
physics materials give them (SquadExpansion/Serenity/Resources/
PhysicMaterials.cfg: Default 0.4, Medium 0.5, High 0.75, Extreme 1.1);
Default leaves KSP's 1. Added to every leg whose friction KSP holds at 1 by
Patches/LegGrip.cfg, where ModuleManager is installed.

### constant `ReDefinition.Flight.ReDefinitionLegGrip.DefaultFriction`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L20)

The default physics material's static friction, which the grips' frictions are taken against.

### field `ReDefinition.Flight.ReDefinitionLegGrip.Grips`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L23)

The grips as the part keeps them, and as the button names them.

### field `ReDefinition.Flight.ReDefinitionLegGrip.Names`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Flight.ReDefinitionLegGrip.grip`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L27)

The grip chosen, kept with the vessel.

### field `ReDefinition.Flight.ReDefinitionLegGrip.wheel`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L31)

The leg's wheel, whose friction multiplier the grip sets.

### method `ReDefinition.Flight.ReDefinitionLegGrip.OnStart(StartState)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L34)

Finds the leg's wheel and names the button after the grip.

### method `ReDefinition.Flight.ReDefinitionLegGrip.ChangeGrip`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L43)

A button that steps through the grips, as the grip pads' does in the editor
(ModulePhysicMaterial.ChangePhysicMaterial: "Traction: Medium Grip"), the
legs placed in symmetry with it.

### method `ReDefinition.Flight.ReDefinitionLegGrip.Set(string)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L57)

The grip chosen, and the button named after it.

### method `ReDefinition.Flight.ReDefinitionLegGrip.Label`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L64)

The button reads "Traction: " and the grip's name.

### method `ReDefinition.Flight.ReDefinitionLegGrip.FixedUpdate`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L72)

Every physics frame: KSP puts the multiplier back to 1 where it sets up
the leg's friction controls (ModuleWheelBase.ActionUIUpdate).

### method `ReDefinition.Flight.ReDefinitionLegGrip.Multiplier(string)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L80)

The wheel's friction multiplier for the grip: its static friction over the default's; 1 for Default.

### method `ReDefinition.Flight.ReDefinitionLegGrip.GetInfo`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/ReDefinitionLegGrip.cs#L92)

The line in the part's info in the editor.

