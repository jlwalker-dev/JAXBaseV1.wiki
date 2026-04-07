### Status
Can be tested, but mask, format, and several other properties, methods, and events need to be completed.<br>

<br>

### Remarks
The CODEBOX is useful for writing scripts and programs.  It has the ability to support tab spacing, indentation, and syntax coloring.  It also has a find/replace function.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Alignment]] | Numeric | | The alignment of text in the control
[[Anchor]] | Numeric | | Instructs JAXBase as to how the control is anchored to the parent control
[[BackColor]] | Numeric | | Integer representing the RBG color of the background or string in the format 255\|255\|255
[[BackStyle]] | Numeric | | Determines if the background is opaque (1) or transparent (0)
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Numeric | | Integer value representing the RGB border color
[[BorderStyle]] | Numeric |   | Value indicating the type of border
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlSource]] | Character |   | Binds the control to a data source
[[DisabledBackColor]] | Numeric<br>or Character | Y | Background color when disabled.
[[DisabledForeColor]] | Numeric<br>or Character | Y | Foreground color when disabled.
[[Enabled]] | Logical |   | Indicates if the form can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font to use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Color of font
[[Height]] | Numeric |   | Height in [[vpixels]]
[[Left]] | Numeric |   | Leftmost position of control in the display area
[[Margin]] | Numeric | | Specifies the spacing around the borders of the control
[[Name]] | Character |  | Name of control
[[NullDisplay]] | Character | | Text displayed for null values
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[ReadOnly]] | Logical |   | When .T., the user cannot modify its contents
[[RightToLeft]] | Logical | | Scale Factor between Text and Graphic user interfaces
[[SelLength]] | Numeric | | Starting position of the selected text
[[SelStart]] | Numeric | | Length of the selected text
[[SelText]] | Numeric | | The text that has been selected
[[SelectOnEntry]] | Logical | | Specifies if the contents of the control should be selected when the control receives focus
[[SelectedBackColor]] | Numeric<br>or Character | | Background color when selected.
[[SelectedForeColor]] | Numeric<br>or Character | | Foreground color when selected.
[[TabIndex]] | Numeric | | This control's position in the tab order of controls.
[[TabStop]] | Logical | | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character | | User-defined tag
[[Text]] | Character  | Y |  Returns all text in the text-entry area of the control
[[ToolTipText]] | Character | | Text for the tool tip.
[[Top]] | Numeric | | Topmost position of control in display area
[[Value]] | | | Returns the value of the text<br>(e.g. Numeric in Numeric out, Logical in Logical out, etc)
[[Visible]] | Logical | | Indicates if the control is visible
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
[[ResetToDefault]] | Resets properties to default values.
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

<br>

### Example

	

<br>

### Notes



<br>

### See Also
[[EditBox]]<br>
[[Form]]<br>
[[Label]]<br>
[[Spinner]]<br>
[[TextBox]]<br>
[[Program Editor]]<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>




