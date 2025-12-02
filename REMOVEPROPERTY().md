REMOVEPROPERTY(oObject, cPropertyName)


Status
Slated for Version 0.6

Remarks
Removes a non-native property from an object.

Parameters
oObject
JAXBase object containing the property you wish to remove.

cPropertyName
Character expression containing the name of the property to remove.

Example
* Demonstrate 
CLEAR ALL
CLOSE ALL
SET CONSOLE ON
ACTIVATE CONSOLE
CLEAR

USE (_JAXFolder+"data\counties")
SCATTER NAME oRow
DISPLAY MEMO LIKE oRow

REMOVEPROPERTY(oRow,"name")
DISPLAY MEMO LIKE oROW


Return Value
Logical

Note
REMOVEPROPERTY() returns .T. if the property was successfully removed from the object.

You cannot remove native properties from an object, such as trying to remove the name or baseclass property from a Form object.

See Also
ADDPROPERTY() Function
AddProperty Method
