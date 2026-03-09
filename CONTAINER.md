### Remarks<br>
The Container class is a minimal class, similar to the Custom class, but is a visual element that will display on a form and can contain visual and non-visual objects.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR class for errors captured by the ERROR event, if active.
ActiveControl | Object | | | Direct access to current active control (null if none)
Anchor | Numeric | | 
BackColor | Color | | 
BaseClass | Character | P | CONTAINER| JAXBase class this control inherits from
BackStyle | Numeric | |
BorderColor | Color | |
BorderWidth | Numeric | |
Class | Character | P | CONTAINER | Name of the class control is based upon
ClassID | Character | P |   | JAXBase object ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the class is part of a class library
Comment | Character | | 
ControlCount | | 
Dock | Numeric | | | Set docking of the container to the form.<br>**0** - None<br>**1** - Left<br>**2** - Right<br>**3** - Top<br>**4** - Bottom<br>**5** - Fill
DotSpacing | Numeric | | | Set up a grid of dots in the container with spacing between 0 (off) and 128
Enabled | Logical |   | .T. | Indicates if the control can respond to user events
ForeColor | Numeric | | |
Height | Numeric | | | Height of panel
KeyPreview | Logical |   | .F. | .T. means the form will intercept keystrokes and send them to the KeyPress event
Left | Numeric |   | 0 | Leftmost position of form in the display area
Name | Character | D | CONTAINERx | Name of control
Objects | Object[] | P |   | Array of child objects attached to form
Parent | Object | R |   | Object to which the control is attached
ParentClass | Character | P |   | Class of parent object
Picture | Character | | | Name of image from image library, or FQFN of image to use
Tag | Character | P |   |
TabIndex | Numeric |   | 0 | 
TabStop | Logical | | |
Top | Numeric |   | 0 | 
Visible | Logical | | |
Width | Numeric |   | 0 | 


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


### See Also

[[Class Reference]]<br>
