

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric | | Defines how the    edges of the control are bound to the edges of the container
[[Autosize]] | Logical |  | Specifies if the    control can automatically resize to fit the text in the caption.
[[BackColor]] | Numeric |  | Integer value    representing the RBG background color
[[BaseClass]] | Character | Y | JAXBase class    this control inherits from
[[Caption]] | Character |   | Hold the text    that is displayed by this control
[[Class]] | Character | Y | Name of the    class control is based upon
[[ClassID]] | Character | Y |   | JAXBase object    ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the    class is part of a class library
[[Enabled]] | Logical |   | Indicates if the    control can respond to user events
[[FontBold]] | Logical |   | .T. sets the    control's font as bold
[[FontItalic]] | Logical |   | .T. sets the    control's font as italics
[[FontName]] | Character |   | Name of font in    use
[[FontSize]] | Numeric |   | Size of font
[[FontStrikeThrough]] | Logical |   | .T. sets the    control's font as strikethrough
[[FontUnderline]] | Logical |   | .T. sets the    control's font as underline
[[ForeColor]] | Numeric |   | Integer value    representing the RBG foreground color
[[Height]] | Numeric |   | Height, in    pixels
[[Left]] | Numeric |   | Leftmost    position of control in the parent
[[Name]] | Character |  | Name of object
[[Parent]] | Object | Y | Object to which    the form is attached
[[ParentClass]] | Character | Y | Class of parent    object
[[RightToLeft]] | Logical |   | Displays text in    right to left order
[[TabIndex]] | Numeric |  | This controls    position in the tab order of controls
[[TabStop]] | Numeric |   | Indicates if    this control can be reached via the TAB key
[[Top]] | Numeric |   | Topmost position    of control in the parent
[[Visible]] | Logical |   | If .F. then this    control is invisible
[[Width]] | Numeric |   | Width of control

<br><br>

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
[[ZOrder]]| Sets the z-order of the control.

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
[[InteractiveChange]] | Executed when the control is changed by the user.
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
[[ProgrammaticChange]] | Executed when the control is changed by code.
[[RightClick]] | Executed on right mouse click.
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

### Notes
A toolbutton can only have a toolbar as a parent.  Attempting to attach a toolbutton to any other object will raise an error.

### See Also
[[Toolbar]]<br>
[[Class Reference]]