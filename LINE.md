### Remarks
The LINE class is used to draw a line on a form, page, or container.<br><br>

### Properties

Property | Data Type | Read Only| Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array containing errors captured by the ERROR event.
[[Anchor]] | Numeric | | Defines how the edges of the control are bound to the edges of the container.
[[Alignment]] | Numeric | | The alignment of text in the control
[[Autosize]] | Logical | | Specifies if the control can automatically resize to fit the text in the caption.
[[BackColor]] | Numeric | | Integer value representing the RGB background color.
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0).
[[BaseClass]] | Character | Y | JAXBase class this control inherits from.
[[BorderColor]] | Numeric | | Integer value representing the RGB border color.
[[BorderStyle]] | Numeric |  | Border style:    0 – None    1 – Fixed Single    2 – Fixed Dialog    3 – Sizable    (Default)
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y | Name of the class control is based upon.
[[ClassID]] | Character | Y |   | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library.
[[Comment]] | Character |   | User-defined comment for the control.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events.
[[Height]] | Numeric |   | Height of display area in vpixels.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[LineWidth]] | Numeric | | Describes the thickness of the lines when drawing the shape
[[Name]] | Character |   | Name of object.
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[Points]] | Numeric | Y | Number of drawing points is always 2 for a line. 
[[Rotation]] | Numeric |  | Sets the rotation for the line in degrees (0.000 to 360.000)<br><br> Invalid values are ignored.
[[Tag]] | Character |   | User-defined tag.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[Visible]] | Logical | | .F. hides the control
[[Width]] | Numeric |   | Width of display area in vpixels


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
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.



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