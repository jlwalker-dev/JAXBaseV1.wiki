### Status
The Grid class is not rendering correctly and further development is slated for Version 0.7<br><br>

### Remarks
A grid provides a way to view multiple rows and columns of data.<br><br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[ActiveColumn]] | Numeric | | Column number of selected cell
[[ActiveRow]] | Numeric | | Row number of selected cell
[[AError]] | Array | Y | Array of _ERROR    class for errors captured by the ERROR event, if active.
[[AllowAddNew]] | Logical | | Indicates if the user can add a new row to the underlying table
[[AllowAutoColumnFit]] | Logical | | Specifies if double-clicking the row intersection box causes the column to automatically resize
[[AllowCellSelection]] | Logical | | Indicates if the user can enter a cell
[[AllowHeaderSizing]] | Logical | | Indicates if the header can be changed by the user
[[AllowRowSizing]] | Logical | | Indicates if the user can change the row heights
[[Anchor]] | Numeric | | Defines how the    edges of the control are bound to the edges of the container
[[BackColor]] | Numeric | | Integer value representing the RGB background color.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[BorderColor]] | Numeric<br>or Characer | | Integer value representing the RGB border color.
[[BorderStyle]] | Numeric | | Integer value representing border style.
[[BorderWidth]] | Numeric | | Width of the border around the control.
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[ColumnCount]] | Numeric | | Indicates number of columns.  If altered higher or lower, adds or removes columns
[[Comment]] | Character |   | User-defined comment for the control
[[DeleteMark]] | Logical | | Specifies if the deletion mark is shown
[[DragMode]] | Numeric | | 0 = drop allowed (default), 1 = drop not allowed
[[Enabled]] | Logical |   | Indicates if the control can respond to user events
[[FontBold]] | Logical |   | .T. sets the control's font as bold
[[FontItalic]] | Logical |   | .T. sets the control's font as italics
[[FontName]] | Character |   | Name of font in use
[[FontSize]] | Numeric |   | Size of font
[[ForeColor]] | Numeric |   | Integer value representing the RBG foreground color
[[GridLineColor]] | Color | | Color of grid lines
[[GridLineWidth]] | Numeric | | Width of grid lines (ignored in Version 1)
[[HeaderHeight]] | Numeric | | Height of header row
[[Height]] | Numeric |   | Height, in [[vpixels]]
[[Highlight]] | Logical | | Specifies if the cell with focus appears highlighted
[[HighlightBackColor]] | Color | | Hightlight back color for the row with focus
[[HighlightForeColor]] | Color | | Heightlight fore color for the row with focus
[[HighlightRow]] | Logical | | Specifies if the selected row in the grid is outlined
[[HighlightRowLineWidth]] | Numeric | | Specifies the line width of the selected row
[[HighlightStyle]] | Numeric | | Specifies how the hightlighted row appears including after the grid loses focus
[[Left]] | Numeric |   | Leftmost position of control in the parent
[[LeftColumn]] | Numeric | Y | Indicates which column is displayed as the left most column
[[Name]] | Character | | Name of object
[[Objects]] | Object[] | | Array of child objects attached to form
[[Parent]] | Object | Y | Object to which the form is attached
[[ParentClass]] | Character | Y | Class of parent object
[[ReadOnly]] | Logical |   | Prevents user interaction if .T.
[[RecordMark]] | Logical | | Indicates if the record mark is shown
[[RecordSource]] | Character | | Underlying table or object bound to this control
[[RecordSourceType]] | Numeric | | Type of object bound to this control
[[RelativeColumn]] | Numeric | Y | Specifies the active column in the visible portion of the control
[[RelativeRow]] | Numeric | Y | Specifies the active row in the visible portion of the control
[[RightToLeft]] | Logical | | Displays text in right to left order
[[RowColChange]] | Numeric | Y | Indicates the last grid movement
[[RowHeight]] | Numeric | | Sets or gets row height
[[ScrollBars]] | Numeric | | Type of scroll   bars displayed on the form   0 – None   (default), 1 – Horizontal, 2 – Vertical, 3 – Both
[[SelectedItemBackColor]] | Color | | Back color of the cell with focus
[[SelectedItemForeColor]] | Color | | Fore color of the text in the cell with focus
[[TabIndex]] | Numeric | | This controls position in the tab order of controls
[[TabStop]] | Numeric | | Indicates if this control can be reached via the TAB key
[[Tag]] | Character | | User-defined tag.
[[ToolTipText]] | Character | | Text for the tool tip.
[[Top]] | Numeric | | Topmost position of control in the parent
[[Value]] | Varies | | Holds variable value type. Used by the CommandGroup class, otherwise it is a user supplied value.
[[View]] | Numeric | | Specifies the type of view for the grid
[[Visible]] | Logical | | If .F. then this control is invisible
[[Width]] | Numeric | | Width of control

<br>

### Methods
Method | Description
-- | --
[[AddColumn]] | Add a new column to the grid.
[[AddProperty]] | Adds a property to the control.
[[CreateColumns]] | Quickly create the columns of a grid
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
[[KeyPress]] | Executed when a key is pressed.
[[Load]] | Executes before the control is initialized.  Useful for setting the environment for the control.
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

<br>

### Notes
Typically, the grid contains just textbox columns.  AddColumn() allows you to add a specific column type of column as the next column. The following example creates a grid with 10 columns.  First AddColumn() is used to add a checkbox, then _ColumnCount_ brings the number up to 4 by adding 3 Text columns.  After that another AddColumn() for a link in column, and then a total of 10 columns where the remaining are also text box columns.
	
	grd=CREATEOBJECT("grid")
	grd.AddColumn(1)
	grd.ColumnCount=4
	grd.AddColumn(5)
	grd.ColumnCount=10

You can also quickly add columns using the [[CreateColumns]] method<br>

While all listed properties exist in Version 1, they may not work until Version 2.  Which properties will work or not will be marked by the release of Version 1.0<br>

Version 2 will also include Drag and Drop capabilities in most visual controls<br>





<br>

### See Also
[[Column]]<br>
[[Form]]<br>
[[Header]]<br>
[[Class Reference]]<br>
