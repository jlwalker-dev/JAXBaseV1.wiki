### Remarks
An option button is a component of an option group, providing a way to create a "select one" list of options.

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
AError | Array | Y |   | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[Autosize]] | Logical |  | Specifies if the control can automatically resize to fit the text in the caption.
[[BackColor]] | Numeric | | Integer value representing the RBG background color
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Caption]] | Character |   | Hold the text that is displayed by this control
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FontBold]] | Logical |  | .T. sets the control's font as bold
[[FontItalic]] | Logical | | .T. sets the control's font as italics
[[FontName]] | Character | | Name of font in use
[[FontSize]] | Numeric |  | Size of font
[[ForeColor]] | Numeric |   | Integer value representing the RBG foreground color
[[Height]] | Numeric |   | Height, in pixels
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[Name]] | Character  | | Name of object
[[Parent]] | Object | Y | Object to which the form is attached
[[ParentClass]] | Character | Y | Class of parent object
[[RightToLeft]] | Logical |   | Displays text in right to left order
[[Selected]] | Logical | | Set to true if this control has been selected
[[TabIndex]] | Numeric | | This controls position in the tab order of controls
[[TabStop]] | Numeric |  | Indicates if this control can be reached via the TAB key
[[Top]] | Numeric |   | Topmost position of control in the parent
[[Value]] | Numeric |  | By default holds the index position in the optiongoup
[[Visible]] | Logical | | If .F. then this control is invisible
[[Width]] | Numeric |  | Width of control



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
An option button can only have an option group for a parent.  Attempting to attach an option button to any other object type will raise an error.<br><br>



### See Also
[[Form]]<br>
[[OptionGroup]]<br>
[[Class Reference]]<br>
