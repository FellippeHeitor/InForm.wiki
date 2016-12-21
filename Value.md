Returns the Value of a control, according to the following list:

* [[ListBox]], [[Dropdown List]]: Value indicates the selected item.
* [[CheckBox]], [[Radio Button]], [[Menu item|Menus]]: Value indicates whether the button is checked ([[True|Constants]] or -1) or not ([[False|Constants]] or 0).
* [[TrackBar]]: Value indicates the current value selected by the user.
* [[ProgressBar]]: Indicates the progress. Can't be greater than the .[[Max]] property.