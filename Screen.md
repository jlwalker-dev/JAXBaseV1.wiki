### WARNING
Like all objects in JAXBase, all controls associated with this class are referenced using ControlCount and the Objects[] array properties.<br><br>

<br>

### Remarks
The _Screen class is used by JAXBase to provide access to the visual object in the system.<br<br>

<br>

### Properties
Property | Description
 -- | --
ActiveControl | Object reference to the currently focused control on the active form
ActiveForm | Object reference to the currently active form
AlwaysOnBottom | Determines if the main JAXBase window stays behind all other windows (.T./.F.)
AlwaysOnTop | Determines if the main JAXBase window stays on top of all other windows (.T./.F.)
AutoCenter | When .T., automatically centers the main window on the screen when shown
BackColor | Background color of the main desktop area
BaseClass | Returns "Screen"
BorderStyle | Style of the window border (0=None, 1=Fixed Single, 2=Sizable, 3=Fixed Dialog)
Caption | Title text displayed in the main window title bar
Closable | Whether the main window can be closed via the control menu (.T./.F.)
Comment | Property unused by JAXBase which can hold a user defined value
ControlCount | Number of controls directly on the _SCREEN 
ControlBox | Whether the control box (minimize/maximize/close buttons) is visible
FontBold | Determins if text is displayed in bold
FontItalic | Determines if text is displayed in italics
FontName | Name of font used to display text
FontSize | Size of font
ForeColor | Text color for output to the main screen area
Height | Height of the client area of the main JAXBase window
Icon | Icon displayed in the title bar and taskbar for the main window
Left | Left position in the client area of the main window
MaxHeight | Maximum allowable height of the main window
MinHeight | Minimum allowable height of the main window
MaxWidth | Maximum  allowable width of the window
MinWidth | Minimum allowable width of the window
MaxButton | Determines if Maximize button is enabled
MinButton | Determines if Minimize button is enabled
Monitor | Reference to the monitor that the top left corner of the main JAXBase window resides
[MousePointer]] | Numeric | | Controls what mouse pointer is used when pointer is over the control
Movable | Whether the user can move the main window by dragging the title bar
Objects | Array of forms and formsets directly registered in the JAXBase environment
Picture | Background image displayed on the main desktop area
Top | Top position int the client area of the main window
Visible | Whether the main JAXBase window is visible
Width | Width of the client area of the main JAXBase window
WindowState | Current state: 0=Normal, 1=Minimized, 2=Maximized

<br>

### Notes
The JAXBase _Screen object is read-only<br>

You can use CREATEOBJECT() to create a Screen object, but it will be an empty class with no connection to the JAXBase environment.<br>
<br>

[[FORM]] Class<br>
[[FORMSET]] Class<br>
[[MONITOR]] Class<br>
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>
