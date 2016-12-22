The [[global variable|Global variables]] __UI_UnloadSignal will be set to True if the user requested the program to be closed, either by clicking the X button on the title bar or by hitting Alt+F4 (Windows only).

In an [[BeforeUnload]] event, set this variable to False to cancel the quit request.