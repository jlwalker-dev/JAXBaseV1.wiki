The ButtonCaptions property allows you to quickly set up captions for buttons by setting this property with a semicolon delimited string.<br>

ButtonCaptions is non-destructive and will not change the number of buttons in the command group.<br>

Empty captions will not change the button caption, but will enable it.<br>

If there are not enough captions in the string, the remaining buttons are not updated.<br>

If there are too many captions in the string, the remaining captions are ignored.<br>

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

ButtonCaptions is found in the following classes: [[CommandGroup]], [[OptionGroup]]

### See Also
[[Class Reference]]