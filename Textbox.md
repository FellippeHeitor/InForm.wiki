TextBox controls are used to receive text input from the user.

<div align="center">
<img src="https://www.qb64.org/inform/images/textbox.png">
</div>

With the [[PasswordField]] property you can hide the text typed by the user using Unicode character ● (UTF-8 e2978f).

With the [[Mask]] array you can define a numeric input mask for the text field.

To read back what was typed, use the [[Text]] array:

    Var$ = Text(ControlID)

The Caption property can be used to display a caption inside the textbox. The caption is hidden as soon as the user starts typing.

### [[Events]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]
* [[TextChanged]]

### [[Methods]]
* [[RawText$|Mask]]

### [[Properties]] editable at runtime
* [[Align]]
* [[VAlign|Align]]
* [[HasBorder]]
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[PasswordField]]
* [[Tool tip]]
* [[Color properties]]
* [[Disabled]]
* [[BackStyle]]
* [[Hidden]]
* [[Min and Max]]