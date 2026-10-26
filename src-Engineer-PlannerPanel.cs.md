# src/Engineer/PlannerPanel.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs)

## class `ReDefinition.Engineer.PlannerPanel`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L21)

The planner (docs/player/planner.md) as a fifth panel of the editor, made
as KSP's crew panel is. It is a copy of the crew panel's frame (its transition, its
background, its content area) with the planner's rows in the content
area (EditorPanels.crew, "Panel Crew" in the editor scene, read with
UnityPy). The copy is added to KSP's panel manager
(UIPanelTransitionManager.panels), so KSP brings it in and out as it does
its own panels. Bringing it in takes the parts list out, and bringing in
any other panel takes it out. The rows are KSP's dialog elements, created
as a PopupDialog creates its content (DialogGUIBase.Create, decompiled).

### field `ReDefinition.Engineer.PlannerPanel.owner`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L25)

The planner add-on it belongs to; the copy's transition and KSP's panel manager it was added to; the scroll
list that holds the rows; and the rows' view, which works out the plan.

### field `ReDefinition.Engineer.PlannerPanel.transition`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerPanel.manager`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerPanel.root`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerPanel.view`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L29)

(with the comment of the run above)

### constructor `ReDefinition.Engineer.PlannerPanel.PlannerPanel(EditorEngineer)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L32)

Made only through Create, which builds it or leaves nothing of it.

### method `ReDefinition.Engineer.PlannerPanel.Create(EditorEngineer)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L38)

The planner panel built beside KSP's crew panel; null where the editor has no crew panel or the build fails.

### constant `ReDefinition.Engineer.PlannerPanel.EdgeGap`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L58)

What is left between the list and the panel's right edge.

### method `ReDefinition.Engineer.PlannerPanel.Build(EditorPanels)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L62)

Copies the crew panel's frame, empties its content area, adds the copy to KSP's panel manager, and fills it with
the planner's rows in a scroll list as wide as the parts list. It returns false where the crew panel has no content area.

### property `ReDefinition.Engineer.PlannerPanel.Shown`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L157)

Whether the panel stands in or is sliding.

### method `ReDefinition.Engineer.PlannerPanel.BringIn`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L164)

In as KSP brings in its crew panel: the other panels go out, and so
does the search bar.

### method `ReDefinition.Engineer.PlannerPanel.BackToParts`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L174)

Out, and the parts list back as KSP brings it in (EditorPanels.
ShowPartsList, decompiled). KSP still counts the parts mode as the
one shown, so its own ShowPartsList would do nothing.

### method `ReDefinition.Engineer.PlannerPanel.Closed`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L185)

Out by itself: KSP's cargo mode brings the parts list and the cargo
panel in together and left the planner standing in the game.

### field `ReDefinition.Engineer.PlannerPanel.building`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L192)

The holder the copy is made under, until it is destroyed in Build.

### method `ReDefinition.Engineer.PlannerPanel.Destroy`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L196)

Takes the panel out of KSP's list of panels and destroys it, with the view's subscriptions and a holder left
over from a failed build.

### method `ReDefinition.Engineer.PlannerPanel.TickHidden`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L212)

Worked out without being shown, for the dashboard: the plan and its rows' texts,
with nothing of the panel drawn or held.

### property `ReDefinition.Engineer.PlannerPanel.View`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L219)

The rows' view, which works out the plan; null before the panel is built.

### method `ReDefinition.Engineer.PlannerPanel.Tick`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/PlannerPanel.cs#L225)

While the panel is shown: keeps the typing lock, works out the plan and updates the rows.

