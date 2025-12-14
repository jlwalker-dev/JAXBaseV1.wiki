### Remarks<br>
The Container class is a minimal class, similar to the Custom class, but is a visual element that will display on a form and can contain visual and non-visual objects.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR class for errors captured by the ERROR event, if active.
ActiveControl | Object | | | Direct access to current active control (null if none)
Anchor | Numeric | | 
BackColor | Color | | 
BaseClass | Character | P | CONTAINER| JAXBase class this control inherits from
BackStyle | Numeric | |
BorderColor | Color | |
BorderWidth | Numeric | |
Class | Character | P | CONTAINER | Name of the class control is based upon
ClassID | Character | P |   | JAXBase object ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the class is part of a class library
Comment | Character | | 
ControlCount | | 
Dock | Numeric | | | Set docking of the container to the form.<br>**0** - None<br>**1** - Left<br>**2** - Right<br>**3** - Top<br>**4** - Bottom<br>**5** - Fill
DotSpacing | Numeric | | | Set up a grid of dots in the container with spacing between 0 (off) and 128
Enabled | Logical |   | .T. | Indicates if the control can respond to user events
ForeColor | Numeric | | |
Height | Numeric | | | Height of panel
KeyPreview | Logical |   | .F. | .T. means the form will intercept keystrokes and send them to the KeyPress event
Left | Numeric |   | 0 | Leftmost position of form in the display area
Name | Character | D | CONTAINERx | Name of control
Objects | Object[] | P |   | Array of child objects attached to form
Parent | Object | R |   | Object to which the control is attached
ParentClass | Character | P |   | Class of parent object
Picture | Character | | | Name of image from image library, or FQFN of image to use
Tag | Character | P |   |
TabIndex | Numeric |   | 0 | 
TabStop | Logical | | |
Top | Numeric |   | 0 | 
Visible | Logical | | |
Width | Numeric |   | 0 | 


### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object
AddMethod | Adds a user defined method to an object
AddObject | Adds an object to an object
MEUpdate | Allows you to insert new code into any method or event that has no code associated with it. A user defined method can be updated at any time.
Refresh | Repaints the control and updates any values


### Events

Event | Description
-- | --
Click | Executed when the user clicks on the control
Destroy | Executed before  a control is released from memory
Error | Executed if an unhandled error occurs
GotFocus | Executed when a control receives focus
Init | Executed when the control is created
LostFocus | Executed when a control loses focus
MouseEnter | Executed when the user moves the mouse into the control
MouseLeave | Executed when the user moves the mouse out of the control
Valid | Executed before the control loses focus


### Notes


### See Also

[[Class Reference]]<br>
