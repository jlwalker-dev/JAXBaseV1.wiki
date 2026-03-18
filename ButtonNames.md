The ButtonNames property determines the names of the buttons in the command group.<br>

The ButtonNames property is non-destructive and the name string is delimited by semicolons.<br>

If too many names are provided, the extra are ignored, while too few will leave the remaining buttons unchanged.<br>

If a name is blank, the button's name property is unchanged.<br>

To set the number of buttons, use the [[ButtonCount]] property.

Altering this property will initiate an update to the group.<br>

### Example

	* Create a command group with 5 buttons, set their captions
	* and names, then disable buttons 3 - 5
	oBgp=CREATEOBJECT("CommandGroup")
	oBgp.Width = 200
	oBgp.Height = 40
	oBgp.Captions="Prev;Next;Add;Edit;Del"
	oBgp.ButtonNames="btnPrev;btnNext;btnAdd;btnEdit;btnDel"
	oBgp.Captions=";;*;*;*"
	oBgp.Spacing=4      && Set spacing around each button to 4 pixels
	oBgp.ButtonLayout=1 && Create a horizontal button group
	oBgp.ButtonCount=5  && This causes the buttons to be displayed

ButtonLayout is found in the following classes: [[CommandGroup]], [[OptionGroup]], [[ToolBar]]

### See Also
[[Class Reference]]