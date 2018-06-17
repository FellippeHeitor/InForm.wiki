A PictureBox control can be used to display a static image file on a form. Alternatively, you can use a PictureBox control as a drawing surface.

<div align="center">
<img src="https://www.qb64.org/inform/images/picturebox.png">
</div>

A PictureBox control will mantain a loaded image's aspect ratio if resized by the corner handles.

##### Using PictureBox as a drawing surface
You can draw directly onto a PictureBox's surface using QB64's drawing commands:

    BeginDraw PictureBox1
    'Drawing code here
    EndDraw PictureBox1

### [[Events]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]

### [[Methods]]
* [[LoadImage]]
* [[BeginDraw/EndDraw|PictureBox Drawing]]

### [[Properties]] editable at runtime
* [[Top/Left/Width/Height|Position and size]]
* [[Tool tip]]
* [[Hidden]]