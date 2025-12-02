REMOVEPROPERTY(oObject, cPropertyName)<br>


### Remarks
Removes a non-native property from an object.<br>

### Parameters
**oObject**<br>
JAXBase object containing the property you wish to remove.<br>

**cPropertyName**
Character expression containing the name of the property to remove.<br><br>

### Example

	* Demonstrate REMOVEPROPERTY()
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


### Return Value
Logical<br><br>

### Note
REMOVEPROPERTY() returns .T. if the property was successfully removed from the object.<br>

You cannot remove native properties from an object, such as trying to remove the name or baseclass property from a Form object.<br><br>

### See Also
[[ADDPROPERTY()]] Function<br>
[[AddProperty Method]]<br>
