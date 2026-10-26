# src/Window/MainMenuEntry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs)

### class `ReDefinition.Window.MainMenuEntry`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L36)

A ReDefinition entry in KSP's main menu, directly under Settings.

The main menu's entries are no dialog but text objects in the scene: each a
TextMeshPro with a TextProButton3D and a BoxCollider, all children of
"stage 1" in one column -- Start Game, Settings, Community, Addons,
Credits, Merch, Quit (the main menu scene, level2, read with UnityPy).
MainMenu holds them as fields and gives each its onTap in Start
(decompiled). The entry is a copy of Settings, so it has the same parent,
font, colours and hover; it gets its own text and tap. It takes the row
under Settings, and the entries below move down by one row: the distance
between Settings and the entry under it. The column then keeps the height
it had: every entry is made smaller and moved towards the top one by the
same factor, the old height over the new, so the last entry stands where
it stood before and the rows stay evenly spaced.

The entries fade in and out with the camera's distance: MainMenuEnvLogic
sets the alpha of every text in its uiTexts each frame (DistanceFadeUI,
decompiled), which is what makes them appear once the menu has loaded.
The copy is added to that list wherever Settings is in it.

MainMenu locks its entries while one of its dialogs stands
(lockEverything, unlockEverything); Harmony postfixes lock the copy with
them.

Anything that fails leaves the menu as KSP built it.

### constant `ReDefinition.Window.MainMenuEntry.HarmonyId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L40)

The Harmony id of the lock postfixes, and the entry's text.

### constant `ReDefinition.Window.MainMenuEntry.Label`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Window.MainMenuEntry.ColumnTolerance`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L45)

Entries whose x differs by less than this stand in one column; the
column's entries differ by a thousandth.

### field `ReDefinition.Window.MainMenuEntry.patched`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L48)

Whether the postfixes are installed (once per run), and the entry made in the current main menu.

### field `ReDefinition.Window.MainMenuEntry.entry`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Window.MainMenuEntry.Start`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L52)

A frame after the menu has started: the postfixes installed and the entry added.

### method `ReDefinition.Window.MainMenuEntry.Add`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L71)

Adds the entry under Settings and fits the column to its old height; false where it is left as KSP built it --
or where KSP's Settings opens ReDefinition's window in its place.

### method `ReDefinition.Window.MainMenuEntry.KeepHeight(List<Transform>,float,float,float)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L137)

Every entry scaled by the old height over the new, and its distance from
the top entry with it.

### method `ReDefinition.Window.MainMenuEntry.FadeWithTheOthers(MainMenu,TextMeshPro,TextMeshPro)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L151)

Adds the copy to the texts MainMenuEnvLogic fades with the camera, where Settings is among them.

### method `ReDefinition.Window.MainMenuEntry.ColliderOverText(GameObject,TextMeshPro)`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L170)

The copy's collider is Settings', sized for a shorter word: widened to
cover the text as drawn, never narrowed.

### method `ReDefinition.Window.MainMenuEntry.Open`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L188)

Opens ReDefinition's settings window, where it is not open.

### method `ReDefinition.Window.MainMenuEntry.Patch`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L201)

Installs the postfixes on MainMenu's lockEverything and unlockEverything, once.

### method `ReDefinition.Window.MainMenuEntry.Original(string)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L214)

MainMenu's method of that name without parameters; an exception where it is missing.

### method `ReDefinition.Window.MainMenuEntry.LockPostfix`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L224)

Inside KSP's own menu code: nothing may escape from here.

### method `ReDefinition.Window.MainMenuEntry.UnlockPostfix`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L238)

The same for unlockEverything.

