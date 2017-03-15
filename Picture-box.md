A PictureBox control can be used to display a static image file on a form. Alternatively, you can use a PictureBox control as a drawing surface.

A PictureBox control will mantain a loaded image's aspect ratio if resized by the corner handles.

##### Using PictureBox as a drawing surface
You can draw directly onto a PictureBox's surface using QB64's drawing commands:

    _DEST Control(ControlID).HelperCanvas
    'Drawing code here
    _DEST 0
    Control(ControlID).PreviousValue = 0 'This line will trigger an update/refresh to the control

A good place to add code that updates a PictureBox's software drawing is the BeforeUpdateDisplay event handler (SUB __UI_BeforeUpdateDisplay), as it is run before every form repaint.

###### Examples
Code showcasing the technique:
* **Starfield** http://www.qb64.net/forum/index.php?topic=14008.msg121377#msg121377
* **Maze generator** http://www.qb64.net/forum/index.php?topic=14003.msg121316#msg121316
* **Fireworks** http://www.qb64.net/forum/index.php?topic=13993.msg121186#msg121186

### [[Events]]
* [[Click|Mouse events#click]]
* [[MouseDown/MouseUp|Mouse events#mousedownmouseup]]
* [[MouseEnter/MouseLeave|Mouse events#mouseentermouseleave]]

### [[Methods]]
* [[LoadImage]]

### [[Properties]] editable at runtime
* [[Top/Left/Width/Height|Position and size]]
* [[Tool tip]]
* [[Hidden]]