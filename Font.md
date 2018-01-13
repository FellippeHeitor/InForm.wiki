The Font property holds the handle of the loaded font associated with a control. It must be set using the [[SetFont|Font#setfont-method]] method and must not be directly manipulated with QB64's builtin font commands.

## SetFont method

    Control(ControlID).Font = SetFont(FontName$, FontSize%, Attributes$)

* FontName$ must reference a font file. Both TTF and OTF fonts are accepted.
* Multiple fonts can be specified as alternatives in case one fails to load. Indicate the desired fonts separated by a question mark.
    * If you don't specify a path, the current path is used.
    * In Windows, if a path isn't specified the default font location **C:\Windows\Font** is searched.
* FontSize% is in pixels, not points.
* Attributes$ follow QB64's _LOADFONT parameters, but notice that BOLD and ITALIC parameters mostly have no effect, as there is usually a separate font file rendered with such attributes for different fonts.
    * MONOSPACE will work to load a font with all characters having the same _FONTWIDTH.

You can also use QB64's builtin fonts (_FONT 16 or _FONT 8). To do so, specify only the FontSize% parameter:

Examples:

    Control(Label1).Font = SetFont("", 8, "")
    Control(Label2).Font = SetFont("", 16, "")

To specify a font at design time, use the following syntax in the editor:

    fontfile*attributes*size

The default font for new controls is:

     segoeui.ttf**12

Use a question mark (?) to specify multiple fonts. This is useful when you wish to specify replacement fonts in case the desired font isn't found or can't be loaded.

     Control(ControlID).Font = SetFont("font1.ttf?relative/path/font2.ttf?c:\absolutpath\font3.ttf", FontSize%, Attributes$)

If you don't set a control's font property, it will inherit its container's font (either the main form or a frame, if any).

## Controls that can use the Font property:
* [[Button]]
* [[Label]]
* [[Textbox]]
* [[Checkbox]]
* [[Radio button]]
* [[List]]
* [[Dropdown list|List]]
* [[Progress bar]]
* [[Frame]]