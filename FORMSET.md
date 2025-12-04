### Remarks
All objects that are visible in JAXBase must be attached to a form class.  A form provides the visible pallet area for displaying information and allowing user control.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
Activecontrol | Object | R |   | Direct reference to the current active form
AError | Array | P |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
BaseClass |   |   | FORM | JAXBase Class   this control inherits from
BorderStyle | Numeric |   | 3 | Border style: 0 –   None, 1 – Fixed Single,    2 – Fixed Dialog,   3 – Sizable (Default)
Class | Character | P | FORM | Name of the class   control is based upon
ClassID | Character | P |   | JAXBase object ID   assigned at initialization
ClassLibrary | Character | P |   | Indicates if the   class is part of a class library
ControlCount | Numeric | R | 0 | Number of objects   on the form.
Enabled | Logical |   | .T. | Indicates if the   form can respond to user events
Name | Character | D | FORMx | Name of form
Objects | Object[] | P |   | Array of child   objects attached to form
Parent | Object | R |   | Object to which   the form is attached
ParentClass | Character | P |   | Class of parent   object

D – Read/Write before initialization, read only once initialized<br>
R – Read Only<br>
P – Protected and cannot be modified<br>


### Methods

Method | Description
-- | --
AddProperty | Adds a property to an object
AddMethod | Adds a user defined method to an object
AddObject | Adds an object to an object
MEUpdate | Allows you to insert code into any method or event that currently has no code associated with it.  User defined methods have no restriction on code insertions.
Refresh | Forces all child forms to execute their refresh method

### Events

Event | Description
-- | --
Destroy | Executed before a control is released from memory
Error | Executed if an unhandled error occurs
Init | Executed after all controls have been initialized
Load | Executed before child controls are initialized

### Notes
The FormSet is simply a container for holding a collection of forms and cannot be accessed by the user interface.<br>


### See Also
[[Form]] Class<br>
[[Class Reference]]<br>
