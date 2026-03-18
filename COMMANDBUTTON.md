### Remarks
A command button provides a way to initiate an event by the user.  When clicked, the CLICK event is executed.<br>

### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
[[AError]] | Array | P |   | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | 0 | Defines how the    edges of the control are bound to the edges of the container
[[Autosize]] | Logical |   | .F. | Specifies if the    control can automatically resize to fit the text in the caption.
[[BackColor]] | Numeric |   | 240,240,240 | Integer value    representing the RBG background color
[[BaseClass]] | Character | P | LABEL | JAXBase class    this control inherits from
[[Caption]] | Character |   | BUTTONx | Hold the text    that is displayed by this control
[[Class]] | Character | P | LABEL | Name of the    class control is based upon
[[ClassID]] | Character | P |   | JAXBase object    ID assigned at initialization
[[ClassLibrary]] | Character | P |   | Indicates if the    class is part of a class library
[[Enabled]] | Logical |   | .T. | Indicates if the    control can respond to user events
[[FontBold]] | Logical |   | .F. | .T. sets the    control's font as bold
[[FontItalic]] | Logical |   | .F. | .T. sets the    control's font as italics
[[FontName]] | Character |   | Ariel | Name of font in    use
[[FontSize]] | Numeric |   | 10 | Size of font
[[FontStrikeThrough]] | Logical |   | .F. | .T. sets the    control's font as strikethrough
[[FontUnderline]] | Logical |   | .F. | .T. sets the    control's font as underline
[[ForeColor]] | Numeric |   | 0,0,0 | Integer value    representing the RBG foreground color
[[Height]] | Numeric |   | 150 | Height, in    pixels
[[Left]] | Numeric |   | 0 | Leftmost    position of control in the parent
[[Name]] | Character | C | FORMx | Name of object
[[Parent]] | Object | R |   | Object to which    the form is attached
[[ParentClass]] | Character | P |   | Class of parent    object
[[RightToLeft]] | Logical |   | .F. | Displays text in    right to left order
[[TabIndex]] | Numeric |   | 0 | This controls    position in the tab order of controls
[[TabStop]] | Numeric |   | .T. | Indicates if    this control can be reached via the TAB key
[[Top]] | Numeric |   | 0 | Topmost position    of control in the parent
[[Visible]] | Logical |   | .T. | If .F. then this    control is invisible
[[Width]] | Numeric |   | 150 | Width of control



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



### See Also
[[Class Reference]]<br>
