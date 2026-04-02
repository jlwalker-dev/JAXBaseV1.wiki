### Remarks
An _optiongroup_ holds a block of related _optionbutton_ objects.

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[Autosize ]]| Logical |   | Specifies if the control will automatically trigger the resize event to fit around the position of the buttons.<br>Useful when adjusting _spacing_ or _buttonlayout_.<br>Manual button adjustments will not trigger the resize event.
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
[[BackStyle]] | | | |
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[BorderColor]] | Color | | Specifies the color of the border.  Default is 255,255,255
[[BorderStyle]] | Numeric | | Specifies the style of line making up the border
[[BorderWidth]] | Numeric | | Specifies the width of the border to place around the barcode image.
[[ButtonCaptions]] | Character | | Sets up captions for buttons using a delimited string
[[ButtonCount]] | Numeric | | Number of buttons in the group (minimum allowed is 2).<br>You must enter a valid value into _buttoncount_ or _buttonnames_ when setting up the command group.
[[ButtonCaptions]] | Character | | Sets up captions for buttons using a delimited string
[[ButtonCount]] | Numeric | | Number of buttons in the group (minimum allowed is 2).<br>You must enter a valid value into _buttoncount_ or _buttonnames_ when setting up the command group.
[[ButtonLayout]] | Numeric | |  0=Vertical<br>1=Horizontal (default)<br>2=Freeform
[[ButtonNames]] | Character | | Allows you to quickly set up the number of buttons and give them names using a delimited string
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ControlCount]] | Numeric | Y |  Number of objects in the group.
[[ControlSource]] | | | Field or variable to which the control is bound
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[Height]] | Numeric |   | Height, in pixels
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[Name]] | Character |  | Name of object
[[Objects]] | Object[] | Y | Collection of objects attached to the control
[[OriginalValue]] | | | |
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Spacing]] | Numeric | | Number of pixels used to pad the buttons in the group. Altering this value affects the positioning and size of all buttons.
[[TabIndex]] | Numeric |  | This controls the tab order of controls
[[TabStop]] | Logical |  | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | 
[[Top]] | Numeric |  | Topmost position of control in the parent
[[ToolTipText]] | Character | | Allows you to quickly add short tooltip captions.
[[Value]] | Numeric |  | Holds the Objects array index position of the selected control. If none are selected, 0 is returned.
[[Visible]] | Logical |  | If .F. then this control is invisible
[[Width]] | Numeric |  | Width of control

<br><br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SetToOriginalValue]] | Sets to the original value.
[[SetFocus]] | Sets focus to the control.
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.
[[ZOrder]] | Sets the z-order of the control.

<br>

### Events

Event | Description
-- | --
[[Click]] | Executed when the user clicks on the control.
[[DblClick]] | Executed when the user double-clicks on the control.
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[GotFocus]] | Executed when a control receives focus.
[[Init]] | Executed when a control is created.
[[InteractiveChange]] | Executed when the control is changed by the user.
[[KeyPress]] | Executed when a key is pressed.
[[LostFocus]] | Executed when a control loses focus.
[[MiddleClick]] | Executed on middle mouse click.
[[MouseDown]] | Executed when a mouse button is pressed.
[[MouseEnter]] | Executed when the user moves the mouse into the control.
[[MouseHover]] | Executed when the mouse hovers over the control.
[[MouseLeave]] | Executed when the user moves the mouse out of the control.
[[MouseMove]] | Executed when the mouse moves over the control.
[[MouseUp]] | Executed when a mouse button is released.
[[MouseWheel]] | Executed when the mouse wheel is scrolled.
[[ProgrammaticChange]] | Executed when the control is changed by code.
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.


<br><br>

### Example

	* Demonstrate OptionGroup class
	oGrp1=CREATEOBJECT("optiongroup")
	oGrp1.AutoSize=.T.
	oGrp1.StackOrder=1 		&& Vertical group
	oGrp1.Captions="Rock;Paper;Scissors;Lizard;Spock"	&& Create 5 options
	oGrp1.Top=30
	oGrp1.Left=25
	
	frmTest=CREATEOBJECT("form")
	frmText.Height=200
	frmText.Width=200
	frmText.ADDOBJECT(oGrp1)
	frmText.SHOW()

### Notes
AddControl allows you to add an _optionbutton_ to a control as a parameter.  If no parameter is passed, a blank _optionbutton_ is created.<br>

Captions provides a way to quickly add option buttons to the control by specifying a semicolon delimited list.  The width of the buttons will be determined by the captions, and the width of the widest button will be used to set the other buttons to that same width.  Each time you update the _Captions_ property, all existing buttons are removed, and new buttons are created.<br>

Attempting to add an _optionbutton_ to a parent control other than an _optiongroup_ will raise an error.<br><br>


### See Also
[[OptionButton]]<br>
[[Form]]<br>
[[Class Reference]]<br>
