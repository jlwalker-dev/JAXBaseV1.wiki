### Remarks


### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR    class for errors captured by the ERROR event, if active.
Anchor |   | C |   |  
BackColor | Numeric |   | 240,240,240 | Integer    representing the RBG color of the background
BaseClass | Character | P | LABEL | JAXBase class    this control inherits from
BorderStyle | Numeric |   | 3 | Border style:    0 – None    1 – Fixed Single    2 – Fixed Dialog    3 – Sizable    (Default)
Class | Character | P | LABEL | Name of the    class control is based upon
ClassID | Character | P |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the    class is part of a class library
Enabled | Logical |   | .T. | Indicates if the    form can respond to user events
ErrorText | Character |   |   | Used by the    ErrorMessage event to display a message
FontBold | Logical |   | .F. | .T. sets the    controls font as bold
FontItalic | Logical |   | .F. | .T. sets the    controls font as italics
FontName | Character |   | Ariel | Name of font to    use
FontSize | Numeric |   | 10 | Size of font
FontStrikeThrough | Logical |   | .F. | .T. sets the    controls font as strikethrough
FontUnderline | Logical |   | .F. | .T. sets the    controls font as underline
ForeColor | Numeric |   | 0,0,0 | Color of font
Height | Numeric |   | 150 | Height, in    pixels
Left | Numeric |   | 0 | Leftmost    position of form in the display area
MaxLength | Numeric |   |   | Maximum length    of text allowed in the control. 0 = no limit
Name | Character | C | FORMx | Name of form
Parent | Object | P |   | Object to which    the form is attached
ParentClass | Character | P |   | Class of parent    object
PasswordChar | Character |   |   | Mask character    to obfuscate the display of the text
ReadOnly | Logical |   | .F. | When .T., the    user cannot modify its contents
RightToLeft | Logical |   | .F. | Scale Factor    between Text and Graphic user interfaces
ScrollBars | Numeric |   | 2 | 0 – None, 1 –    Horizontal, 2 – Vertical, 3 – Both
TabIndex | Numeric |   | 0 |  
TabStop | Numeric |   | .T. |  
Text | Character |   |   |  
TextAlignment | Numeric |   |   | 0 – Left, 1 –    Right, 2 – Center
TextLength | Numeric |   | 0 | Length of text    in the control
Top | Numeric |   | 0 | Topmost position    of form in display area
Visible | Logical |   | .T. |  
Width | Numeric |   | 150 | Width of form
WordWrap | Logical |   | .F. | Value of true    (.T.) turns on wordwrap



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



### Notes


### See Also

[[Class Reference]]<br>