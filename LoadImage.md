The LoadImage method is used to load a valid image file into a control's helper canvas. It is used to assign icons to [[buttons|Button]] or [[menu items|Menus]] as well as to assign an image file to a [[Picture box]] control.

Usage:

    LoadImage Control(ControlID), ImageFile$

If the ImageFile$ specified can't be found or isn't a valid image, one of the following will happen:
* For [[Button]] and [[Menu item|Menus]] controls, the method ignores the failed load attempt.
* For [[Picture box]] controls, an "image not found" or "invalid image file" warning is shown in the control's canvas.

To reset a control's canvas, pass an empty ImageFile$ to the LoadImage method:

    LoadImage Control(ControlID), ""