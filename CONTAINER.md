### Remarks<br>
The Container class is a minimal class, similar to the Custom class, but is a visual element that will display on a form and can contain visual and non-visual objects.<br><br>

### Properties

Property | Data Type | Read Only|  Description
-- | -- | -- | -- 
[[AError]] | Array | Y |    Array of _ERROR class for errors captured by the ERROR event, if active.
[[ActiveControl]] | Object | |  Direct access to current active control (null if none)
[[Anchor]] | Numeric | | Defines how the edges of the control are bound to the edges of the container.
[[BackColor]] | Numeric | | Integer value representing the RGB background color.
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0).
[[BaseClass]] | Character | Y | JAXBase class this control inherits from.
[[BorderColor]] | Numeric | | Integer value representing the RGB border color.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[BorderStyle]] | Numeric |  | Creates a stylized border<br>0 = Transparent<br>1 = Solid<br>2 = dash<br>3 = dotted<br>4 = dash dot<br>5 = dash dot dot
[[Class]] | Character | Y | Name of the class control is based upon.
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library.
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlCount]] | | Number of objects attached to this control
[[Dock]] | Numeric | | Set docking of the container to the form.<br>**0** - None<br>**1** - Left<br>**2** - Right<br>**3** - Top<br>**4** - Bottom<br>**5** - Fill
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[ForeColor]] | Numeric | |
[[Height]] | Numeric |   | Height, in pixels.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[KeyPreview]] | Logical |   |  .T. means the form will intercept keystrokes and send them to the KeyPress event
[[Name]] | Character |   | Name of object.
[[Objects]] | Object[] | | Array of child objects attached to form
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[Picture]] | Character |   | Picture to display.
[[TabIndex]] | Numeric |   | This control's position in the tab order of controls.
[[TabStop]] | Logical |   | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character |   | User-defined tag.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[ToolTipText]] | Character |   | Text for the tooltip.
[[Visible]] | Logical | | .F. hides the control
[[Width]] | Numeric |   | 150 | Width of form



### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[SaveAsClass]] | Saves the object as a class.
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


### Notes
The higher the value of _BorderThickness_, the less area is available for controls.  If you place a control at position 5,5 in the container and begin making the border thicker, the control will move down and to the right 1 pixel for each pixel of thickness.  A container with of 10x10 with a border thickness of 1 has a client area of 8x8.  This design decision was made because UI design tends to require containers be a specific size that does not change except via the resize event.<br>


### See Also

[[Form]]<br>
[[PageFrame]]<br>
[[Class Reference]]<br>
