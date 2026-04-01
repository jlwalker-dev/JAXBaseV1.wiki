### Status
Can be tested, but mask, format, and several other properties, methods, and events need to be completed.<br>

<br>

### Remarks
The COLUMN is a key component of the GRID and has the ability to handle all data types.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Alignment]] | Numeric | | The alignment of text in the control
[[AutoFit]] | Numeric | | 
[[BackColor]] | Numeric | | Integer representing the RBG color of the background or string in the format "255,255,255"
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Bound]] | Numeric | | 
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ColumnOrder]] | Numeric | | 
[[ColumnType]] | Numeric | Y | Assigned when column is created and specifies the type of column
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlCount]] | | | 
[[ControlSource]] | Character |   | Binds the control to a data source
[[DynamicAlignment]] | Character | | 
[[DynamicBackColor]] | Character | | 
[[DynamicFontBold]] | Character | | 
[[DynamicFontItalic]] | Character | | 
[[DynamicFontName]] | Character | | 
[[DynamicFontSize]] | Character | | 
[[DynamicForeColor]] | Character | | 
[[DynamicInputMask]] | Character | | 
[[Enabled]] | Logical |   | Indicates if the form can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font to use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Color of font
[[Format]] | Character | | Format code indicating the type of value (see table below).
[[InputMask]] | Character | | Characters describing how to format input (see table below).<br> Example: 999-99-999 or yyyyMMdd HH:mm:ss<br>The input mask length must match the length of the maximum length allowed
[[Name]] | Character | | Name of control
[[Objects]] | | | 
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[ReadOnly]] | Logical | | When true (.T.), the user cannot modify its contents
[[Resizeable]] | Logical | |
[[SelectOnEntry]] | Logical | | Specifies if the contents of the control should be selected when the control receives focus
[[SelectedBackColor]] | Numeric<br>or Character | | Background color when selected.
[[Sparse]] | Logical | | 
[[Tag]] | Character | | User-defined tag
[[ToolTipText]] | Character | | Text for the tool tip.
[[Visible]] | Logical | | Indicates if the control is visible
[[Width]] | Numeric |   | Width of control

<br><br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | _**Not available at this time**_
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[RemoveObject]] | _**Not available at this time**_
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SetAll]] | 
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
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Example


<br>

### Notes
The Column object's events will bubble up to the events of the parent Grid if there is no code or the code contains the DODEFAULT function.<br>

At present, a Column will only contain two objects in its Objects property, which is done during initialization.  The first is the standard Header class and the second is the control in the column based on the [[ColumnType]] property.  Any attempt to add or remove an object after initializatio will raise an error.  Version 2 will address this shortcoming.<br>

<br>

### See Also
[[ComboBox]]<br>
[[Grid]]<br>
[[Image]]<br>
[[TextBox]]<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>



