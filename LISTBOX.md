### Status
Can be used for testing, but several properties, methods, and events are not yet finished.<br>

<br>

### Remarks
The LISTBOX is a versatile way of allowing the user to select one or more items of related data.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric  |  | Numeric value indicating how the control is anchored to the parent   
[[BackColor]] | Numeric |   | Integer representing the RBG color of the background or string in format 255|255|255
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderStyle]] | Numeric |   | Border style:<br>0 – None<br>1 – Fixed Single<br>2 – Fixed Dialog<br>3 – Sizable (Default)
[[Class]] | Character | Y |  Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Enabled]] | Logical |   | Indicates if the form can respond to user events
[[ErrorText]] | Character | | Used by the ErrorMessage event
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font to use
[[FontSize]] | Numeric |   | Size of font
[[FontStrikeThrough]] | Logical |  | .T. sets the control's font as strikethrough
[[FontUnderline]] | Logical |   | .T. sets the control's font as underline
[[ForeColor]] | Numeric |   | Color of font
[[Format]] | Character | | Format code indicating the type of value (see table below).
[[Height]] | Numeric |   | Height in [[vpixels]]
[[Left]] | Numeric |   | Leftmost position of control in the display area
[[Mask]] | Character | | Characters describing how to format input (see table below).<br> Example: 999-99-999 or yyyyMMdd HH:mm:ss
[[MultiSelect]]  | Logical  |   | .T. means more than one item can be selected
[[Name]] | Character |  | Name of control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[PasswordChar]] | Character | | Mask character to obfuscate the display of the text
[[ReadOnly]] | Logical |   | When .T., the user cannot modify its contents
[[RightToLeft]] | Logical |  | Scale Factor between Text and Graphic user interfaces
[[SelectedItemBackColor]] | Color | | Reserved for future use
[[SelectedItemForeColor]] | Color | | Reserved for future use
[[TabIndex]] | Numeric |   |   
[[TabStop]] | Numeric |   |   
[[Text]] |   |   |     
[[Top]] | Numeric |   | Topmost position of control in display area
[[Visible]] | Logical |   | 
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

<br>

### Notes<br>
_AddItem_ and _AddListItem_ are identical in use.  If a value is sent, it is converted to character data and added to the list.  If an array is sent, the values in the first column are converted to character data before being added to the list.<br>

_RemoveItem_ and _RemoveListItem_ are identical in use.  Typically, a string value is sent that matches an item to be removed.  However, if a numeric value is sent, whether as a value or as an element in the first column of an array, and it is within the range of 1 to the number of list items, then the list item at that position is removed.  Otherwise, the numeric value is converted into a string and an attempt is made to find and remove a matching item.<br><br>

<br>

### See Also
[[ComboBox]]<br>
[[EditBox]]<br>
[[TextBox]]<br>
[[Class Reference]]<br>
