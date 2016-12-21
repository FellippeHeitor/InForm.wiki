Controls are manipulated with the following properties. Notice that not all of them apply to every control.

Syntax:

    Control(ControlID).Property = Value

Caption, Text and Tool tip properties are separate arrays, and must be used as follows:

    Caption(ControlID) = "Desired Caption"
    Text(ControlID) = "Desired Text"
    ToolTip(ControlID) = "Desired Tool tip"

Changes to properties are usually applied immediately, but you will eventually need to request [[__UI_ForceRedraw]].

* [[Top|Position and size]]
* [[Left|Position and size]]
* [[Width|Position and size]]
* [[Height|Position and size]]
* [[Stretch]]
* [[Font]]
* [[BackColor|Color properties]]
* [[ForeColor|Color properties]]
* [[SelectedForeColor|Color properties]]
* [[SelectedBackColor|Color properties]]
* [[BackStyle]]
* [[HasBorder]]
* [[Padding]]
* [[Align]]
* [[VAlign]]
* [[BorderColor|Color properties]]
* [[Value]]
* [[Min]]
* [[Max]]
* [[Interval]]
* [[ShowPercentage]]
* [[WordWrap]]
* [[Disabled]]
* [[Hidden]]