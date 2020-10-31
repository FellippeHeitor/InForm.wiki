Labels are used to display information to the user.

<div align="center">
<img src="https://www.qb64.org/inform/images/labels.png">
</div>

At design time, labels are automatically resized when you change their captions or fonts. If you set the WordWrap property to [[True|Constants]], you can enter multiple lines by adding a line break with the escape code **\n** in the Editor. At runtime you use CHR$(10) as a line break character (or even with **\n** if you use the [[SetCaption]] method).

### [[Events]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]

### [[Methods]]
* [[SetCaption]] - You can use **\n** to add a new line if you use the SetCaption method.

### [[Properties]] editable at runtime
* [[Align]]
* [[VAlign|Align]]
* [[HasBorder]]
* [[Caption]]
* [[Top/Left/Width/Height|Position and size]]
* [[Font]]
* [[WordWrap]]
* [[Tool tip]]
* [[ForeColor]]
* [[Disabled]]
* [[BackStyle]]
* [[Hidden]]

#### See also:
* [[MessageBox Function]]