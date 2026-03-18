The ButtonCount property allows you to set the number of buttons in a CommandGroup.<br>

ButtonCount is destructive and will add or delete buttons as needed.<br>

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

ButtonCount is found in the following classes: [[CommandGroup]], [[OptionGroup]], [[ToolBar]]

### See Also
[[Class Reference]]