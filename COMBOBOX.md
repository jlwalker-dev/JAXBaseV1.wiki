### Status
Capable of basic testing, but many properties and methods are still in development.  Some properties may be added to the "wait for Version 2" list.<br>

<br>

### Remarks
A combo box initially displays a single item until you select the combo box.  It then displays a list of items that you can choose an item from.  You can enter information in the text box portion or select an item from the list box portion of the control.<br>

<br>

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active
[[Alignment]] | Numeric | | Specifies the alignment of the caption text
[[Anchor]] | Numeric |   | Defines how the edges of the control are bound to the edges of the container
[[BackColor]] | Numeric |   | Integer value representing the RBG background color
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Numeric | | Integer value representing the RGB border color
[[BorderStyle]] | Numeric | | Integer value representing border style
[[BorderWidth]] | Numeric | | Width of the border around the control
[[BoundColumn]] | Numeric | | Column to which the value is bound
[[BoundTo]] | Logical | | If .F., use the _ListIndex_ while .T. means to use the numeric value column listed in _BoundColumn_
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ColumnCount]] | Numeric | | Numer of columns in the _List_ array, 0 and 1 mean a 1D array
[[ColumnLines]] | Logical | | .T. causes column lines to appear between displayed columns.<br>(Slated for Ver 2)
[[ColumnWidths]] | Character | | A comma-delimited list of integers specifying the width in [[vpixels]] for each column.<br>(Slated for Ver 2)
[[Comment]] | Character |   | User-defined comment for the control
[[ControlSource]] | Character |   | Binds the control to a data source
[[DisabledBackColor]] | Color | | Back color of disabled control
[[DisabledForeColor]] | Color | | Text color of disabled control
[[DisabledItemBackColor]] | Color | | Back color of disabled items
[[DisabledItemForeColor]] | Color | | Text color of disabled items
[[DisplayCount]] | Numeric | | Number of items to display in the drop down
[[DisplayValue]] | Character | | Displays the contents of the first column of the selected item
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FirstElement]] | | | Specifies which element from List[] is first displayed
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font in use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Integer value representing the RBG foreground color
[[Format]] | | | Specifies the input and output format of the Value property
[[Height]] | Numeric | | Height, in pixels
[[HideSelection]] | | | If .T., the selected item appears selected even if the control loses focus
[[IncrementalSearch]] | | | Specifies if the control uses incremental search based on keyboard input
[[InputMask]] | | | Specifies how data is entered and displayed
[[ItemBackColor]] | | | The color used as the background of items in the control
[[ItemData]] | | | Retrieves the numeric value manually set prior to use
[[ItemForeColor]] | | | The color used to display the text of items in the control
[[ItemIDData]] | | | Retrieves the ID assigned by JAXBase
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[List]] | Numeric[] | Y | The array used to access the items in the control
[[ListCount]] | Numeric | Y | Number of items in the List array
[[ListIndex]] | Numeric | Y | The current item index from the array
[[ListItem]] | Collection[] | Y | Array holding the list item information for the combo box
[[ListItemID]] | Numeric | Y | The current item ID from the array
[[Margin]] | Numeric | Y | The margin width used in the text
[[MaxLength]] | Numeric |   | Maximum height when dropdown is displayed
[[Name]] | Character |  | Name of object
[[NewIndex]] | Numeric | Y | Index of the most recently added item
[[NewItemID]] | Numeric | Y | Item ID of the most recently added item
[[NullDisplay]] | Character | | The value to use when a null value is encountered
[[NumberOfElements]] | | | Limits the number of items that an array can have in the list
[[Padding]] | Numeric | | Number of pixels used to pad between the border of the control and it's contents
[[Parent]] | Object | Y | Object to which the form is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Picture]] | Character | | The name of the graphics file or field to used in the control (Version 2)
[[PictureSelectionDisplay]] | Numeric | | Controls how the picture specified in the Picture property is displayed (Version 2)
[[ReadOnly]] | Logical | | Specifies if the control is read only
[[RightToLeft]] | Logical |   | Displays text in right to left order
[[RowSource]] | Character | | Specifies the source of the values
[[RowSourceType]] | Numeric | | Specifies the type of source - **Warning: JAXBase has some differences from VFP.**
[[Selected]] | Logical | | .T. if an item has been selected
[[SelectedBackColor]] | Color | | The background color of the selected item in the text box portion of the control
[[SelectedForeColor]] | Color | | The text color of the selected item in the text box portion of the control
[[SelectedID]] | Logical | Y | The ID of the selected item
[[SelectedItemForeColor]] | Color | | The background color of the selected item in the dropdown portion of the control
[[SelectedItemBackColor]] | Color | | The text color of the selected item in the dropdown portion of the control
[[SelLength]] | Numeric | | The starting position of selected text
[[SelStart]] | Numeric | | The length of selected text
[[SelText]] | Character | | The text that has been selected
[[Sorted]] | Logical | | Specifies if the list is sorted
[[TabIndex]] | Numeric | | This controls position in the tab order of controls
[[TabStop]] | Numeric | | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | Unused by JAXBase, but useful for placing string information into the class object.
[[Text]] | Character | | The text displayed in the text box portion of the control
[[Top]] | Numeric |  | Topmost position of control in the parent
[[TopIndex]] | Numeric | Y | Index of the topmost item shown in the list
[[TopItemID]] | Numeric | Y | Item ID of the topmost item shown in the list
[[ToolTipText]] | Character | | Tool tip text displayed for the control
[[Value]] | | | The value of the bound column of the selected item
[[Visible]] | Logical | | If .F. then this control is invisible
[[Width]] | Numeric | | Width of control

