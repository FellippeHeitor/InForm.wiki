The BeforeUnload event is triggered right before your form is closed, and gives you a chance to perform any cleanup routines (or data saving routines) before leaving.

If you want to cancel the quit request, set the [[__UI_UnloadSignal|Global variables]] variable to [[False|Constants]].