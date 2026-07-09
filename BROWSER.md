# Status
**June 28, 2026** - A small class named _ROBrowser_ is being developed which will be a read-only browser with little or no control beyond size and positioning.  This class will be used as a proof-of-concept for further development of the final browser class.  It is not certain if the _ROBrowser_ class will remain once the _Browser_ class is developed.

<br><br>

### Remarks
The browser window has been made into a JAXBase compound class based on the form class.  A compound class is a class (such as form) which has other class objects added to it.  Those additional class objects may have some form of protection from change or removal.


### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[Activecontrol]] | Object | Y | Direct reference   to the current active control
[[ActiveForm]] | Numeric | | 
[[AError]] | Array | Y | Array of _ERROR   class for errors captured by the ERROR event, if active.
[[AlwaysOnTop]] | Logical |   | Indicates if the   form is always on top
[[AutoCenter]] | Logical |   | Is form centered   on the viewing area when initialized
[[BackColor]] | Numeric |   | Integer   representing the RBG color of the background
[[BaseClass]] |   |   | JAXBase Class   this control inherits from
[[BindControls]] | Logical | | 
[[BorderStyle]] | Numeric |   | Border style: 0 –   None, 1 – Fixed Single,    2 – Fixed Dialog,   3 – Sizable (Default)
[[Caption]] | Character |   | Form's caption
[[Class]] | Character | Y | Name of the class   control is based upon
[[ClassID]] | Character | Y | JAXBase object ID   assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the   class is part of a class library
[[Closable]] | Logical |   | If .T. then the   close icon is visible and active
[[Comment]] | Character | | 
[[ControlBox]] | Logical | |
[[ControlCount]] | Numeric |  | Number of objects   on the form.
[[DataSession]] | Numeric | * | Data session ID:   1 – Default, 2 – Private data session
[[DataSessionID]] | Numeric | Y | Data session to which this form is attached
[[Enabled]] | Logical |   | Indicates if the   form can respond to user events
[[FontBold]] | Logical |   | .T. sets the   controls font as bold
[[FontItalic]] | Logical |   | .T. sets the   controls font as italics
[[FontName]] | Character |   | Name of font to   use
[[FontSize]] | Numeric |   | Size of font
[[FontStrikeThrough]] | Logical |   | .T. sets the   controls font as strikethrough
[[FontUnderline]] | Logical |   | .T. sets the   controls font as underline
[[ForeColor]] | Numeric |   | Color of font
[[Height]] | Numeric |   | Height, in pixels
[[Hwnd]] | Numeric | Y | OS Handle of the   form
[[Icon]] | Character |   | File name of icon   placed in upper left corner
[[KeyPreview]] | Logical |   | Indicates if   keystrokes are sent to the KeyPress event
[[Language]] | Character | | Two-letter code indicating the language under which the class was created.
[[Left]] | Numeric |   | Leftmost position   of form in the display area
[[LockScreen]] | Logical |   | .T. changes to   the form are hidden until set back to .F.
[[MaxButton]] | Logical |   | .T. means the   maximize button is visible and enabled
[[MaxHeight]] | Numeric |   | Maximum allowed   height of form
[[MaxWdith]] | Numeric |   | Maximum allowed   width of form
[[MinButton]] | Logical |   | .T. means the   minimize button is visible and enabled
[[MinHeight]] | Numeric |   | Minimum allowed   height of form
[[MinWidth]] | Numeric |   | Minimum allowed   width of form
[[Moveable]] | Logical | |  
[[Name]] | Character |  | Name of form
[[Objects]] | Object[] | Y |Array of child   objects attached to form
[[Parent]] | Object | Y | Object to which   the form is attached
[[ParentClass]] | Character | Y | Class of parent   object
[[Picture]] | Character | | Name of picture file used as the background image
[[RecordSource]] | Character | | Pass-through property to grid record source: blank, a source name, or SQL statement
[[RecordSourceType]] | Numeric | | Pass-through property to grid record source type: -1 - None (blanks grid)<br>0 - Table<br>1 - Alias<br>2 - Prompt<br>3 - QPR file name<br>4 - SQL Statement<br>5 - Array Name
[[ScaleFactor]] | Numeric | * | Scale Factor   between Text and Graphic user interfaces
[[ScrollBars]] | Numeric |   | Type of scroll   bars displayed on the form   0 – None   (default), 1 – Horizontal, 2 – Vertical, 3 – Both
[[ShowInTaskBar]] | Logical | | 
[[ShowWindow]] | Numeric |   | 0 - In Screen<br>1 - In Top Level Form<br>2 - As Top Level Form
[[TabIndex]] | Numeric | | Position this control is in the Tab List
[[TabStop]] | Logical | | Indicates if this control can be selected using the tab key
[[Top]] | Numeric |   | Topmost position   of form in display area
[[Visible]] | Logical |   | Indicates if   control is visible
[[Width]] | Numeric |   | Width of form
[[WindowState]] | Numeric | | 0 - Normal<br>1 - Minimized<br>2 - Maximized
[[WindowType]] | Numeric | | 0 - Modeless<br>1 - Modal

* – Read/Write at design time, read only at runtime<br>



1 – The data session is read/write before initialization, read only once initialized.  Once initialized, the value in DataSession is the actual data session ID.<br>
2 – Scale factors (Under Consideration)<br><br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to an object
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