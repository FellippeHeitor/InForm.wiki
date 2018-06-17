Checkboxes allow users to choose settings that are binary in nature (true/false, yes/no, enabled/disabled).

<div align="center">
<img src="https://www.qb64.org/inform/images/checkbox.png">
</div>

The user is presented with a box that is either empty or checked followed by a label indicating the setting that is being edited.

At design time, you can set the [[Value]] property to [[True|Constants#boolean]] or [[False|Constants#boolean]] to have it saved with a checkmark preset. At runtime, user manipulation triggers the ValueChanged event, and you can read the .Value property which will return either True or False.

    UserChoice%% = Control(ControlID).Value

By using the SetCaption method, you can define a hot-key shortcut by placing an ampersand character before the letter you with to be assigned as a shortcut (Alt+letter) for your CheckBox control.

### [[Events]]
* [[ValueChanged]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]
* [[KeyPress]]

### [[Methods]]
* [[SetCaption]]

### [[Properties]] editable at runtime
* [[HasBorder]]
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[Tool tip]]
* [[Color properties]]
* [[Disabled]]
* [[BackStyle]]
* [[Hidden]]
* [[Value]]