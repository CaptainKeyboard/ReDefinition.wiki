# src/Window/ToolbarButton.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs)

### class `ReDefinition.Window.ToolbarButton`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L22)

Button in KSP's own toolbar.

In every scene of a game, not in the main menu: there the ReDefinition
entry under Settings (MainMenuEntry) opens the window, and the button would
be a second way to it. KSP lists a button in the main menu only when its
scenes include MAINMENU (ApplicationLauncher, decompiled).

Through KSP's own ApplicationLauncher, in Assembly-CSharp.

The icon comes from GameData/ReDefinition/Icons; the one drawn at run time
below stands in where that file is missing.

### constant `ReDefinition.Window.ToolbarButton.IconSize`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L25)

The drawn icon's size in pixels.

### constant `ReDefinition.Window.ToolbarButton.IconPath`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L28)

The icon in GameData, without the extension, as KSP's GameDatabase holds it.

### constant `ReDefinition.Window.ToolbarButton.Tooltip`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L31)

What the pointer shows over the button.

### field `ReDefinition.Window.ToolbarButton.onClick`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L33)

KSP's own delegate, not System.Action

### field `ReDefinition.Window.ToolbarButton.button`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarButton.icon`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarButton.registered`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L36)

(with the comment of the run above)

### constructor `ReDefinition.Window.ToolbarButton.ToolbarButton(Callback)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L39)

A button whose click, on or off, calls the handler.

### method `ReDefinition.Window.ToolbarButton.Register`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L45)

Adds the button now where the launcher stands, and again whenever KSP makes the launcher anew.

### method `ReDefinition.Window.ToolbarButton.Unregister`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L58)

Removes the button and stops following the launcher.

### method `ReDefinition.Window.ToolbarButton.Reflect(bool)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L70)

The button shows whether the window is open. If it is closed via the
keyboard the button has to follow, otherwise the two drift apart.

### method `ReDefinition.Window.ToolbarButton.Add`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L79)

Adds the button to the launcher, with the icon from GameData or the drawn one, its tooltip, at the front.

### method `ReDefinition.Window.ToolbarButton.KeepFirst`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L104)

ReDefinition's button at the front of the toolbar, in what the launcher
shows and in the list it keeps. Only this mod's own entry is moved: it
is taken out of the list and put in at the front, and its object is made
the first child of the row. No other button is read, moved or removed,
and a failure leaves the toolbar as it was.

KSP adds a mod's button in the order the mods ask for it, which is their
load order. Mods that add theirs later end up behind this one; one that
moves its own the same way wins the front until the next pass here.

### method `ReDefinition.Window.ToolbarButton.SetTooltip(ApplicationLauncherButton,string)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L137)

The tooltip KSP's own buttons use: a controller on the button's object with
the game's own prefab, as Astrogator's TooltipExtensions does it. Guarded:
a build without that prefab loses the tooltip, not the button.

### method `ReDefinition.Window.ToolbarButton.FromGameData(string)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L145)

The texture a mod ships, as Kopernicus loads its own: null where the file
is not there, and then the one this mod draws is used.

### method `ReDefinition.Window.ToolbarButton.AddWith(Texture)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L158)

The launcher's mod button with that icon, in every scene of a game.

### method `ReDefinition.Window.ToolbarButton.Forget`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L173)

The launcher is gone, and its button with it.

### method `ReDefinition.Window.ToolbarButton.Remove`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L179)

Takes the button out of the launcher and frees the drawn icon.

### method `ReDefinition.Window.ToolbarButton.BuildIcon`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L193)

Four small pixels becoming one big one.

### method `ReDefinition.Window.ToolbarButton.InsideRoundedSquare(int,int)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarButton.cs#L229)

Whether the pixel lies inside the icon's square with its corners rounded.

