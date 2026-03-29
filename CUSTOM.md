### Remarks<br>
The Custom class is a minimal class that has the following properties, events, and methods.<br>

<br>

### Properties
Property | Data Type | Read Only | Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of errors captured by the ERROR event, if active.
Application | | | 
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Comment]] | Character |   | User-defined comment for the control.
[[ControlCount]] | N | Y | Number of objects attached to the control
[[Height]] | Numeric |   | Height, in pixels.
[[Left]] | Numeric |   | Leftmost position of control in the parent.
[[Name]] | Character |  | Name of form
[[Objects]] | Object[] | Y | Array of child objects attached to form
[[Parent]] | Object | Y | Object to which the form is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Picture]] | Character |   | Picture to hold
[[Tag]] | Character |   | User-defined tag.
[[Top]] | Numeric |   | Topmost position of control in the parent.
[[Width]] | Numeric |   | Width of control

<br>

### Methods
Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[AddObject]] | Adds an object to an object
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[RemoveObject]] | Removes an object from the _Objects_ array
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.

<br>

### Events
Event | Description
-- | --
[[Destroy]] | Executed before a control is released from memory
[[Error]] | Executed if an unhandled error occurs
[[Init]] | Executed when an control is created
[[Load]] | Executed before the control is initialized.  Useful for setting the environment.

<br>

### Notes
The Custom class is used to create user-defined classes and can be created with DEFINE CLASS, or with the Class Designer.

Custom, user-defined classes are classes with properties, events, and methods, but with no visual representation.

<br>

### See Also
[[Class Reference]]<br>
