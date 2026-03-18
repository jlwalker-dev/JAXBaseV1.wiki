### Remarks
A command button group creates a block of related command buttons.

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[Autosize ]]| Logical |   | Specifies if the control will automatically trigger the resize event to fit around the position of the buttons.<br>Useful when adjusting _spacing_ or _buttonlayout_.<br>Manual button adjustments will not trigger the resize event.
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
BackStyle | | | |
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[ButtonCaptions]] | Character | | Sets up captions for buttons using a delimited string
[[ButtonCount]] | Numeric | | Number of buttons in the group (minimum allowed is 2).<br>You must enter a valid value into _buttoncount_ or _buttonnames_ when setting up the command group.
[[Buttonlayout]] | Numeric | |  0=Vertical<br>1=Horizontal (default)<br>2=Freeform
[[ButtonNames]] | Character | | Allows you to quickly set up the number of buttons and give them names using a delimited string
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ControlCount]] | Numeric | Y |  Number of objects in the group.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[Height]] | Numeric |   | Height, in pixels
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[Name]] | Character |  | Name of object
[[Objects]] | Object[] | Y | Collection of objects attached to the control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[RightToLeft]] | Logical |   | Displays text in right to left order if true (.T.)
[[Spacing]] | Numeric | | Number of pixels used to pad the buttons in the group. Altering this value affects the positioning and size of all buttons.
[[TabIndex]] | Numeric |  | This controls the tab order of controls
[[TabStop]] | Logical |  | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | 
[[Top]] | Numeric |  | Topmost position of control in the parent
[[ToolTipText]] | Character | | Allows you to quickly add short tooltip captions.
[[Visible]] | Logical |  | If .F. then this control is invisible
[[Width]] | Numeric |  | Width of control

<br><br>

### Methods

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

### Example

	* Demonstrate CommandGroup class
	cGrp1=CREATEOBJECT("commandgroup")
	with cGrp1
		.AutoSize=.T.
		.StackOrder=1    && Horizontal group
		.ButtonCaptions="Prev;Next;Add;Edit"   && Set captions
		.ButtonNames="btnPrev;btnNext;btnAdd;btnEdit"   && Create 4 buttons
		.Top=160
		.Left=25
		.SetAll("buttons","bordercolor",RGB(0,0,255))  && Set all button borders to bright blue
	endwith
	
	frmTest=CREATEOBJECT("form")
	frmText.Height=200
	frmText.Width=200
	frmText.ADDOBJECT(cGrp1)
	frmText.SHOW()

### Notes
AddControl allows you to any JAX base class object to a control with optional parameters.<br>

_ButtonCaptions_ provides a way to quickly add captions to the buttons by specifying a comma or semicolon delimited list.
* Captions that are empty will not change the associated button
* Captions equal to an asterisk "*" will make the button invisible and disable it, otherwise the button will be made visible and enabled.
* _ButtonCaptions_ is not destructive, meaning you can specify new button captions at any time.

_ButtonNames_ provides a way to quickly name buttons by specifying a comma or semicolon delimited list.
* By default, a button in a command group is named CommandX where x is the order it was created.
* A blank name entry will not rename the associated button
* _ButtonNames_ is destructive.  If you specify fewer names that buttons already there, it will remove the extra.<br>
&nbsp;&nbsp;&nbsp;&nbsp;**Examples:**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Create 5 buttons but only name the first three: **_buttonnames_="name1;name2;name3;;;"**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Create 5 buttons with default names: **_buttonnames_=";;;;;;" or _buttoncount_=5**<br>
&nbsp;&nbsp;&nbsp;&nbsp;Blank buttons must be terminated with a delimiter<br>

Unlike most controls, the Valid event fires when a button is selected, then the Click event fires.  This design is because the buttons are providing a value to the command group.  If you wish to prevent this, you can overwrite the button's click method.

### See Also
[[CommandButton]]<br>
[[Form]]<br>
[[Properties]]<br>
[[Methods and Events]]<br>
[[Class Reference]]<br>
