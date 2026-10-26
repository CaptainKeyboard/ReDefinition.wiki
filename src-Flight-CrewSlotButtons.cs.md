# src/Flight/CrewSlotButtons.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs)

### class `ReDefinition.Flight.CrewSlotButtons`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs#L19)

The crew portraits' buttons that add and remove a portrait slot, which KSP
labels "|&lt;" and "&gt;|" (KerbalPortraitGallery: GalleryAddSlotBtn and
GalleryRemSlotBtn, each an 18-unit Button with a TextMeshPro child "Text";
sharedassets7, read with UnityPy), with the look of the staging stack's
buttons that add and delete a stage (StageGroup.addButton and deleteButton on
StageManager.stageGroupPrefab): their picture, colour and states, the
theme's where one replaces them. Their "Add Slot" and "Remove Slot" labels on
hover stay.

### constant `ReDefinition.Flight.CrewSlotButtons.Private`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs#L23)

KSP's members of the portrait gallery that are not public, public ones too.

### field `ReDefinition.Flight.CrewSlotButtons.AddSlot`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs#L25)

The gallery's add-slot and remove-slot buttons.

### field `ReDefinition.Flight.CrewSlotButtons.RemoveSlot`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs#L26)

(with the comment of the run above)

### method `ReDefinition.Flight.CrewSlotButtons.Start`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs#L29)

Waits for the portraits and the staging stack, then gives both slot buttons the stack's add and delete look.

### method `ReDefinition.Flight.CrewSlotButtons.Dress(Button,Button)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/CrewSlotButtons.cs#L50)

`slot` with `look`'s picture, colour and states; its glyph taken away.

