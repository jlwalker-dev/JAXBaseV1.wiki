PEMSTATUS(oObject, cName)<br>


### Remarks
Returns information on a property, event, or method in an object.<br><br>

### Parameters
**cObject**<br>
Object to use.<br>

**cName**<br>
Character expression containing the name of the property, event, or method on which to get information.<br>

### Return Value
Object<br>

### Note
PEMSTATUS returns an object with the following properties.<br>

Property | Data   Type | Description
-- | -- | --
Changed | Logical | Returns true (.T.) if a change occurred since   instantiation
Inherited | Logical | Returns true (.T) if inherited
Name | Character | Returns the name of the property, event, or method
Protected | Logical | Returns true (.T.) if protected
ReadOnly | Logical | Returns true (.T.) if read-only
Type | Character | Returns "P", "E", "M"   indicating if a property, event, or method
UserDefined | Logical | Returns true (.T.) if user-defined

<br>

