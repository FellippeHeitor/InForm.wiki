**__UI_ForceRedraw** is a [[global variable|Global Variables]] that triggers a redraw for all form controls when it's set to [[True|Constants]]. When it's not set to [[True|Constants]], controls are redrawn only when changes in their properties are detected.

    __UI_ForceRedraw = True

It's automatically set back to False after the next form repaint is executed.