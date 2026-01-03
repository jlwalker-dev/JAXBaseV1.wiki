### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
AError | Array | P |   | Array of _ERROR class for errors captured by the ERROR event, if active.
BaseClass | Character | P | TIMEZONE | JAXBase class this control inherits from
Class | Character | P | TIMEZONE | Name of the class control is based upon
ClassID | Character | P |   | JAXBase object ID assigned at initialization
ClassLibrary | Character | P |   | Indicates if the class is part of a class library
Enabled | Logical |   | .T. | Indicates if the control can respond to user events
KeyPreview | Logical |   | .F. | .T. means the form will intercept keystrokes and send them to the KeyPress event
Left | Numeric |   | 0 | Leftmost position of control in the parent
Local | DateTime | | | Value converted to workstations local timezone*
Name | Character | D | COLLECTION | Name of control
Parent | Object | R |   | Object to which the control is attached
ParentClass | Character | P |   | Class of parent object
UTC | DateTime | | | Value converted to UTC
Value | DateTime | | | Date time for this timezone
Zone | String | | | Timezone ID for this instance
<br>

* The workstation's local timezone indicates the timezone to use.  However, the Local value returned depends on the Value adjusted for the local timezone offset for the Date portion of Value.

### Methods

Method | Description
-- | --
AddProperty | Adds a property    to an object
AddMethod | Adds a user    defined method to an object
MEUpdate | Allows you to    insert new code into any method or event before initialization and any user    defined method and event after initialization.
Refresh | Repaints the    control and updates any values

<br>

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