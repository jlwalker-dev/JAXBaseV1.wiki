The ButtonLayout property determines how buttons are layed out in a CommandGroup control.<br>

Value | Description
 -- | --
0 | Vertical stacking of buttons
1 | (Default) Buttons are laid out horizontally
2 | Free form button arrangement.  You must locate the buttons in the CommandGroup manually.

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