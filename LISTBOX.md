### Remarks

### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR    class for errors captured by the ERROR event, if active.
Anchor | Numeric |   | 0 | Defines how the    edges of the control are bound to the edges of the container
  |   |   |   |  
BackColor | Numeric |   | 240,240,240 | Integer value    representing the RBG background color
BaseClass | Character | P | LABEL | JAXBase class    this control inherits from
  |   |   |   |  
BorderColor  |   |   |   |  Reserved for future use
BorderWidth  |   |   |   |  Reserved for future use
Class | Character | P | LABEL | Name of the    class control is based upon
ClassID | Character | P |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the    class is part of a class library
Comment  |   |   |   |  
ControlSource  |   |   |   |  
  |   |   |   |  
DisabledBackColor | Color | | | Reserved for future use
DisabledForeColor | Color | | | Reserved for future use
DisabledItemBackColor | Color | | | Reserved for future use
DisabledItemForeColor | Color | | | Reserved for future use
DisplayValue  |   |   |   |  
Enabled | Logical |   | .T. | Indicates if the    control can respond to user events
FirstElement  |   |   |   |  
FontBold | Logical |   | .F. | .T. sets the    control's font as bold
FontItalic | Logical |   | .F. | .T. sets the    control's font as italics
FontName | Character |   | Ariel | Name of font in    use
FontSize | Numeric |   | 10 | Size of font
FontStrikeThrough | Logical |   | .F. | .T. sets the    control's font as strikethrough
FontUnderline | Logical |   | .F. | .T. sets the    control's font as underline
ForeColor | Numeric |   | 0,0,0 | Integer value    representing the RBG foreground color
Height | Numeric |   | 150 | Height, in    pixels
Left | Numeric |   | 0 | Leftmost    position of control in the parent
  |   |   |   |  
  |   |   |   |  
MultiSelect  | Logical  |   |   |  .T. means more than one item can be selected
Name | Character | C | FORMx | Name of object
Parent | Object | R |   | Object to which    the form is attached
ParentClass | Character | P |   | Class of parent object
RightToLeft | Logical |   | .F. | Displays text in right to left order
RowSource  |   |   |   |  
RowSourceType  |   |   |   |  
Selected  |   |   |   |  
SelectedItemBackColor | Color | | | Reserved for future use
SelectedItemForeColor | Color | | | Reserved for future use
Sorted  |   |   |   | When set to true (.T.), the list is sorted in case-sensitive alphabetic order
TabIndex | Numeric |   | 0 | This controls    position in the tab order of controls
TabStop | Numeric |   | .T. | Indicates if    this control can be reached via the TAB key
Tag  |   |   |   |  
Top | Numeric |   | 0 | Topmost position    of control in the parent
ToolTipText  |   |   |   |  
Value  |   |   |   |  
Visible | Logical |   | .T. | If .F. then this    control is invisible
Width | Numeric |   | 150 | Width of control



### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object
AddItem | Adds one or more items to the current listbox
AddListItem | Adds one or more items to the current listbox
AddMethod | Adds a user defined method to an object
Clear | Clears all items from the listbox
MEUpdate | Allows you to insert new code into most methods or events before initialization.  Methods or events that contain code after    initialization cannot be updated.
Refresh | Repaints the    control and updates any values
RemoveItem | Removes one or more items from the listbox
RemoveListItem | Removes one or more items from the listbox

<br>

**Notes**<br>
AddItem and AddListItem are identical in use.  If a value is sent, it is converted to character data and added to the list.  If an array is sent, the values in the first column are converted to character data before being added to the list.<br>

RemoveItem and RemoveListItem are identical in use.  Typically, a string value is sent that matches an item to be removed.  However, if a numeric value is sent, whether as a value or as an element in the first column of an array, and it is within the range of 1 to the number of list items, then the list item at that position is removed.  Otherwise, the numeric value is converted into a string and an attempt is made to find and remove a matching item.<br><br>

<br>

### Events

Event | Description
-- | --
Click | Executed when the user clicks on the control
DblClick |
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
GotFocus | Executed when a control receives focus
Init | Executed when a control is created
Load | First event to be executed after the control's properties are initialized
LostFocus | Executed when a control loses focus
MiddleClick |
MouseDown |
MouseEnter | Executed when the user moves the mouse into the control
MouseHover |
MouseLeave | Executed when the user moves the mouse out of the control
MouseMove |
MouseUp |
MouseWheel |
RightClick |
Valid | Executed before the control loses focus
VisibleChanged |

<br>

### See Also
[[Class Reference]]<br>