A Toggle switch control is ideal for settings that have an immediate effect or result.

<div align="center">
<img src="https://www.qb64.org/inform/images/toggle.png">
</div>

Read a Toggle switch control's current state with the .Value property (returns [[True|Constants#Boolean]] or [[False|Constants#Boolean]]):

    state%% = Control(myToggleControlID).Value

### [[Events]]
* [[ValueChanged]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]
* [[FocusIn/FocusOut|Focus events]]

### [[Properties]] editable at runtime
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[Tool tip]]
* [[Color properties]]
* [[Disabled]]
* [[Hidden]]