ADDPROPERTY(oObjectName,cPropertyName,[eExpression])<br>

### Remarks
Adds a property to an existing object at run time.<br><br>

### Parameters
**oObjectName**
Object variable containing the class that you want to which you want to add a property.<br>

**cPropertyName**<br>
The property name you wish to add as a string expression.<br>

**eExpression**<br>
The optional value you wish to assign to the new property<br>.

### Example
>`* Demonstrate ADDPROPERTY()`<br>
>`USE (_JAXFolder+"data\phonebook")`<br>
>`SCATTER NAME oEntry`<br>
>`ADDPROPERTY(oEntry,"NewProperty","HI!")`<br>
>`? oEntry.NewProperty			&& Returns HI!`<br>


### Return Value
Logical True (.T.) means the property was successfully added.<br><br>

### Note
If you are adding an array to an already existing array property, the old property is overwritten as an array with the new dimensions and values.  If you attempt to overwrite an array property with a non-array value, all elements in that array will be set to that value.<br>

All new properties are added as visible, read/write, and can change data types.<br>

You cannot use ADDPROPERTY() to overwrite a read-only property (like BASECLASS) and you cannot use it to change the data type of a native property (like trying to change NAME from character to an integer value).<br>

ADDPROPERTY() will return a false (.F.) value if you attempt to update a hidden or protected property.<br><br>

### See Also
[[FOREACH/ENDFOR]] Command<br>
[[SCATTER]] Command<br>
[[AddProperty]] Method<br>
