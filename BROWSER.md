# Status
**June 28, 2026** - A small class named _ROBrowser_ is being developed which will be a read-only browser with little or no control beyond size and positioning.  This class will be used as a proof-of-concept for further development of the final browser class.  It is not certain if the _ROBrowser_ class will remain once the _Browser_ class is developed.

<br><br>

### Remarks
The browser window has been made into a JAXBase compound class based on the form class.  A compound class is a class (such as form) which has other class objects added to it.  Those additional class objects may have some form of protection from change or removal.


### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
[[Activecontrol]] | Object | R |   | Direct reference   to the current active control
[[ActiveForm]] | Numeric | | 0 | 
[[AError]] | Array | R |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
[[AlwaysOnTop]] | Logical |   | .F. | Indicates if the   form is always on top
[[AutoCenter]] | Logical |   | .F. | Is form centered   on the viewing area when initialized
[[BackColor]] | Numeric |   | 240,240,240 | Integer   representing the RBG color of the background
[[BaseClass]] |   |   | FORM | JAXBase Class   this control inherits from
[[BindControls]] | Logical | | .T. | 
[[BorderStyle]] | Numeric |   | 3 | Border style: 0 –   None, 1 – Fixed Single,    2 – Fixed Dialog,   3 – Sizable (Default)
[[Caption]] | Character |   | FORMx | Form's caption
[[Class]] | Character | R | FORM | Name of the class   control is based upon
[[ClassID]] | Character | R |   | JAXBase object ID   assigned at initialization
[[ClassLibrary]] | Character | R |   | Indicates if the   class is part of a class library
[[Closable]] | Logical |   | .T. | If .T. then the   close icon is visible and active
[[Comment]] | Character | | |
[[ControlBox]] | Logical | | .T. |
[[ControlCount]] | Numeric |  | 0 | Number of objects   on the form.
[[DataSession]] | Numeric | D | 1 | Data session ID:   1 – Default, 2 – Private data session
[[DataSessionID]] | Numeric | R | 1 | Data session to which this form is attached
[[Enabled]] | Logical |   | .T. | Indicates if the   form can respond to user events
[[FontBold]] | Logical |   | .F. | .T. sets the   controls font as bold
[[FontItalic]] | Logical |   | .F. | .T. sets the   controls font as italics
[[FontName]] | Character |   | Ariel | Name of font to   use
[[FontSize]] | Numeric |   | 10 | Size of font
[[FontStrikeThrough]] | Logical |   | .F. | .T. sets the   controls font as strikethrough
[[FontUnderline]] | Logical |   | .F. | .T. sets the   controls font as underline
[[ForeColor]] | Numeric |   | 0,0,0 | Color of font
[[Height]] | Numeric |   | 150 | Height, in pixels
[[Hwnd]] | Numeric | R | 0 | OS Handle of the   form
[[Icon]] | Character |   |   | File name of icon   placed in upper left corner
[[KeyPreview]] | Logical |   | .F. | Indicates if   keystrokes are sent to the KeyPress event
[[Left]] | Numeric |   | 0 | Leftmost position   of form in the display area
[[LockScreen]] | Logical |   | .F. | .T. changes to   the form are hidden until set back to .F.
[[MaxButton]] | Logical |   | .T. | .T. means the   maximize button is visible and enabled
[[MaxHeight]] | Numeric |   | -1 | Maximum allowed   height of form
[[MaxWdith]] | Numeric |   | -1 | Maximum allowed   width of form
[[MinButton]] | Logical |   | .T. | .T. means the   minimize button is visible and enabled
[[MinHeight]] | Numeric |   | -1 | Minimum allowed   height of form
[[MinWidth]] | Numeric |   | -1 | Minimum allowed   width of form
[[Moveable]] | Logical | | .T. | 
[[Name]] | Character | D | FORMx | Name of form
[[Objects]] | Object[] | R |   | Array of child   objects attached to form
[[Parent]] | Object | R |   | Object to which   the form is attached
[[ParentClass]] | Character | R |   | Class of parent   object
[[Picture]] | Character | | | Name of picture file used as the background image
[[RecordSource]] | Character | | | Pass-through property to grid record source: blank, a source name, or SQL statement
[[RecordSourceType]] | Numeric | | | Pass-through property to grid record source type: -1 - None (blanks grid)<br>0 - Table<br>1 - Alias<br>2 - Prompt<br>3 - QPR file name<br>4 - SQL Statement<br>5 - Array Name
[[ScaleFactor]] | Numeric | D | 0 | Scale Factor   between Text and Graphic user interfaces
[[ScrollBars]] | Numeric |   | 0 | Type of scroll   bars displayed on the form   0 – None   (default), 1 – Horizontal, 2 – Vertical, 3 – Both
[[ShowInTaskBar]] | Logical | | .T. | 
[[ShowWindow]] | Numeric |   | 0 | 0 - In Screen<br>1 - In Top Level Form<br>2 - As Top Level Form
[[TabIndex]] | Numeric | | 1 | Position this control is in the Tab List
[[TabStop]] | Logical | | .F. | Indicates if this control can be selected using the tab key
[[Top]] | Numeric |   | 0 | Topmost position   of form in display area
[[Visible]] | Logical |   | .T. | Indicates if   control is visible
[[Width]] | Numeric |   | 150 | Wdith of form
[[WindowState]] | Numeric | | 0 | 0 - Normal<br>1 - Minimized<br>2 - Maximized
[[WindowType]] | Numeric | | 0 | 0 - Modeless<br>1 - Modal