<br>

### Methods

Method | Description
-- | --
[[AddItem]] | Used to add a new row to the list based on list index
[[AddListItem]] | Used to add a new item to the list based on item ID
[[AddProperty]] | Adds a property to the control
[[Clear]] | Clears the items from the control
[[IndextToItemID]] | Returns the index for a given item ID
[[ItemIDToIndex | Returns the Item ID for a given index
[[Move]] | Moves the control to a new position
[[ReadExpression]] | Reads an expression
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values
[[RemoveItem]] | Removes an item based on index
[[RemoveListItem]] | Removes an item based on item ID
[[Requery]] | Refreshes the control by reading in the row source again
[[ResetToDefault]] | Resets the property/method to the inherited value
[[SaveAsClass]] | Saves the object as a class.
[[SetFocus]] | Sets focus to the control
[[WriteExpression]] | Writes an expression
[[WriteMethod]] | Writes a method to the control
[[ZOrder]] | Sets the z-order of the control

<br>

### Events

Event | Description
-- | --
[[Click]] | Executed when the user clicks on the control
[[DblClick]] | Executed when the user double-clicks on the control
[[Destroy]] | Executed before a control is released from memory
[[DownClick]] | Executed when the down arrow is pressed to navigate the list
[[Error]] | Executed if an unhandled error occurs
[[GotFocus]] | Executed when a control receives focus
[[Init]] | Executed when a control is created
[[InteractiveChange]] | Executed when the control is changed by the user
[[KeyPress]] | Executed when a key is pressed
[[LostFocus]] | Executed when a control loses focus
[[MiddleClick]] | Executed on middle mouse click
[[MouseDown]] | Executed when a mouse button is pressed
[[MouseEnter]] | Executed when the user moves the mouse into the control
[[MouseHover]] | Executed when the mouse hovers over the control
[[MouseLeave]] | Executed when the user moves the mouse out of the control
[[MouseMove]] | Executed when the mouse moves over the control
[[MouseUp]] | Executed when a mouse button is released
[[MouseWheel]] | Executed when the mouse wheel is scrolled
[[ProgrammaticChange]] | Executed when the control is changed by code
[[RangeHigh]] | Returns the number of elements to display
[[RangeLow]] | Returns the number of the first element displayed
[[RightClick]] | Executed on right mouse click
[[UpClick]] | Executed when the up arrow key is pressed to navigate the list
[[Valid]] | Executed when changed interactively
[[VisibleChanged]] | Executed when visibility changes
[[When]] | Executed to determine if the control can receive focus

<br>

### Notes
The backslash ("\\") is a special character when used in item expression, and the following rules apply:
* You can disable an item in a list box or combo box by adding a single backslash to the beginning of the expression.
* Any multiple of two backslashes used in the expression is displayed as a single backslash. For example, two backslashes used together display as one, and three or four backslashes together display as two. 
* If the expression begins with multiple backslashes, the item is not disabled. If you want to disable an item that begins with multiple backslashes, add a backslash and a close bracket (]) to the beginning of the item. For example, the following disables the UNC path item: 

`oForm.oList.AddItem("\]\\\Server\\Share\\Folder")`

List and ListItem arrays are expected to have array subscripts when used, such as:
	
	cItem=myCombo.List[1]

If the arraay subscripts are missing, then List and ListItem will both return empty strings.  This is consistent with other XBase languages.

<br>

### Example
	
	* Display a combo box with some font choices
	ocbo=createobject("combobox",[Name="cboFont";top=0;left=360;height=23;width=150;borderwidth=1])
	with ocbo
	    .AddItem("Courier New")
	    .AddiIem("Ariel")
	    .AddiIem("Times New Roman")
	    .ListIndex=1   && Display Courier New
	endwith

<br>

### See Also
[[Class Reference]]<br>

