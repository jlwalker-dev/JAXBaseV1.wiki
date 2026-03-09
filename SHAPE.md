### Remarks
The SHAPE class is used to draw lines, circles, and polygons with optional text.<br><br>

### Properties

Property | Data Type | Attributes |   | Description
-- | -- | -- | -- | --
AError | Array |   |   | Array of _ERROR    class
Anchor |   |   |   |  
Autosize |   |   |   |  
BackColor | Color |   | 240,240,240 | Integer representing the RBG color of the background or a string in "r,g,b" format.
BackStyle |   |   |   |  
BaseClass | Character |   | LABEL | JAXBase class this control inherits from
BorderColor | Color  |   |   |  240,240,240 | Integer representing the RBG color of the polygon border or a string in "r,g,b" format.
BorderStyle | Numeric |   | 3 | Border style:    0 – None, 1 – Solid,    2 – Dotted, 3 – Dashed
BorderWidth |   |   |   |  
Class | Character |   | Shape | Name of the class control is based upon
ClassID | Character |   |   | JAXBase object    ID assigned at initialization
ClassLibrary | Character |   |   | Indicates if the class is part of a class library
Curvature |   |   |   |  
Enabled | Logical |   | .T. | Indicates if the    form can respond to user events
FillColor | Color  |   | 240,240,240 | Integer representing the RBG fill color or a string in "r,g,b" format.
FillStyle | Numeric  |   | 1 |  0 - Solid<br>1 - Transparent<br>2 - Horizontal line<br>3 - Vertical line<br>4 - Upward diagonal<br>5 - Downward diagonal<br><br> Invalid values are ignored.
Height | Numeric |   | 150 | Height of drawing area in pixels
Left | Numeric |   | 0 | Leftmost position of drawing area
Name | Character |   | FORMx | Name of control
Parent | Object |   |   | Object to which the control is attached
ParentClass | Character |   |   | Class of parent object
PolyPoints | Character | | | String containing the name of a 2D array or a Markup Path
RightToLeft | Logical |   | .F. | 
Rotation | Numeric |   | 0 |  Sets the rotation for the shape in degrees (0.000 to 360.000)<br><br> Invalid values are ignored.
Scale | Numeric | | 0 | Sets the size of the shape to a percentage of height/width.<br>Valid values are 0.000 to 100.000<br><br> Invalid values are ignored.
Tag |   |   |   |  
Top | Numeric |   | 0 | Topmost position of drawing area
Visible | Logical |   | .T. |  
Width | Numeric |   | 150 | Width in pixels of the drawing area

<br>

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

<br>
<br>

### Note
The _polypoints_ property is a string that comes in two forms:
1. The name of a two-dimensional array that holds points
	
	* Create and array for a vertical line 100 pixels long
	* Any extra columns in the array are ignored
	* Values in columns 1 and 2 must be numeric data
	Dimension aLine(2,2)
	aLine=0
	aLine[2,2]=100
	myShape.PolyPoints="aline"

2. A markup path as described at 

	* Create a markup string for a vertical 100 pixel line
	myShape.PolyPoints="M 0 0 L 0 100"


**Markup Language Basics**  References: [here](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/graphics-multimedia/path-markup-syntax) and [here](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/d#path_commands)<br>
**F** – FillRule (must be first): F0 = EvenOdd, F1 = NonZero<br>
**M / m** – MoveTo (starts a new figure)<br>
**L / l** – LineTo (straight line)<br>
**H / h** – HorizontalLineTo (horizontal only)<br>
**V / v** – VerticalLineTo (vertical only)<br>
**C / c** – CubicBezierCurve (two control points + end point)<br>
**S / s** – SmoothCubicBezierCurve (smooth, reflects previous control point)<br>
**Q / q** – QuadraticBezierCurve (one control point + end point)<br>
**T / t** – SmoothQuadraticBezierCurve (smooth quadratic)<br>
**A / a** – Arc (elliptical arc: size, rotation, large-arc flag, sweep flag, end point)<br>
**Z / z** – ClosePath (closes current figure)<br><br>

Shapes have true transparency because they use a picturebox to hold the shape.  However, the click and other events are active in the entire area of the picture box and not just the shape's area.<br>

If you want to put a shape around a control, the control should be added after the shape or use the zorder method to bring the control to the front or send the picture box to the back.<br>

The shape area and the shape size, by default, are the same and can cause a size inconsistency when rotation is applied.  However, the scale value can be used to change that.<br>

Example: A square with a scale=100 at with rotation=0 has different length sides than one at rotation=45.  Setting the scale at 80 makes it possible to have a rotating square with the sides the same length as it rotates.<br><br>

### See Also
[[Picture]]<br>
[[Line]]<br>
[[Class Reference]]<br>

