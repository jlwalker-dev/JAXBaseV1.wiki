### Status
Formset development has been halted and will be completed in Version 0.7<br><br>

### Remarks
All objects that are visible in JAXBase must be attached to a form class.  A form provides the visible pallet area for displaying information and allowing user control.<br><br>

### Properties

Property | Data Type | Attributes | Default Value | Description
-- | -- | -- | -- | --
[[Activecontrol]] | Object | R |   | Direct reference to the current active form
[[AError]] | Array | P |   | Array of _ERROR   class for errors captured by the ERROR event, if active.
[[BaseClass]] |   |   | FORM | JAXBase Class   this control inherits from
[[Class]] | Character | P | FORM | Name of the class   control is based upon
[[ClassID]] | Character | P |   | JAXBase object ID   assigned at initialization
[[ClassLibrary]] | Character | P |   | Indicates if the   class is part of a class library
[[ControlCount]] | Numeric | R | 0 | Number of objects   on the form.
[[Enabled]] | Logical |   | .T. | Indicates if the   form can respond to user events
[[Name]] | Character | D | FORMx | Name of form
[[Objects]] | Object[] | P |   | Array of child   objects attached to form
[[Parent]] | Object | R |   | Object to which   the form is attached
[[ParentClass]] | Character | P |   | Class of parent   object

<br>

### Methods

Method | Description
-- | --
[[AddProperty]] | Adds a property to the control.
[[ReadExpression]] | Reads an expression.
[[ReadMethod]] | Reads a method.
[[Refresh]] | Repaints the control and updates any values.
[[ResetToDefault]] | Resets properties to default values.
[[SaveAsClass]] | Saves the object as a class.
[[SetToOriginalValue]] | Sets to the original value.
[[SetFocus]] | Sets focus to the control.
[[WriteExpression]] | Writes an expression.
[[WriteMethod]] | Writes a method to the control.

<br>

### Events

Event | Description
-- | --
[[Destroy]] | Executed before a control is released from memory.
[[Error]] | Executed if an unhandled error occurs.
[[Init]] | Executed when a control is created.

<br>

### Notes
The FormSet is simply a container for holding a collection of forms and cannot be accessed by the user interface.<br>

<br>

### See Also
[[Form]]<br>
[[Class Reference]]<br>
