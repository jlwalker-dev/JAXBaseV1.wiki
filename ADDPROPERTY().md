ADDPROPERTY(oObjectName,cPropertyName,[eExpression])

Remarks
Adds a property to an existing object at run time.

Parameters
oObjectName
Object variable containing the class that you want to which you want to add a property.

cPropertyName
The property name you wish to add as a string expression.

eExpression
The optional value you wish to assign to the new property.

Example
* Demonstrate ADDPROPERTY()
USE (_JAXFolder+"data\phonebook")
SCATTER NAME oEntry
ADDPROPERTY(oEntry,"NewProperty","HI!")
? oEntry.NewProperty			&& Returns HI!


Return Value
Logical True (.T.) means the property was successfully added.

Note
If you are adding an array to an already existing array property, the old property is overwritten as an array with the new dimensions and values.  If you attempt to overwrite an array property with a non-array value, all elements in that array will be set to that value.

All new properties are added as visible, read/write, and can change data types.

You cannot use ADDPROPERTY() to overwrite a read-only property (like BASECLASS) and you cannot use it to change the data type of a native property (like trying to change NAME from character to an integer value).

ADDPROPERTY() will return a false (.F.) value if you attempt to update a hidden or protected property.

See Also
FOREACH
SCATTER Command
REMOVEPROPERTY( ) Function
AddProperty Method
