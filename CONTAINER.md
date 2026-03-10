### Remarks<br>
The Container class is a minimal class, similar to the Custom class, but is a visual element that will display on a form and can contain visual and non-visual objects.<br><br>

### Properties

Property | Data Type | Read Only|  Description
-- | -- | -- | -- 
AError | Array | Y |    Array of _ERROR class for errors captured by the ERROR event, if active.
ActiveControl | Object | |  Direct access to current active control (null if none)
Anchor | Numeric | |  
BackColor | Color |  |
BaseClass | Character |  | JAXBase class this control inherits from
BackStyle | Numeric | |
BorderColor | Color | |
BorderWidth | Numeric | | Size of the border in pixels
BorderStyle | Numeric |  | Creates a stylized border<br>0 = Transparent<br>1 = Solid<br>2 = dash<br>3 = dotted<br>4 = dash dot<br>5 = dash dot dot
Class | Character | Y | Name of the class control is based upon
ClassID | Character | Y | JAXBase object ID assigned at initialization
ClassLibrary | Character | Y | Indicates if the class is part of a class library
Comment | Character | 
ControlCount | | 
Dock | Numeric | | Set docking of the container to the form.<br>**0** - None<br>**1** - Left<br>**2** - Right<br>**3** - Top<br>**4** - Bottom<br>**5** - Fill
DotSpacing | Numeric | | Set up a grid of dots in the container with spacing between 0 (off) and 128
Enabled | Logical |   | Indicates if the control can respond to user events
ForeColor | Numeric | |
Height | Numeric | | Height of panel
KeyPreview | Logical |   |  .T. means the form will intercept keystrokes and send them to the KeyPress event
Left | Numeric |   |  Leftmost position of form in the display area
Name | Character |  | Name of control
Objects | Object[] | | Array of child objects attached to form
Parent | Object | Y |  Object to which the control is attached
ParentClass | Character | Y | Class of parent object
Picture | Character | | Name of image from image library, or FQFN of image to use
Tag | Character |  |
TabIndex | Numeric |   |
TabStop | Logical | | 
Top | Numeric |   | 
Visible | Logical | |
Width | Numeric |   |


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
The higher the value of _BorderThickness_, the less area is available for controls.  If you place a control at position 5,5 in the container and begin making the border thicker, the control will move down and to the right 1 pixel for each pixel of thickness.  A container with of 10x10 with a border thickness of 1 has a client area of 8x8.<br>


### See Also

[[Class Reference]]<br>