D – Read/Write at design time, read only at runtime<br>
R – Read Only<br>


1 – The data session is read/write before initialization, read only once initialized.  Once initialized, the value in DataSession is the actual data session ID.<br>
2 – Scale factors (Under Consideration)<br><br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to an object
[[AddMethod]] | Adds a user defined method to an object
[[AddObject]] | Adds an object to an object
[[RemoveObject]] | Allows removing of added objects
[[WriteMethod]] | Allows you to insert new code into any method or event before initialization and any user    defined method and event after initialization.
[[Refresh]] | Repaints the control and updates any values

### Events

Event | Description
-- | --
[[Click]] | Executed when the user clicks on the control
[[Destroy]] | Executed before a control is released from memory
[[DblClick]] | Executed when the left mouse key is clicked twice in rapid succession
[[Error]] | Executed if an unhandled error occurs
[[GotFocus]] | Executed when a control receives focus
[[Init]] | Executed when a control is created
[[LostFocus]] | Executed when a control loses focus
[[MouseEnter]] | Executed when the user moves the mouse into the control
[[MouseLeave]] | Executed when the user moves the mouse out of the control
[[RightClick]] | Executed when the right mouse button is clicked
[[Valid]] | Executed before the control loses focus


### Notes
The included object names are "grid", "commandgroup", and "timer" and cannot be changed. You cannot delete the included grid, timer, or command group objects from the browser form.<br>

When DataSession is set to 2, a private data session is set up for the form and will remain open until the form is released from memory.  The CLOSE DATASESSION command will not close a Form's private data session.<br>

When a new DATASESSION is created, it copies the SET values from data session 1.<br>

When the SHOW method is executed, the current RECORDSOURCETYPE and RECORDSOURCE properties are used to load the grid.  If RECORDSOURCETYPE is -1, the table or cursor in the current work area is used.<br>

If VISIBLE=.T. is used instead of show to display the browser, then no data is displayed if RECORDSOURCETYPE is -1.<br>

When a browser form with a private data session calls an external program, data session 1 is selected before that external program is executed.  When methods in a form are executed, the data session for that form is automatically selected.   When control passes back to the form, the form's current data session is selected.<br><br>


### See Also
[[ASESSIONS()]] Function<br>
[[CLOSE DATASESSION]] Command<br>
[[COMMANDGROUP]]<br>
[[FORM]]<br>
[[GRID]]<br>
[[SELECT]] Command<br>
[[SET]] Command<br>
[[USE]] Command<br>
[[Class Reference]]<br>