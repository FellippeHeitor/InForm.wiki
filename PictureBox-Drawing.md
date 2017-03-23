You can use a PictureBox control as a drawing canvas and use all QB64 drawing commands. To do so, use the methods **BeginDraw** and **EndDraw**:

    BeginDraw PictureBox1 'Replace PictureBox1 with the actual ID of the desired PictureBox
    'Drawing code goes here
    EndDraw PictureBox1

A good place to add code that updates a PictureBox's software drawing is the [[BeforeUpdateDisplay]] event handler (SUB __UI_BeforeUpdateDisplay), as it is run before every form repaint.

###### Examples
Code showcasing the technique:
* **Starfield** http://www.qb64.net/forum/index.php?topic=14008.msg121377#msg121377
* **Maze generator** http://www.qb64.net/forum/index.php?topic=14003.msg121316#msg121316
* **Fireworks** http://www.qb64.net/forum/index.php?topic=13993.msg121186#msg121186

#### See also:
[[Picture box]]