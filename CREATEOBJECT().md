CREATEOBJECT(cClassName [,eParameter1, eParameter2, ...])<br>

### Remarks
Creates an object from a built in or user defined class definition.<br><br>

### Parameters
**cClassName**<br>
Name of the built-in JAXBase class or a user defined class.<br>

**eParametersArray**<br>
A two-dimensional array with the first column holding the property name and the second column holding the value to place into the property.  <br><br>

### Example
>`* Demonstrate CREATEOBJECT()`<br>
>`CLEAR ALL`<br>
>`CLOSE ALL`<br>
>`SET EXCLUSIVE ON`<br>
>`SET CONSOLE ON`<br>
>`ACTIVATE CONSOLE`<br>
>`CLEAR`<br>
>
>`aForm=CREATEOBJECT("FORM")`<br>
>`? aForm.Name		&& Displays FORM1`<br>

### Return Value
Class Object<br><br>

### Note
Properties names in the array that do not exist will attempt to be added to the class.  If a property cannot be added or updated, an error will be generated.<br>

The value of empty string will default to the empty value of that property.<br><br>

### See Also
[[DEFINE CLASS]] Command<br>
[[GETOBJECT()]] Function<br>
[[NEWOBJECT()]] Function<br>
[[RELEASE]] Command<br>
[[SET CLASSLIB]] Command<br>
