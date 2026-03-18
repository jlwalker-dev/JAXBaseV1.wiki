### Remarks<br>
The Custom class is a minimal class that has the following properties, events, and methods.<br><br>

### Properties

Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR   class for errors captured by the ERROR event, if active.
[[BaseClass]] | Character | Y | JAXBase class   this control inherits from
[[Class]] | Character | Y | Name of the class   control is based upon
[[ClassID]] | Character | Y | JAXBase object ID   assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the   class is part of a class library
[[Enabled]] | Logical |   | Indicates if the   form can respond to user events
[[KeyPreview]] | Logical |   | .T. means the   form will intercept keystrokes and send them to the KeyPress event
[[Left]] | Numeric |   | Leftmost position   of form in the display area
[[Name]] | Character |  | Name of form
[[Objects]] | Object[] | Y | Array of child   objects attached to form
[[Parent]] | Object | Y | Object to which   the form is attached
[[ParentClass]] | Character | Y | Class of parent   object


### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property    to an object
[[AddMethod]] | Adds a user    defined method to an object
[[AddObject]] | Adds an object    to an object
[[WriteMethod]] | Allows you to insert new code into any method or event. If the method does not exist, it is created.
[[Refresh]] | Repaints the    control and updates any values


### Events

Event | Description
-- | --
[[Click]] | Executed when    the user clicks on the control
[[Destroy]] | Executed before    a control is released from memory
[[Error]] | Executed if an    unhandled error occurs
[[GotFocus]] | Executed when a    control receives focus
[[Init]] | Executed when an    control is created
[[LostFocus]] | Executed when a    control loses focus
[[MouseEnter]] | Executed when    the user moves the mouse into the control
[[MouseLeave]] | Executed when    the user moves the mouse out of the control
[[Valid]] | Executed before    the control loses focus


### Notes


### See Also

[[Class Reference]]<br>
