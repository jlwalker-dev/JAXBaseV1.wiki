### Remarks
A combo box initially displays a single item until you select the combo box.  It then displays a list of items that you can choose an item from.  You can enter information in the text box portion or select an item from the list box portion of the control.<br>

<br>

### Properties

Property | Data Type | ReadOnly | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Alignment]] | Numeric | | Specifies the alignment of the caption text.
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[BackColor]] | Numeric |   | Integer value representing the RBG background color
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Numeric | | Integer value representing the RGB border color.
[[BorderStyle]] | Numeric | | Integer value representing border style.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[BoundColumn]] | Numeric | | Column to which the value is bound.
[[BoundTo]] | Logical | | .T. binds the column to the value
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y |   | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ColumnCount]] | Numeric | | 
[[ColumnLines]] | Logical | | .T. causes column lines to appear between displayed columns.<br>(Slated for Ver 2)
[[ColumnWidths]] | Character | | A comma-delimited list of integers specifying the width in [[vpixels]] for each column.<br>(Slated for Ver 2)
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlSource]] | Character |   | Binds the control to a data source.
[[DisabledBackColor]] | Color | |
[[DisabledForeColor]] | Color | |
[[DisabledItemBackColor]] | Color | |
[[DisabledItemForeColor]] | Color | |
[[DisplayCount]] | Numeric | |
[[DisplayValue]] | Character | |
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FirstElement]] | | | 
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font in use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Integer value representing the RBG foreground color
[[Format]] | | | 
[[Height]] | Numeric |   | Height, in pixels
[[HideSelection]] | | | 
[[IncrementalSearch]] | | | 
[[InputMask]] | | | 
[[ItemBackColor]] | | | 
[[ItemData]] | | | 
[[ItemForeColor]] | | | 
[[ItemIDData]] | | | 
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[List]] | string[] | Y | 
[[ListCount]] | Numeric | Y |
[[ListIndex]] | Numeric | Y |
[[ListItem]] | Character | Y |
[[ListItemID]] | Numeric | Y | 
[[Margin]] | Numeric | Y | 
[[MaxLength]] | Numeric |   | Maximum height when dropdown is displayed.
[[Name]] | Character |  | Name of object
[[NewIndex]] | Numeric | Y | 
[[NewItemID]] | Numeric | Y | 
[[NullDisplay]] | Character | | 
[[NumberOfElements]] | | | 
[[Parent]] | Object | Y | Object to which the form is attached
[[ParentClass]] | Character | Y | Class of parent object
[[PictureSelectionDisplay]] | Numeric | | 
[[ReadOnly]] | Logical | | 
[[RightToLeft]] | Logical |   | Displays text in right to left order
[[RowSource]] | Character | | 
[[RowSourceType]] | Numeric | | 
[[Selected]] | Logical | | 
[[SelectedBackColor]] | Color | | 
[[SelectedForeColor]] | Color | | 
[[SelectedItemForeColor]] | Color | | 
[[SelectedItemBackColor]] | Color | | 
[[SelectedID]] | Logical | Y | 
[[SelLength]] | Numeric | | 
[[SelStart]] | Numeric | | 
[[SelText]] | Character | | 
[[Sorted]] | Logical | | 
[[TabIndex]] | Numeric |   | This controls position in the tab order of controls
[[TabStop]] | Numeric |   | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | 
[[Text]] | Character | | 
[[Top]] | Numeric |  | Topmost position of control in the parent
[[TopIndex]] | Numeric | Y | 
[[TopItemID]] | Numeric | Y | 
[[ToolTipText]] | Character | | 
[[Value]] | | | 
[[Visible]] | Logical | | If .F. then this    control is invisible
[[Width]] | Numeric | | Width of control

<br>

### Methods

Method | Description
-- | --
[[AddItem]] |
[[AddListItem]] |
[[AddProperty]] | Adds a property to the control.
[[Clear]] |
[[IndextToItemID]] |
[[ItemIDToIndex |
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[RemoveItem]] |
[[RemoveListItem]] |
[[Requery]] |
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SetFocus]] | Sets focus to the control.
SetViewPort |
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
[[DownClick]] | Executed when the down arrow is pressed to navigate the list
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
[[RangeHight]] |
[[RangeLow]] | 
[[RightClick]] | Executed on right mouse click.
[[UpClick]] | Executed when the up arrow key is pressed to navigate the list
[[Valid]] | Executed when changed interactively.
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Notes
The backslash ("\\") is a special character when used in item expression, and the following rules apply:
* You can disable an item in a list box or combo box by adding a single backslash to the beginning of the expression.
* Any multiple of two backslashes used in the expression is displayed as a single backslash. For example, two backslashes used together display as one, and three or four backslashes together display as two. 
* If the expression begins with multiple backslashes, the item is not disabled. If you want to disable an item that begins with multiple backslashes, add a backslash and a close bracket (]) to the beginning of the item. For example, the following disables the UNC path item: 

`oForm.oList.AddItem("\]\\\Server\\Share\\Folder")`

<br>

### See Also
[[Class Reference]]<br>

