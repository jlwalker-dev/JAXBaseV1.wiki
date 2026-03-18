The Spacing property is numeric specifies how many pixels of space must be around each button.  Therefore, the number of pixels between buttons is twice the Spacing property.<br>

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

ButtonCount is found in the following classes: [[CommandGroup]], [[ToolBar]]

### See Also
[[Class Reference]]