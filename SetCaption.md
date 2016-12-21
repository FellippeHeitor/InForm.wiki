The SetCaption methods changes a control's [[caption]] and parses for hot-key indicators.

Syntax:

    SetCaption ControlName$, "Caption"

Notice that you must pass a control's name, not its ID.

Examples:

    SetCaption "Button1", "&OK"
    SetCaption Control(Button1).Name, "&OK"

The ampersand symbol (&) is used to indicate that the following letter is going to be used as a hot-key, meaning that the user will be able to hold Alt and press the letter to activate this control.

##Notes
The SetCaption method can be bypassed altogether as you can manipulate the [[Caption]]() array directly, but by doing so the hot-key indicators won't be parsed.

    Caption(Button1) = "Your caption"