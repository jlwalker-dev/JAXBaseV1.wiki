### Remarks
The SHAPE class is used to draw lines, circles, and polygons with optional text.<br><br>

### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
AError | Array |   |   | Array of _ERROR    class
Anchor |   |   |   |  
Autosize |   |   |   |  
BackColor | Numeric |   | 240,240,240 | Integer    representing the RBG color of the background
BackStyle |   |   |   |  
BaseClass | Character |   | LABEL | JAXBase class    this control inherits from
BorderColor |   |   |   |  
BorderStyle | Numeric |   | 3 | Border style:    0 – None, 1 – Solid,    2 – Dotted, 3 – Dashed
BorderWidth |   |   |   |  
Class | Character |   | LABEL | Name of the    class control is based upon
ClassID | Character |   |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character |   |   | Indicates if the    class is part of a class library
Curvature |   |   |   |  
Enabled | Logical |   | .T. | Indicates if the    form can respond to user events
FillColor |   |   |   |  
FillStyle |   |   |   |  
FontBold | Logical |   | .F. | .T. sets the    controls font as bold
FontItalic | Logical |   | .F. | .T. sets the    controls font as italics
FontName | Character |   | Ariel | Name of font to    use
FontSize | Numeric |   | 10 | Size of font
FontStrikeThrough | Logical |   | .F. | .T. sets the    controls font as strikethrough
FontUnderline | Logical |   | .F. | .T. sets the    controls font as underline
ForeColor | Numeric |   | 0,0,0 | Color of font
Height | Numeric |   | 150 | Height in pixels
Left | Numeric |   | 0 | Leftmost    position of shape
Name | Character |   | FORMx | Name of form
Parent | Object |   |   | Object to which    the form is attached
ParentClass | Character |   |   | Class of parent    object
RightToLeft | Logical |   | .F. | Scale Factor    between Text and Graphic user interfaces
Rotation | Numeric |   | 0 |  
SpecialEffect |   |   |   |  
Tag |   |   |   |  
Text |   |   |   | Text to place    with the shape
TextAlignment |   |   |   | 0 – Right, 1 -    Center, 2 - Left
TextPlacement |   |   |   | 0 – Above, 1 –    Inside, 2 - Below
Top | Numeric |   | 0 | Topmost position    of shape in display area
Visible | Logical |   | .T. |  
Width | Numeric |   | 150 | Width in pixels




### Methods

Method | Description
-- | --
AddProperty | Adds a property    to an object
AddMethod | Adds a user    defined method to an object
CreateGraphic | Returns a    graphic image based on parameters which can be placed onto the clipboard,    added to a image control, or saved to a file.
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



### Note
A shape can have text added to it, allowing the creation of flow charts, circuit diagrams, labels, and other forms or documents in a rapid manner.  See the program FLOW.PRG in the Examples folder.<br><br>



### See Also
[[Class Reference]]<br>

