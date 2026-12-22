### Remarks


### Properties

Property | Data Type | Read Only |Description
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
[[ControlSource]] | Character |   | Binds the control to a data source
[[DragMode]] | Numeric | | 0 = drop allowed (default), 1 = drop not allowed
[[Enabled]] | Logical |   | Indicates if the control can respond to user events.
[[FontBold]] | Logical |   | .T. sets the control's font as bold.
[[FontItalic]] | Logical |   | .T. sets the control's font as italics.
[[FontName]] | Character |   | Name of font in use.
[[FontSize]] | Numeric |   | Size of font.
[[Height]] | Numeric |   | Height, in pixels.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[MaxLength]] | Numeric |   | Maximum length of text allowed in the control. 0 = no limit
[[Name]] | Character |   | Name of object.
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[PasswordChar]] | Character |   | Mask character to obfuscate the display of the text
[[ReadOnly]] | Logical |   | Prevents user interaction if .T.
[[RightToLeft]] | Logical |   | Displays text in right to left order.
[[ScrollBars]] | Numeric |   | 0 – None, 1 –    Horizontal, 2 – Vertical, 3 – Both
[[SelLen]] | Numeric | |
[[SelStart]] | Numeric | |
[[SelText]] | Numeric | |
[[TabIndex]] | Numeric |   | This control's position in the tab order of controls.
[[TabStop]] | Logical |   | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character |   | User-defined tag.
[[Text]] | Character |   |   |  
[[TextAlignment]] | Numeric |   | 0 – Left, 1 – Right, 2 – Center
[[TextLength]] | Numeric |   | Length of text in the control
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