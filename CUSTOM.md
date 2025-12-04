### Remarks<br>
The Custom class is a minimal class that has the following properties, events, and methods.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
BaseClass | Character | P | CUSTOM | JAXBase class   this control inherits from
Class | Character | P | CUSTOM | Name of the class   control is based upon
ClassID | Character | P |   | JAXBase object ID   assigned at initialization
ClassLibrary | Character | P |   | Indicates if the   class is part of a class library
Enabled | Logical |   | .T. | Indicates if the   form can respond to user events
KeyPreview | Logical |   | .F. | .T. means the   form will intercept keystrokes and send them to the KeyPress event
Left | Numeric |   | 0 | Leftmost position   of form in the display area
Name | Character | D | FORMx | Name of form
Objects | Object[] | P |   | Array of child   objects attached to form
Parent | Object | R |   | Object to which   the form is attached
ParentClass | Character | P |   | Class of parent   object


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


### See Also

[[Class Reference]]<br>
