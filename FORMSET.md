### Remarks
All objects that are visible in JAXBase must be attached to a form class.  A form provides the visible pallet area for displaying information and allowing user control.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
Activecontrol | Object | R |   | Direct reference to the current active form
AError | Array | P |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
BaseClass |   |   | FORM | JAXBase Class   this control inherits from
BorderStyle | Numeric |   | 3 | Border style: 0 –   None, 1 – Fixed Single,    2 – Fixed Dialog,   3 – Sizable (Default)
Class | Character | P | FORM | Name of the class   control is based upon
ClassID | Character | P |   | JAXBase object ID   assigned at initialization
ClassLibrary | Character | P |   | Indicates if the   class is part of a class library
ControlCount | Numeric | R | 0 | Number of objects   on the form.
Enabled | Logical |   | .T. | Indicates if the   form can respond to user events
Name | Character | D | FORMx | Name of form
Objects | Object[] | P |   | Array of child   objects attached to form
Parent | Object | R |   | Object to which   the form is attached
ParentClass | Character | P |   | Class of parent   object

D – Read/Write before initialization, read only once initialized<br>
R – Read Only<br>
P – Protected and cannot be modified<br>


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
The FormSet is simply a container for holding a collection of forms and cannot be accessed by the user interface.<br>


### See Also
[[Form]] Class<br>
[[Class Reference]]<br>
