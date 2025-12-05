### Remarks
All objects that are visible in JAXBase must be attached to a form class.  A form provides the visible pallet area for displaying information and allowing user control.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
Activecontrol | Object | R |   | Direct reference   to the current active control
ActiveForm | Numeric | 0 | 
AError | Array | P |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
AlwaysOnTop | Logical |   | .F. | Indicates if the   form is always on top
AutoCenter | Logical |   | .F. | Is form centered   on the viewing area when initialized
BackColor | Numeric |   | 240,240,240 | Integer   representing the RBG color of the background
BaseClass |   |   | FORM | JAXBase Class   this control inherits from
BindControls | Logical | | .T. | 
BorderStyle | Numeric |   | 3 | Border style: 0 –   None, 1 – Fixed Single,    2 – Fixed Dialog,   3 – Sizable (Default)
Caption | Character |   | FORMx | Form's caption
Class | Character | P | FORM | Name of the class   control is based upon
ClassID | Character | P |   | JAXBase object ID   assigned at initialization
ClassLibrary | Character | P |   | Indicates if the   class is part of a class library
Closable | Logical |   | .T. | If .T. then the   close icon is visible and active
Comment | Character | | |
ControlBox | Logical | .T. |
ControlCount | Numeric | R | 0 | Number of objects   on the form.
DataSession | Numeric | D,1 | 1 | Data session ID:   1 – Default, 2 – Private data session
DataSessionID | Numeric | P | 1 | Data session to which this form is attached
Enabled | Logical |   | .T. | Indicates if the   form can respond to user events
FontBold | Logical |   | .F. | .T. sets the   controls font as bold
FontItalic | Logical |   | .F. | .T. sets the   controls font as italics
FontName | Character |   | Ariel | Name of font to   use
FontSize | Numeric |   | 10 | Size of font
FontStrikeThrough | Logical |   | .F. | .T. sets the   controls font as strikethrough
FontUnderline | Logical |   | .F. | .T. sets the   controls font as underline
ForeColor | Numeric |   | 0,0,0 | Color of font
Height | Numeric |   | 150 | Height, in pixels
Hwnd | Numeric | R | 0 | OS Handle of the   form
Icon | Character |   |   | File name of icon   placed in upper left corner
KeyPreview | Logical |   | .F. | Indicates if   keystrokes are sent to the KeyPress event
Left | Numeric |   | 0 | Leftmost position   of form in the display area
LockScreen | Logical |   | .F. | .T. changes to   the form are hidden until set back to .F.
MaxButton | Logical |   | .T. | .T. means the   maximize button is visible and enabled
MaxHeight | Numeric |   | -1 | Maximum allowed   height of form
MaxWdith | Numeric |   | -1 | Maximum allowed   width of form
MDIForm | Logical | | .F. | Indicates if the form is a (MDI) multiple-document interface compliant form
MinButton | Logical |   | .T. | .T. means the   minimize button is visible and enabled
MinHeight | Numeric |   | -1 | Minimum allowed   height of form
MinWidth | Numeric |   | -1 | Minimum allowed   width of form
Moveable | Logical | | .T. | 
Name | Character | D | FORMx | Name of form
Objects | Object[] | P |   | Array of child   objects attached to form
Parent | Object | R |   | Object to which   the form is attached
ParentClass | Character | P |   | Class of parent   object
Picture | Character | | | Name of picture file used as the background image
ScaleFactor | Numeric | D,2 | 0 | Scale Factor   between Text and Graphic user interfaces
ScrollBars | Numeric |   | 0 | Type of scroll   bars displayed on the form   0 – None   (default), 1 – Horizontal, 2 – Vertical, 3 – Both
ShowInTaskBar | Logical | | .T. | 
ShowWindow | Numeric |   | 0 | 0 - In Screen<br>1 - In Top Level Form<br>2 - As Top Level Form
TabIndex | Numeric | | 1 | Position this control is in the Tab List
TabStop | Logical | | .F. | Indicates if this control can be selected using the tab key
Top | Numeric |   | 0 | Topmost position   of form in display area
Visible | Logical |   | .T. | Indicates if   control is visible
Width | Numeric |   | 150 | Wdith of form
WindowState | Numeric | | 0 | 0 - Normal<br>1 - Minimized<br>2 - Maximized
WindowType | Numeric | | 0 | 0 - Modeless<br>1 - Modal

D – Read/Write before initialization, read only once initialized<br>
R – Read Only<br>
P – Protected and cannot be modified<br>

1 – The data session is read/write before initialization, read only once initialized.  Once initialized, the value in DataSession is the actual data session ID.<br>
2 – Scale factors (Under Consideration)<br><br>

### Methods

Method | Description
-- | --
AddProperty | Adds a property    to an object
AddMethod | Adds a user    defined method to an object
AddObject | Adds an object    to an object
MEUpdate | Allows you to    insert new code into any method or event before initialization and any user    defined method and event after initialization.
Refresh | Repaints the    control and updates any values

### Events

Event | Description
-- | --
Click | Executed when    the user clicks on the control
Destroy | Executed before    a control is released from memory
Error | Executed if an    unhandled error occurs
GotFocus | Executed when a    control receives focus
Init | Executed when an    control is created
LostFocus | Executed when a    control loses focus
MouseEnter | Executed when    the user moves the mouse into the control
MouseLeave | Executed when    the user moves the mouse out of the control
Valid | Executed before    the control loses focus


### Notes
While the _Objects_ collection cannot be modified directly, you can modify the properties of elements.<br>

When DataSession is set to 2, a private data session is set up for the form and will remain open until the form is released from memory.  The CLOSE DATASESSION command will not close a Form's private data session.<br>

When a form with a private data session calls an external program or method, data session 1 is selected before that external program or method is executed.   When control passes back to the form, the form's private data session is selected.<br><br>


### See Also
[[CLOSE DATASESSION]] Command<br>
[[SELECT]] Command<br>
[[USE]] Command<br>
[[ASESSIONS()]] Function<br>
[[Class Reference]]<br>
