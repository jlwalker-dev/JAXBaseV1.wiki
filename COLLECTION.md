


### Properties

Property | Data Type | Read Only| Description
-- | -- | -- | -- 
[[AError]] | Array | Y | Array of _ERROR class for errors captured by the ERROR event, if active.
[[BaseClass]] | Character | Y | JAXBase class this control inherits from
[[Class]] | Character | Y | Name of the class control is based upon
[[ClassID]] | Character | Y | JAXBase object ID assigned at initialization
[[ClassLibrary]] | Character | Y | Indicates if the class is part of a class library
[[Count]] | Numeric | Y | Number of items in collection
[[Item]] | Collection | | Array/dictionary of child objects in collection
[[Parent]] | Object | Y | Object to which the control is attached
[[ParentClass]] | Character | Y | Class of parent object
[[Tag]] | Character | Y | User-defined tag.

<br>

### Methods

Method | Description
-- | --
[[Add]] | Adds an item to the collection
[[AddProperty]] | Adds a property to the class object
[[GetKey]] | Returns the key if an index is provided and an index if a key is provided
[[Item]] | The default accessor method returning the collection element based on an index or key
[[ReadExpression]] | Read an expression from the properties sheet
[[Remove]] | Removes the specified object from the collection
[[ResetToDefault]] | Resets the property/method to the inherited value
[[SaveAsClass]] | Saves the current object and value
[[WriteExpression]] | Write an expression to the properties sheet
[[WriteMethod]] | Allows you to insert new code into any method or event.  If the method does not exist, it is created.

<br>

### Events

Event | Description
-- | --
[[Destroy]] | Executed before a control is released from memory
[[Error]] | Executed if an unhandled error occurs
[[Init]] | Executed when a control is created


### See Also
[[Class Reference]]<br>
[[Class Reference ‐ Page 2]]<br>
[[Class Reference ‐ Page 3]]<br>
