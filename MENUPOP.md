### Remarks
A MenuPop is equivalent to a pop-up menu in VFP<br><br>


Property | Data Type | Read Only| Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array containing errors captured by the ERROR event.
[[Alignment]] | Numeric | | Specifies the alignment of the caption text.
[[Anchor]] | Numeric | | Defines how the edges of the control are bound to the edges of the container.
[[BackColor]] | Numeric | | Integer value representing the RGB background color.
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0).
[[BaseClass]] | Character | Y | JAXBase class this control inherits from.
[[BorderColor]] | Numeric | | Integer value representing the RGB border color.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y | Name of the class control is based upon.
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library.
[[Comment]] | Character |   | User-defined comment for the control.
[[Enabled]] | Logical |   | Indicates if the control can respond to user events.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Name]] | Character |   | Name of object.
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[RightToLeft]] | Logical |   | Displays text in right to left order.
[[Tag]] | Character |   | User-defined tag.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[ToolTipText]] | Character |   | Text for the tooltip.
[[Width]] | Numeric |   | Width of control

<br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | Add a MenuItem to the MenuPop.
[[DISPLAY]] | Show the MenuPop at a specific location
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
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[Init]] | Executed when a control is created.
[[KeyPress]] | Executed when a key is pressed.
[[When]] | Executed to determine if the control can receive focus.

<br>

### See Also
[[Class Reference]]<br>