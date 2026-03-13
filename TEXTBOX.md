### Remarks
The TEXTBOX is one of the primary ways of allowing the user to enter information.  It has the ability to handle all data types and provides the ability to format input.

<br><br>

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[Anchor]] | Numeric  |  |    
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
[[Name]] | Character |  | Name of control
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[PasswordChar]] | Character | | Mask character to obfuscate the display of the text
[[ReadOnly]] | Logical |   | When .T., the user cannot modify its contents
[[RightToLeft]] | Logical |  | Scale Factor between Text and Graphic user interfaces
[[TabIndex]] | Numeric |   |   
[[TabStop]] | Numeric |   |   
[[Text]] |   |   |     
[[Top]] | Numeric |   | Topmost position of control in display area
[[Visible]] | Logical |   | 
[[Width]] | Numeric |   | Width of control

**Attributes**<br>
C – Read/Write before initialization, read only once initialized<br>
R – Read Only once initialized.<br>
P – Protected and cannot be modified<br><br>

<br><br>

_**Format Codes**_<br>
Code | Return Type | Description
 -- | -- | --
@D | Date      | Default mask is MM/dd/yyyy
@T | DateTime  | Default mask is MM/dd/yyyy HH:mm:ss (24 hour time)
@L | Logical   | Accepts only .T. or .F. as values and display
@B | Logical   | Accepts T,F as input and display
@Y | Logical   | Accepts Y,N as input and display
@N | Numeric   | Numeric input, including negative numbers with the default mask of 999999.99
@! | Character | Character input with characters being capitalized and allows any characters, number, or symbol
@E | Character | Simple email validation
@C | Character | Formatted character input that returns all characters (example: 999-99-9999 returns a value in the format of 999-99-9999)
@S | Character | Formatted character input that removes all mask characters (example: 999-99-9999 returns a value in the format of 999999999)
   | Varies    | If no format is used, the value returns depends on the original value (none is character) and any mask characters.

<br><br>

_**Mask Characters**_<br>

Type | Supported | Description
 -- | -- | --
**Numeric** | 9 | Digit
 | . | Decimal point.  If @N the only one allowed.
 | , | Comma which can take the place of decimal for @N types or thousand separator
 | _ | Can be used in place of a comma in @N types
 |  |
**String** | ! | Captialize letters, but allow any other character
 | # | Letters only
 | 9 | Digits only
 | - | Masking character for formats like 999-99-9999 or #-999
 | | | Delimiter that is used to separate the portions of the string
 | , | Delimiter that is used to separate the portions of the string
 | ; | Delimiter that is used to separate the portions of the string
 |  |
**Date/DateTime** | yy | Two digit year
 | yyyy | Four digit century and year
 | MM | Two digit month
 | M | One or two digit month
 | dd | Two digit date
 | d | One or two digit date
 | / | Date separator (must be consistent)
 | - | Date separator (must be consistent)
 |  |
 | h | One or two digit 12 hour value
 | hh | Two digit 12 hour value
 | H | One or two digit 24 hour value
 | HH | Two digit 24 hour value
 | m | One or two digit minute value
 | mm | Two digit minute value
 | s | One or two digit seconds value
 | ss | Two digit seconds value
 | pp | Lower case am/pm
 | PP | Upper case AM/PM
 | : | Time separator

<br><br>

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
RightClick | Executed on right mouse click.
Valid | Executed when changed interactively.
VisibleChanged | Executed when visibility changes.
When | Executed to determine if the control can receive focus.

<br><br>

### Notes
ErrorText is used by the ErrorMessage event to display a validation error message near the control.  If there is nothing in the ErrorText property, the message will display "Validataion Error".  You can override or prevent the ErrorMessage event from displaying the standard error message box by putting any code, including NODEFAULT, into the event.

<br><br>

### See Also
[[EditBox]]<br>
[[Label]]<br>
[[Spinner]]<br>
[[Class Reference]]



