### WARNING
Like all objects in JAXBase, all controls associated with this class are referenced using ControlCount and the Objects[] array properties.<br><br>

<br>

### Remarks
The _Screen class is used by JAXBase to provide access to the visual objects in the system.<br><br>

<br>

### Properties
Property | Description
 -- | --
[[ActiveControl]] | Read-only value referencing the currently focused control on the active form
[[ActiveForm]] | Read-only value indicating the referencing the currently active form
[[AlwaysOnBottom]] | Determines if the main JAXBase window stays behind all other windows (.T./.F.)
[[AlwaysOnTop]] | Determines if the main JAXBase window stays on top of all other windows (.T./.F.)
[[AutoCenter]] | When .T., automatically centers the main window on the screen when shown
[[BackColor]] | Background color of the main desktop area
[[BaseClass]] | Returns "Screen"
[[BorderStyle]] | Style of the window border (0=None, 1=Fixed Single, 2=Sizable, 3=Fixed Dialog)
[[Caption]] | Title text displayed in the main window title bar
[[Closable]] | Whether the main window can be closed via the control menu (.T./.F.)
[[Comment]] | Property unused by JAXBase which can hold a user defined value
[[ControlCount]] | Read-only value indicating the number of class objects attached on the _SCREEN 
[[ControlBox]] | Whether the control box (minimize/maximize/close buttons) is visible
[[FontBold]] | Determins if text is displayed in bold
[[FontItalic]] | Determines if text is displayed in italics
[[FontName]] | Name of font used to display text
[[FontSize]] | Size of font
[[ForeColor]] | Text color for output to the main screen area
[[FormCount]] | Read-only value indicating number of form objects in the Forms array
[[Forms]] | Read-only array used to hold all registered JAXBase forms and dialogs
[[Height]] | Height of the client area of the main JAXBase window
[[Icon]] | Icon displayed in the title bar and taskbar for the main window
[[Left]] | Left position in the operating system's visual client area
[[MaxHeight]] | Maximum allowable height of the main window
[[MinHeight]] | Minimum allowable height of the main window
[[MaxWidth]] | Maximum  allowable width of the window
[[MinWidth]] | Minimum allowable width of the window
[[MaxButton]] | Determines if Maximize button is enabled
[[MinButton]] | Determines if Minimize button is enabled
[[Monitor]] | Read-only value referencing the monitor that the top left corner of the main JAXBase window resides
[[MonitorLeft]] | Read-only value indicating the left position in the current monitor
[[MonitorTop]] | Read-only value indicating the top position in the current monitor
[[MousePointer]] | Numeric | | Controls what mouse pointer is used when pointer is over the control
[[Movable]] | Whether the user can move the main window by dragging the title bar
[[Name]] | Name of the control
[[Objects]] | Array of forms and formsets directly registered in the JAXBase environment
[[Picture]] | Background image displayed on the main desktop area
[[Top]] | Top position in operating system's visual client area
[[Visible]] | Whether the main JAXBase window is visible
[[Width]] | Width of the client area of the main JAXBase window
[[WindowState]] | Current state: 0=Normal, 1=Minimized, 2=Maximized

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
You can use CREATEOBJECT() to create a Screen object, but it will be an empty class with no connection to the JAXBase environment or the IDE.<br>

<br>

### See Also
[[FORM]] Class<br>
[[FORMSET]] Class<br>
[[MONITOR]] Class<br>
[[_Screen]] system object<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>
