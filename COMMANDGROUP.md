### Remarks
A command button group creates a block of related command buttons.

### Properties

Property | Data Type | Attributes | Default  | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR class for errors captured by the ERROR event, if active.
Anchor | Numeric |   | 0 | Defines how the edges of the control are bound to the edges of the container
Autosize | Logical |   | .T. | Specifies if the control will automatically trigger the resize event to fit around the position of the buttons.<br>Useful when adjusting _spacing_ or _buttonlayout_.<br>Manual button adjustments will not trigger the resize event.
BackColor | Numeric<br>or String |   | 240,240,240 | Integer value representing the RBG background color.  String must be in r,g,b format.
BaseClass | Character | P | CommandGroup | JAXBase class this control inherits from
ButtonCaptions | Character | | | Sets up captions for buttons using a delimited string
Buttonlayout | Numeric | | 1 | 0=Vertical<br>1=Horizontal<br>2=Freeform
ButtonNames | Character | | Allows you to quickly set up the number of buttons and give them names using a delimited string
Class | Character | P | commandgroup | Name of the class control is based upon
ClassID | Character | P |   | JAXBase object ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the class is part of a class library
ControlCount | Numeric | | | 2 | Number of buttons in group
Enabled | Logical |   | .T. | Indicates if the control can respond to user events
Height | Numeric |   | 40 | Height, in pixels
Left | Numeric |   | 0 | Leftmost    position of control in the parent
Name | Character | C | CmdGroup | Name of object
Parent | Object | R |   | Object to which    the form is attached
ParentClass | Character | P |   | Class of parent    object
RightToLeft | Logical |   | .F. | Displays text in    right to left order
Spacing | Numeric | | 6 | Number of pixels used to pad the buttons in the group. Alteringg this value affects the positioning of all buttons.
TabIndex | Numeric |   | 0 | This controls    position in the tab order of controls
TabStop | Numeric |   | .T. | Indicates if    this control can be reached via the TAB key
Top | Numeric |   | 0 | Topmost position    of control in the parent
Visible | Logical |   | .T. | If .F. then this    control is invisible
Width | Numeric |   | 174 | Width of control

<br><br>

### Methods

Method | Description
-- | --
AddControl | Adds a button to the Objects array.  If a button object is not provided, one is created.
AddMethod | Adds a user defined method to an object
AddProperty | Adds a property to an object
MEUpdate | Allows you to insert new code into most methods or events before initialization.  Methods or events that contain code after initialization cannot be updated.
Refresh | Repaints the control and updates any values
RemoveControl | Removes a button from the Objects array by name or index.
SetAll | Set a property to a value for all objects of specified class or base class


<br>

### Events

Event | Description
-- | --
Click | Executed when the user clicks on the control
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
GotFocus | Executed when a control receives focus
Init | Executed when an control is created
LostFocus | Executed when a control loses focus
MouseEnter | Executed when the user moves the mouse into the control
MouseLeave | Executed when the user moves the mouse out of the control
Resize | Resize actions depend on the _buttonlayout_ property<br>0 - Align all buttons vertically, adjusting their size and position within the border of the command group<br>1 - Align all buttons horizontally, adjusting their size and position within the border of the command group.<br>2 - Adjust the border of the command group to fit around the buttons.
Valid | Executed when a button is pressed

### Example

	* Demonstrate CommandGroup class
	cGrp1=CREATEOBJECT("commandgroup")
	with cGrp1
	    .AutoSize=.T.
	    .StackOrder=1 				&& Horizontal group
	    .Captions="btnPrev;btnNext;btnAdd;btnEdit"	&& Create 4 buttons
	    .Captions="Prev;Next;Add;Edit"		&& Put captions in the 4 buttons
	    .Top=160
	    .Left=25
	endwith
	
	frmTest=CREATEOBJECT("form")
	frmText.Height=200
	frmText.Width=200
	frmText.ADDOBJECT(cGrp1)
	frmText.SHOW()

### Notes
AddControl allows you to add a button to a control as a parameter.  If no parameter is passed, a blank button is created.<br>

_ButtonCaptions_ provides a way to quickly add captions to the buttons by specifying a comma or semicolon delimited list.
* Captions that are empty will not change the associated button
* Captions equal to an asterisk "*" will make the button invisible and disable it, otherwise the button will be made visible and enabled.
* _ButtonCaptions_ is not destructive, meaning you can specify new button captions at any time.

_ButtonNames_ provides a way to quickly name buttons by specifying a comma or semicolon delimited list.
* By default, a button in a command group is named CommandX where x is the order it was created.
* A blank name entry will not rename the associated button
* _ButtonNames_ is destructive.  If you specify fewer names that buttons already there, it will remove the excess.


### See Also
[[CommandButton]]<br>
[[Form]]<br>
[[Properties]]<br>
[[Methods and Events]]<br>
[[Class Reference]]<br>
