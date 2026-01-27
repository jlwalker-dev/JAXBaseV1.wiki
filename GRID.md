### Remarks
A grid provides a way to view multiple rows and columns of data.

### Properties

Property | Data Type | Attributes | Description
-- | -- | -- | -- 
AError | Array | P | Array of _ERROR class for errors captured by the ERROR event, if active.
Anchor | Numeric |   | Defines how the edges of the control are bound to the edges of the container
Autosize | Logical |   | Specifies if the control can automatically resize to fit the text in the caption.
BackColor | Numeric |   |  Integer value representing the RBG background color
BaseClass | Character | P | JAXBase class this control inherits from
Caption | Character |   | Hold the text that is displayed by this control
Class | Character | P | Name of the class control is based upon
ClassID | Character | P | JAXBase object ID assigned at initialization
ClassLibrary | Character | P | Indicates if the class is part of a class library
ColumnCount | Numeric | | Lists number of columns.  If altered higher or lower, adds or removes columns.  When adding, it adds column type 0 (text box).
Enabled | Logical |   | Indicates if the control can respond to user events
FontBold | Logical |   | .T. sets the control's font as bold
FontItalic | Logical |   | .T. sets the control's font as italics
FontName | Character |   | Name of font in use
FontSize | Numeric |   | Size of font
FontStrikeThrough | Logical |   | .T. sets the control's font as strikethrough
FontUnderline | Logical |   | .T. sets the control's font as underline
ForeColor | Numeric |   | Integer value representing the RBG foreground color
Height | Numeric |   | Height, in pixels
Left | Numeric |   | Leftmost position of control in the parent
Name | Character | C | Name of object
Parent | Object | R | Object to which the form is attached
ParentClass | Character | P |Class of parent object
RightToLeft | Logical |   | Displays text in right to left order
Selected | Logical | | Set to true if this control has been selected
TabIndex | Numeric |   | This controls position in the tab order of controls
TabStop | Numeric |   | Indicates if this control can be reached via the TAB key
Top | Numeric |   | Topmost position of control in the parent
Value | Numeric | | Returns 1 if selected, 0 if not.  If set as a logical value, returns same value as _selected_.
Visible | Logical | | If .F. then this control is invisible
Width | Numeric |   | Width of control



### Methods

Method | Description
-- | --
AddColumnn | ADDCOLUMN(nType)<br>Adds a column to the grid based on the numeric parameter passed and increases the columncount by 1.<br><br>**nType**<br>0 - Normal textbox<br>1 - Checkbox<br>2- Combobox<br>3 - Button<br>4 - Image<br>5 - Link
AddProperty | ADDPROPERTY(cName, eValue)<br>Adds a property using character expression _cName_ with the value contained in _eValue_ expression
AddMethod | ADDMETHOD(cName)<br>Adds a user defined method to an object
MEUpdate | MEUPDATE(cName,cCode)<br>Allows you to insert new source code into most methods or events.<br>_Note:_ Changing code during execution of the class has the potential to cause unpredictable results.
Refresh | REFRESH<br>Repaints the control and updates any values


### Events

Event | Description
-- | --
AfterRowColChange | Executes after focus is set to a cell in a dfferent row or column.
Click | Executed when the user clicks on the control
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
GotFocus | Executed when a control receives focus
Init | Executed when a control is created
RowColChange| Executed when the row or column changes
LostFocus | Executed when a control loses focus
MouseEnter | Executed when the user moves the mouse into the control
MouseLeave | Executed when the user moves the mouse out of the control


### Notes
Typically, the grid contains just textbox columns.  AddColumn() allows you to place a different type of column wherever you want. The following example creates a grid with 10 columns, placing a checkbox in column 1, a link in column 5, and the rest being text box columns.
	
	grd=CREATEOBJECT("grid")
	grd.AddColumn(1)
	grd.ColumnCount=4
	grd.AddColumn(5)
	grd.ColumnCount=10




### See Also
[[Form]]<br>
[[Class Reference]]<br>
