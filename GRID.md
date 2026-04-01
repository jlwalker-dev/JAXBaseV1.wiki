### Status
The Grid class is not rendering correctly and further development is slated for Version 0.7<br><br>

### Remarks
A grid provides a way to view multiple rows and columns of data.<br><br>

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

<br>

### Methods

Method | Description
-- | --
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
Click | Executed when the user clicks on the control.
DblClick | Executed when the user double-clicks on the control.
Destroy | Executed before a control is released from memory.
Error | Executed if an unhandled error occurs.
GotFocus | Executed when a control receives focus.
Init | Executed when a control is created.
InteractiveChange | Executed when the control is changed by the user.
KeyPress | Executed when a key is pressed.
LostFocus | Executed when a control loses focus.
MiddleClick | Executed on middle mouse click.
MouseDown | Executed when a mouse button is pressed.
MouseEnter | Executed when the user moves the mouse into the control.
MouseHover | Executed when the mouse hovers over the control.
MouseLeave | Executed when the user moves the mouse out of the control.
MouseMove | Executed when the mouse moves over the control.
MouseUp | Executed when a mouse button is released.
MouseWheel | Executed when the mouse wheel is scrolled.
ProgrammaticChange | Executed when the control is changed by code.
RangeHigh | Executed for range high.
RangeLow | Executed for range low.
RightClick | Executed on right mouse click.
UIEnable | Executed when UI is enabled.
Valid | Executed when changed interactively.
VisibleChanged | Executed when visibility changes.
When | Executed to determine if the control can receive focus.

<br>

### Notes
Typically, the grid contains just textbox columns.  AddColumn() allows you to place a different type of column wherever you want. The following example creates a grid with 10 columns, placing a checkbox in column 1, a link in column 5, and the rest being text box columns.
	
	grd=CREATEOBJECT("grid")
	grd.AddColumn(1)
	grd.ColumnCount=4
	grd.AddColumn(5)
	grd.ColumnCount=10

<br>

### See Also
[[Form]]<br>
[[Class Reference]]<br>
