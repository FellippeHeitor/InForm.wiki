TextBox controls are used to receive text input from the user.

With the PasswordField property you can mask the text typed by the user using Unicode character ● (UTF-8 e2978f).

To read back what was typed, use the [[Text]]() array:

    Var$ = Text(ControlID)

###[[Events]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]
* [[TextChanged]]

###[[Properties]] editable at runtime
* [[Align]]
* [[VAlign|Align]]
* [[HasBorder]]
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[WordWrap]]
* [[PasswordField]]
* [[Tool tip]]
* [[ForeColor]]
* [[Disabled]]
* [[BackStyle]]
* [[Hidden]]