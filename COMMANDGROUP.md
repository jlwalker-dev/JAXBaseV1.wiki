### Status
Can be tested, but some properties, methods, and events are not yet functional.<br>

<br>

### Remarks
A command button group creates a block of related command buttons.

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
[[BackStyle]] | N | | Setting the value to 0 causes the control's background to be transparent while setting to 1 makes it opaque
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[BorderColor]] | Color | | Sets the color of the border (default is black 0,0,0)
[[BorderStyle]] | Numeric | | Integer value representing border style.
[[BorderWidth]] | Numeric | | Sets the width of the border for a control
[[ButtonCaptions]] | Character | | Sets up captions for buttons using a delimited string
[[ButtonCount]] | Numeric | | Number of buttons in the group (minimum allowed is 2).<br>You must enter a valid value into _buttoncount_ or _buttonnames_ when setting up the command group.
[[Buttonlayout]] | Numeric | |  0=Vertical<br>1=Horizontal (default)<br>2=Freeform
[[ButtonNames]] | Character | | Allows you to quickly set up the number of buttons and give them names using a delimited string
[[ButtonPictures]] | Character | | Allows you to quickly set up the pictures for each button in the group
[[ButtonToolTips]] | Character | | Quickly set up tool tip text for the buttons in the control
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
[[Spacing]] | Numeric | | Number of pixels used to pad the buttons in the group. Altering this value affects the positioning and size of all buttons.
[[TabIndex]] | Numeric |  | This controls the tab order of controls
[[TabStop]] | Logical |  | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | 
[[ToolTipText]] | Character | | Allows you to quickly add short tooltip captions.
[[Top]] | Numeric |  | Topmost position of control in the parent
[[Value]] | N | | Value indicating which button was pressed
[[Visible]] | Logical |  | If .F. then this control is invisible
[[Width]] | Numeric |  | Width of control

<br><br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | Allows you to add an object to the control
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Used to read an expression as shown on the property sheet of an editor.
[[ReadMethod]] | Used to read the source code of a method. Typically, used by an editor application.
[[Refresh]] | Repaints the control and updates any values.
[[RemoveObject]] | Removes object from the control
[[ResetToDefault]] | Resets properties to default value of the control.
[[SaveAsClass]] | Saves the object as a class.
[[SetAll]] | Sets a specific property in all child objects to a value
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
[[InteractiveChange]] | Executed when the control is changed by the user.
[[Init]] | Executed when a control is created.
[[KeyPress]] | Executed when a key is pressed.
[[Load]] | Executed before a control is created.  Useful for setting environment for the control.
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
[[Resize]] | Executed when the control's size is altered.
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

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

<br>

### Notes
AddProperty will only accept objects with a base class of CommandButton.<br>

_ButtonCaptions_ provides a way to quickly add captions to the buttons by specifying a comma or semicolon delimited list.
* Captions that are empty will not change the associated button
* Captions equal to an asterisk "*" will make the button invisible and disable it, otherwise the button will be made visible and enabled.
* _ButtonCaptions_ is not destructive, meaning you can specify new button captions at any time.

_ButtonNames_ provides a way to quickly name buttons by specifying a comma or semicolon delimited list.
* By default, a button in a command group is named CommandX where x is the order it was created.
* A blank name entry will not rename the associated button
* If you do not specify enough names in the list, the remaining buttons are left unchanged.<br>

_ButtonPictures_ provides a way to quickly assign pictures by specifying a comma or semicolon delimited list.
* _ButtonPictures_ is not destructive.  If you do not specify enough names in the list, the remaining buttons are left unchanged.
* If the name is blank, the current picture is untouched.
* If the name is an asterisk (*), the picture is removed and the control becomes invisible.

The button's click event will send its position value to the CommandGroup value property.  You can override this behavior by overwriting the click event of each button in the command group.<br>

<br>

### See Also
[[CommandButton]]<br>
[[Form]]<br>
[[Properties]]<br>
[[Methods and Events]]<br>
[[Class Reference]]<br>
