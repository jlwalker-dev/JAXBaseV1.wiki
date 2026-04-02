### Status
Can be tested, but some properties, methods, and events are not yet functional.<br>

<br>

### Remarks
Used to create a menu item that for adding to a menu.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[BackColor]] | Numeric<br>or String |   | Integer value representing the RBG background color.  If a string, must be in r,g,b format.
[[BackStyle]] | N | | Setting the value to 0 causes the control's background to be transparent while setting to 1 makes it opaque
[[BaseClass]] | Character | Y |  JAXBase class this control inherits from
[[Caption]] | Character | | Text displayed in the control
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ControlCount]] | Numeric | Y |  Number of objects in the group.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font to use
[[FontSize]] | Numeric |   | Size of font
[[Icon]] | Character |   | File name of icon placed to left of caption
[[Name]] | Character |  | Name of object
[[Objects]] | Object[] | Y | Collection of objects attached to the control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[RightToLeft]] | | |
[[Tag]] | Character | | 
[[ToolTipText]] | Character | | Used to add tooltip captions.
[[Visible]] | Logical |  | If .F. then this control is invisible

<br><br>

### Methods

Method | Description
-- | --
AddProperty | Adds a property to the control.
Move | Moves the control to a new position.
ReadExpression | Reads an expression.
ReadMethod | Reads a method.
Refresh | Repaints the control and updates any values.
ResetToDefault | Resets properties to default values.
SaveAsClass | Saves the object as a class.
SetToOriginalValue | Sets to the original value.
SetFocus | Sets focus to the control.
WriteExpression | Writes an expression.
WriteMethod | Writes a method to the control.
ZOrder | Sets the z-order of the control.

<br>

### Events

Event | Description
-- | --
Click | Executed when the user clicks on the control.
DblClick | Executed when the user double-clicks on the control.
Destroy | Executed before a control is released from memory.
Error | Executed if an unhandled error occurs.
GotFocus | Executed when a control receives focus.
Init | Executed when a control is created.
InteractiveChange | Executed when the control is changed by the user.
KeyPress | Executed when a key is pressed.
LostFocus | Executed when a control loses focus.
MiddleClick | Executed on middle mouse click.
MouseDown | Executed when a mouse button is pressed.
MouseEnter | Executed when the user moves the mouse into the control.
MouseHover | Executed when the mouse hovers over the control.
MouseLeave | Executed when the user moves the mouse out of the control.
MouseMove | Executed when the mouse moves over the control.
MouseUp | Executed when a mouse button is released.
MouseWheel | Executed when the mouse wheel is scrolled.
ProgrammaticChange | Executed when the control is changed by code.
RangeHigh | Executed for range high.
RangeLow | Executed for range low.
RightClick | Executed on right mouse click.
UIEnable | Executed when UI is enabled.
Valid | Executed when changed interactively.
VisibleChanged | Executed when visibility changes.
When | Executed to determine if the control can receive focus.

### Notes
A menuitem can only have a menuitem or menubar as a parent.  Attempting to attach a menu item to any other object will raise an error.

### See Also
[[Menu]]<br>
[[Class Reference]]<br>