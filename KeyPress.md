The KeyPress event occurs when a control has focus and the user presses any key on the keyboard. The following variables are made available:

* [[__UI_CtrlIsDown|Keyboard modifiers]]
* [[__UI_AltIsDown|Keyboard modifiers]]
* [[__UI_ShiftIsDown|Keyboard modifiers]]
* [[__UI_KeyHit]]

The __UI_KeyHit variable can be modified to pass different values to the control that has focus, as the KeyPress event is triggered before the keypress is actually processed.

## Controls that respond to KeyPress events:
* [[Button]]
* [[Textbox]]
* [[Checkbox]]
* [[Radio button]]
* [[List]]
* [[Dropdown list|List]]
* [[Track bar/Slider|Track bar]]
* [[Progress bar]]