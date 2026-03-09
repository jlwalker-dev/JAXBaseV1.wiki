### Remarks

### Properties

Property | Data Type | Attributes | Description
-- | -- | -- | --
AError | Array | P | Array of _ERROR class for errors captured by the ERROR event, if active.
Anchor | Numeric |   | Defines how the edges of the control are bound to the edges of the container
  |   |   |  
BackColor | Numeric |   | Integer value representing the RBG background color
BaseClass | Character | | JAXBase class this control inherits from
  |   |   |   |  
BorderColor  |   |   |  Reserved for future use
BorderWidth  |   |   |  Reserved for future use
Class | Character | P | | Name of the class control is based upon
ClassID | Character | P | JAXBase object ID assigned at initialization
ClassLibrary | Character | P | Indicates if the class is part of a class library
Comment  |   |   |   
ControlSource  |   |   | 
  |   |   | 
DisabledBackColor | Color | | Reserved for future use
DisabledForeColor | Color | | Reserved for future use
DisabledItemBackColor | Color | | Reserved for future use
DisabledItemForeColor | Color | | Reserved for future use
DisplayValue  |   |   |   
Enabled | Logical |   | Indicates if the control can respond to user events
FirstElement  |   |   |   |  
FontBold | Logical |  | .T. sets the control's font as bold
FontItalic | Logical |  | .T. sets the control's font as italics
FontName | Character |  | Name of font in use
FontSize | Numeric |   | Size of font
FontStrikeThrough | Logical |   | .T. sets the control's font as strikethrough
FontUnderline | Logical |   | .T. sets the control's font as underline
ForeColor | Numeric |   | Integer value representing the RBG foreground color
Height | Numeric |   | Height, in    pixels
Left | Numeric |   | Leftmost    position of control in the parent
  |   |   | 
  |   |   | 
MultiSelect  | Logical  |   | .T. means more than one item can be selected
Name | Character | C | Name of object
Parent | Object | R | Object to which the form is attached
ParentClass | Character | P | Class of parent object
RightToLeft | Logical |   | Displays text in right to left order
RowSource  |   |   | 
RowSourceType  |   |   | 
Selected  |   |   | 
SelectedItemBackColor | Color | | Reserved for future use
SelectedItemForeColor | Color | | Reserved for future use
Sorted  | Logical  |   | When set to true (.T.), the list is sorted in case-sensitive alphabetic order
SortType | Numeric | | 0 - No Sort<br>1 - Ascending case-sensitive<br>2 - Descending case-sensitive<br>3 - Ascending case-insensitive<br>4 - Descending case-insensitive
TabIndex | Numeric |   | This controls position in the tab order of controls
TabStop | Numeric |   | Indicates if this control can be reached via the TAB key
Tag  |   |   | 
Top | Numeric |   | Topmost position of control in the parent
ToolTipText  |   |   | 
Value  |   |   | 
Visible | Logical |   | If .F. then this control is invisible
Width | Numeric |   | Width of control



### Methods

Method | Description
-- | --
AddProperty | Adds a property to the control.
Move | Moves the control to a new position.
ReadExpression | Reads an expression.
ReadMethod | Reads a method.
Refresh | Repaints the control and updates any values.
ResetToDefault | Resets properties to default values.
SaveAsClass | Saves the object as a class.
SetToOriginalValue | Sets to the original value.
SetFocus | Sets focus to the control.
WriteExpression | Writes an expression.
WriteMethod | Writes a method to the control.
ZOrder | Sets the z-order of the control.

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

**Notes**<br>
AddItem and AddListItem are identical in use.  If a value is sent, it is converted to character data and added to the list.  If an array is sent, the values in the first column are converted to character data before being added to the list.<br>

RemoveItem and RemoveListItem are identical in use.  Typically, a string value is sent that matches an item to be removed.  However, if a numeric value is sent, whether as a value or as an element in the first column of an array, and it is within the range of 1 to the number of list items, then the list item at that position is removed.  Otherwise, the numeric value is converted into a string and an attempt is made to find and remove a matching item.<br><br>

<br>

### See Also
[[Class Reference]]<br>