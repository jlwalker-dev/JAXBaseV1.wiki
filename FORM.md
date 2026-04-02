### Status
Usable for testing but several properties, methods, and events need to be completed.

<br>

### Remarks
All objects that are visible in JAXBase must be attached to a form class.  A form provides the visible pallet area for displaying information and allowing user control.<br><br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[Activecontrol | Object | Y |   | Direct reference   to the current active control
[[AError]] | Array | Y | Array containing errors captured by the ERROR event.
[[AlwaysOnTop]] | Logical |   | Indicates if the   form is always on top
[[AutoCenter]] | Logical |   | Is form centered   on the viewing area when initialized
[[BackColor]] | Numeric | | Integer value representing the RGB background color.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from.
[[BindControls]] | Logical | | 
[[BorderStyle]] | Numeric |   | Border style: 0 –   None, 1 – Fixed Single,    2 – Fixed Dialog,   3 – Sizable (Default)
[[Caption]] | Character |   | Holds the text that is displayed by this control.
[[Class]] | Character | Y | Name of the class control is based upon.
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library.
[[Closable]] | Logical |   | If .T. then the   close icon is visible and active
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlBox]] | Logical | | 
[[ControlCount]] | Numeric |   | Number of objects attached to this control.
[[DataSession]] | Numeric | Y  | Data session ID:   1 – Default, 2 – Private data session<br>Read only once form.SHOW executes
[[DataSessionID]] | Numeric | Y | Data session to which this form is attached
[[Enabled]] | Logical |   | Indicates if the control can respond to user events.
[[FontBold]] | Logical |   | .T. sets the control's font as bold.
[[FontItalic]] | Logical |   | .T. sets the control's font as italics.
[[FontName]] | Character |   | Name of font in use.
[[FontSize]] | Numeric |   | Size of font.
[[ForeColor]] | Color | | Color used to display text and graphics in an object
[[Height]] | Numeric |   | Height, in pixels.
[[Icon]] | Character |   | File name of icon placed in upper left corner
[[KeyPreview]] | Logical |   | Indicates if keystrokes are sent to the KeyPress event
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[LockScreen]] | Logical |  | .T. changes to the form are hidden until set back to .F.
[[MaxButton]] | Logical |    | .T. means the maximize button is visible and enabled
[[MaxHeight]] | Numeric |   | Maximum allowed height of form
[[MaxWidth]] | Numeric |   | Maximum allowed width of form
[[MinButton]] | Logical |   | .T. means the minimize button is visible and enabled
[[MinHeight]] | Numeric |   | Minimum allowed height of form
[[MinWidth]] | Numeric |   | Minimum allowed width of form
[[MousePointer]] | Numeric | | Controls what mouse pointer is used when pointer is over the control
[[Moveable]] | Logical | | .T. | Determines if a control can be moved by user mouse or keyboard input
[[Name]] | Character |   | Name of object.
[[Objects]] | Object[] | Y | Array of child   objects attached to form
[[Parent]] | Object | Y | Object to which the control is attached.
[[ParentClass]] | Character | Y | Class of parent object.
[[Picture]] | Character |   | Picture to display.
[[RightToLeft]] | Logical |   | Displays text in right to left order.
[[ScaleFactor]] | Numeric | Y | Scale Factor between Text and Graphic user interfaces<br>Read only once Form is inialized.<br>(Slated for Version 1)
[[ScrollBars]] | Numeric |   | Type of scroll   bars displayed on the form   0 – None   (default), 1 – Horizontal, 2 – Vertical, 3 – Both
[[ShowInTaskBar]] | Logical | | 
[[ShowWindow]] | Numeric |   | 0 - In Screen<br>1 - In Top Level Form<br>2 - As Top Level Form
[[TabIndex]] | Numeric |   | This control's position in the tab order of controls.
[[TabStop]] | Logical |   | Indicates if this control can be reached via the TAB key.
[[Tag]] | Character |   | User-defined tag.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[ToolTipText]] | Character |   | Text for the tooltip.
[[Visible]] | Logical | | .F. hides the control
[[Width]] | Numeric |   | Width of control
[[WindowState]] | Numeric | | 0 - Normal<br>1 - Minimized<br>2 - Maximized
[[WindowType]] | Numeric | | 0 - Modeless<br>1 - Modal

<br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | Allows you to add an object to the control
[[Move]] | Moves the control to a new position.
[[ReadExpression]] | Used to read an expression as shown on the property sheet of an editor.
[[ReadMethod]] | Used to read the source code of a method. Typically, used by an editor application.
[[Refresh]] | Repaints the control and updates any values.
[[Release]] | Causes the control to be closed and released from memory
[[RemoveObject]] | Removes object from the control
[[ResetToDefault]] | Resets properties to default value of the control.
[[SaveAsClass]] | Saves the object as a class.
[[SetAll]] | Sets a specific property in all child objects to a value
[[SetFocus]] | Sets focus to the control.
[[SetMousePointer]] | Sets the mouse pointer to a specific icon
[[Show]] | Causes the control to be displayed
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.
[[ZOrder]] | Sets the z-order of the control.

<br>

### Events
Event | Description
-- | --
[[Activate]] | Executed when the control becomes active
[[Click]] | Executed when the user clicks on the control.
[[DblClick]] | Executed when the user double-clicks on the control.
[[Deactivate]] | Executed when the form is deactivated
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[GotFocus]] | Executed when a control receives focus.
[[Init]] | Executed when a control is created.
[[KeyPress]] | Executed when a key is pressed.
[[Load]] | Executed before the control is initialized
[[LostFocus]] | Executed when a control loses focus.
[[MiddleClick]] | Executed on middle mouse click.
[[MouseDown]] | Executed when a mouse button is pressed.
[[MouseEnter]] | Executed when the user moves the mouse into the control.
[[MouseHover]] | Executed when the mouse hovers over the control.
[[MouseLeave]] | Executed when the user moves the mouse out of the control.
[[MouseMove]] | Executed when the mouse moves over the control.
[[MouseUp]] | Executed when a mouse button is released.
[[MouseWheel]] | Executed when the mouse wheel is scrolled.
[[Moved]] | Executed when a control is moved
[[QueryUnload]] | Executed before a control is released from memory
[[Resize]] | Executed when a control is resized
[[RightClick]] | Executed on right mouse click.
[[Scrolled]] | Executed when the controls scroll bars are moved
[[Unload]] | Executed when a control is unloaded from memory
[[VisibleChanged]] | Executed when visibility changes.
[[When]] | Executed to determine if the control can receive focus.

<br>

### Notes
The data session is read/write before initialization, read only once initialized.  Once initialized, the value in DataSession is the actual data session ID.<br>

_ScaleFactor_ will be defined once the text based system is investigated (Version 1)<br><br>

When DataSession is set to 2, a private data session is set up for the form and will remain open until the form is released from memory.  The CLOSE DATASESSION command will not close a Form's private data session.<br>

When a form with a private data session calls an external program or method, data session 1 is selected before that external program or method is executed.   When control passes back to the form, the form's private data session is selected.<br><br>

<br>

### See Also
[[CLOSE DATASESSION]] Command<br>
[[SELECT]] Command<br>
[[USE]] Command<br>
[[ASESSIONS()]] Function<br>
[[Class Reference]]<br>
