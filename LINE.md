### Remarks
The LINE class is used to draw a lines on a form, page, or container.<br><br>

### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
AError | Array |   |   | Array of _ERROR    class
Anchor |   |   |   |  
Autosize |   |   |   |  
BackColor | Color |   | 240,240,240 | Integer representing the RBG color of the background or a string in "r,g,b" format.
BackStyle |   |   |   |  
BaseClass | Character |   | LABEL | JAXBase class this control inherits from
BorderColor | Color  |   |   |  240,240,240 | Integer representing the RBG color of the line or a string in "r,g,b" format.
BorderStyle | Numeric |   | 3 | Border style:    0 – None, 1 – Solid,    2 – Dotted, 3 – Dashed
BorderWidth |   |   |   |  
Class | Character |   | LABEL | Name of the class control is based upon
ClassID | Character |   |   | JAXBase object ID assigned at initialization
ClassLibrary | Character |   |   | Indicates if the class is part of a class library
Curvature |   |   |   | _Not used by line class_
Enabled | Logical |   | .T. | Indicates if the control can respond to user events
FillColor | Color  |   | _Not used by line class_
FillStyle | Numeric  |   | 1 |  _Not used by line class_
Height | Numeric |   | 150 | Height of line area in pixels
Left | Numeric |   | 0 | Leftmost position of line drawing area
Name | Character |   | Line| Name of control
Parent | Object |   |   | Object to which the control is attached
ParentClass | Character |   |   | Class of parent object
Points | Numeric | R | 2 | Number of drawing points.  Always 2 for the line class.
Polypoints | | | | _Not used by line class_
Rotation | Numeric |   | 0 |  Sets the rotation for the line in degrees (0.000 to 360.000)<br><br> Invalid values are ignored.
Scale | Numeric | | 0 | _Not used by line class_
Tag |   |   |   |  
Top | Numeric |   | 0 | Topmost position of line drawing area
Visible | Logical |   | .T. |  
Width | Numeric |   | 150 | Width in pixels of the line dawing area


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



### Note
A line is a shape with 2 points.<br>

Shapes have true transparency because they use a picturebox to hold the shape.  However, the click and other events are active in the entire area of the picture box and not just the shape's area.<br>

If you want to put a shape around a control, the control should be added after the shape or use the zorder method to bring the control to the front or send the picture box to the back.<br>

The shape area and the shape size, by default, are the same and can cause a size inconsistency when rotation is applied.  However, the scale value can be used to change that.<br>

Example: A square with a scale=100 at with rotation=0 has different length sides than one at rotation=45.  Setting the scale at 80 makes it possible to have a rotating square with the sides the same length as it rotates.<br><br>

### See Also
[[Picture]]<br>
[[Shape]]<br>
[[Class Reference]]<br>